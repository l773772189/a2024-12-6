# 第三章：基础技能开发

> 难度：★★★☆☆ | 预计学习时间：3-4 小时

## 学习目标

- 使用 TypeScript 编写第一个自定义技能
- 掌握不同类型技能的开发方法（无目标、指向单位、指向地点）
- 理解技能生命周期与事件回调
- 学会使用弹道系统

## 3.1 TypeScript 技能基础结构

在 `game/scripts/src/` 目录下创建技能文件。一个基本的技能类如下：

```typescript
@registerAbility()
export class my_custom_ability extends BaseAbility {
    // 施法前摇结束，技能开始执行
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const target = this.GetCursorTarget();

        // 获取 KV 中定义的数值
        const damage = this.GetSpecialValueFor("damage");

        // 对目标造成伤害
        ApplyDamage({
            victim: target,
            attacker: caster,
            damage: damage,
            damage_type: DamageTypes.MAGICAL,
        });
    }
}
```

### 关键装饰器

- `@registerAbility()` - 注册技能类，类名必须与 KV 中的技能名一致

### 常用生命周期方法

| 方法 | 触发时机 |
|------|----------|
| `OnSpellStart()` | 施法前摇结束时 |
| `OnChannelFinish(interrupted)` | 持续施法结束时 |
| `OnProjectileHit(target, location)` | 弹道命中时 |
| `OnAbilityPhaseStart()` | 施法前摇开始时（返回 false 可取消施法） |
| `GetCooldown(level)` | 获取冷却时间（可动态修改） |
| `GetManaCost(level)` | 获取魔法消耗（可动态修改） |
| `GetCastRange(location, target)` | 获取施法距离 |

## 3.2 无目标技能 (No Target)

最简单的技能类型，按下即释放。

**KV 配置：**
```
"training_slam"
{
    "BaseClass"           "ability_lua"
    "ScriptFile"          "abilities/training_slam"
    "AbilityTextureName"  "centaur_hoof_stomp"
    "AbilityBehavior"     "DOTA_ABILITY_BEHAVIOR_NO_TARGET"
    "AbilityUnitDamageType" "DAMAGE_TYPE_MAGICAL"
    "AbilityCooldown"     "12.0 10.0 8.0 6.0"
    "AbilityManaCost"     "100 110 120 130"
    "AbilityCastPoint"    "0.4"

    "AbilityValues"
    {
        "damage"    "100 175 250 325"
        "radius"    "300"
    }
}
```

**TypeScript 实现：**
```typescript
@registerAbility()
export class training_slam extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const origin = caster.GetAbsOrigin();
        const damage = this.GetSpecialValueFor("damage");
        const radius = this.GetSpecialValueFor("radius");

        // 查找范围内的敌人
        const enemies = FindUnitsInRadius(
            caster.GetTeamNumber(),
            origin,
            undefined,
            radius,
            UnitTargetTeam.ENEMY,
            UnitTargetType.HERO + UnitTargetType.BASIC,
            UnitTargetFlags.NONE,
            FindOrder.ANY,
            false
        );

        // 对每个敌人造成伤害
        for (const enemy of enemies) {
            ApplyDamage({
                victim: enemy,
                attacker: caster,
                damage: damage,
                damage_type: DamageTypes.MAGICAL,
            });
        }

        // 播放音效
        EmitSoundOn("Hero_Centaur.HoofStomp", caster);
    }
}
```

## 3.3 指向单位技能 (Unit Target)

需要选择一个目标单位来释放。

**TypeScript 实现：**
```typescript
@registerAbility()
export class training_bolt extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const target = this.GetCursorTarget()!;

        // 技能免疫检测（如林肯法球等）
        if (target.TriggerSpellAbsorb(this)) {
            return;
        }

        const damage = this.GetSpecialValueFor("damage");

        ApplyDamage({
            victim: target,
            attacker: caster,
            damage: damage,
            damage_type: DamageTypes.MAGICAL,
        });

        // 播放特效
        const particle = ParticleManager.CreateParticle(
            "particles/units/heroes/hero_zuus/zuus_arc_lightning.vpcf",
            ParticleAttachment.WORLDORIGIN,
            caster
        );
        ParticleManager.SetParticleControl(particle, 0, caster.GetAbsOrigin());
        ParticleManager.SetParticleControl(particle, 1, target.GetAbsOrigin());
        ParticleManager.ReleaseParticleIndex(particle);
    }
}
```

## 3.4 指向地点技能 (Point Target)

选择地面上一个点来释放，常见于 AOE 技能。

**TypeScript 实现：**
```typescript
@registerAbility()
export class training_strike extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const point = this.GetCursorPosition();
        const damage = this.GetSpecialValueFor("damage");
        const radius = this.GetSpecialValueFor("radius");

        // 在目标点创建特效
        const particle = ParticleManager.CreateParticle(
            "particles/units/heroes/hero_lina/lina_spell_light_strike_array.vpcf",
            ParticleAttachment.WORLDORIGIN,
            caster
        );
        ParticleManager.SetParticleControl(particle, 0, point);
        ParticleManager.ReleaseParticleIndex(particle);

        // 延迟后造成伤害（模拟 LSA 的延迟效果）
        Timers.CreateTimer(0.5, () => {
            const enemies = FindUnitsInRadius(
                caster.GetTeamNumber(),
                point,
                undefined,
                radius,
                UnitTargetTeam.ENEMY,
                UnitTargetType.HERO + UnitTargetType.BASIC,
                UnitTargetFlags.NONE,
                FindOrder.ANY,
                false
            );

            for (const enemy of enemies) {
                ApplyDamage({
                    victim: enemy,
                    attacker: caster,
                    damage: damage,
                    damage_type: DamageTypes.MAGICAL,
                });
            }
        });
    }
}
```

## 3.5 弹道技能 (Projectile)

发射一个弹道，命中后触发效果。分为跟踪弹道和线性弹道。

### 跟踪弹道 (Tracking Projectile)

```typescript
@registerAbility()
export class training_missile extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const target = this.GetCursorTarget()!;

        // 发射跟踪弹道
        ProjectileManager.CreateTrackingProjectile({
            Target: target,
            Source: caster,
            Ability: this,
            EffectName: "particles/units/heroes/hero_sniper/sniper_assassinate.vpcf",
            iMoveSpeed: 1000,
            bDodgeable: true,
            bProvidesVision: true,
            iVisionRadius: 400,
            iVisionTeamNumber: caster.GetTeamNumber(),
        });
    }

    OnProjectileHit(target: CDOTA_BaseNPC | undefined, location: Vector): boolean {
        if (!target) return false;

        const damage = this.GetSpecialValueFor("damage");
        ApplyDamage({
            victim: target,
            attacker: this.GetCaster(),
            damage: damage,
            damage_type: DamageTypes.MAGICAL,
        });

        return true;
    }
}
```

### 线性弹道 (Linear Projectile)

```typescript
@registerAbility()
export class training_wave extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const direction = this.GetCursorPosition().__sub(caster.GetAbsOrigin()).Normalized();
        direction.z = 0;

        ProjectileManager.CreateLinearProjectile({
            Ability: this,
            Source: caster,
            vSpawnOrigin: caster.GetAbsOrigin(),
            vDirection: direction,
            EffectName: "particles/units/heroes/hero_dragon_knight/dragon_knight_breathe_fire.vpcf",
            fDistance: this.GetSpecialValueFor("distance"),
            fStartRadius: this.GetSpecialValueFor("start_radius"),
            fEndRadius: this.GetSpecialValueFor("end_radius"),
            iUnitTargetTeam: UnitTargetTeam.ENEMY,
            iUnitTargetType: UnitTargetType.HERO + UnitTargetType.BASIC,
        });
    }

    OnProjectileHit(target: CDOTA_BaseNPC | undefined, location: Vector): boolean {
        if (!target) return false;

        const damage = this.GetSpecialValueFor("damage");
        ApplyDamage({
            victim: target,
            attacker: this.GetCaster(),
            damage: damage,
            damage_type: DamageTypes.MAGICAL,
        });

        return false; // 返回 false 表示弹道继续飞行
    }
}
```

## 练习

1. **练习 A**：创建一个无目标的 AOE 减速技能（参考半人马的践踏）
2. **练习 B**：创建一个指向单位的弹道技能（参考冰女的寒冬之触）
3. **练习 C**：创建一个指向地点的延迟爆炸技能（参考莉娜的光击阵）

## 下一章

学会了基础技能开发后，接下来我们深入学习 [Modifier 与特效系统](./04-modifiers-and-particles.md)。
