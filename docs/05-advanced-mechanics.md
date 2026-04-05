# 第五章：进阶技能机制

> 难度：★★★★☆ | 预计学习时间：4-5 小时

## 学习目标

- 掌握持续施法（Channelling）技能的开发
- 实现切换型（Toggle）技能
- 开发多段施法和连锁技能
- 处理技能之间的联动与组合
- 学会使用计时器实现复杂时序逻辑

## 5.1 持续施法技能 (Channelled)

持续施法技能在施法期间会持续触发效果，被打断则提前结束。

**KV 配置：**
```
"training_channel"
{
    "BaseClass"           "ability_lua"
    "ScriptFile"          "abilities/training_channel"
    "AbilityBehavior"     "DOTA_ABILITY_BEHAVIOR_POINT | DOTA_ABILITY_BEHAVIOR_CHANNELLED"
    "AbilityChannelTime"  "3.0"
    "AbilityCooldown"     "20.0"
    "AbilityManaCost"     "150"

    "AbilityValues"
    {
        "damage_per_second"  "100 150 200 250"
        "radius"             "400"
        "tick_interval"      "0.5"
    }
}
```

**TypeScript 实现：**
```typescript
@registerAbility()
export class training_channel extends BaseAbility {
    channelParticle?: ParticleID;

    OnSpellStart(): void {
        const point = this.GetCursorPosition();
        // 创建持续施法期间的特效
        this.channelParticle = ParticleManager.CreateParticle(
            "particles/units/heroes/hero_cm/cm_freezing_field.vpcf",
            ParticleAttachment.WORLDORIGIN,
            this.GetCaster()
        );
        ParticleManager.SetParticleControl(this.channelParticle, 0, point);
    }

    // 持续施法期间的周期性触发
    OnChannelThink(interval: number): void {
        const caster = this.GetCaster();
        const point = this.GetCursorPosition();
        const damage = this.GetSpecialValueFor("damage_per_second") * interval;
        const radius = this.GetSpecialValueFor("radius");

        const enemies = FindUnitsInRadius(
            caster.GetTeamNumber(), point, undefined, radius,
            UnitTargetTeam.ENEMY,
            UnitTargetType.HERO + UnitTargetType.BASIC,
            UnitTargetFlags.NONE, FindOrder.ANY, false
        );

        for (const enemy of enemies) {
            ApplyDamage({
                victim: enemy,
                attacker: caster,
                damage: damage,
                damage_type: DamageTypes.MAGICAL,
                ability: this,
            });
        }
    }

    // 持续施法结束（包括正常结束和被打断）
    OnChannelFinish(interrupted: boolean): void {
        if (this.channelParticle) {
            ParticleManager.DestroyParticle(this.channelParticle, false);
            ParticleManager.ReleaseParticleIndex(this.channelParticle);
        }

        if (interrupted) {
            // 被打断的额外处理
            print("Channel was interrupted!");
        }
    }
}
```

## 5.2 切换型技能 (Toggle)

切换型技能可以在开启和关闭状态间切换。

```typescript
@registerAbility()
export class training_toggle extends BaseAbility {
    OnToggle(): void {
        const caster = this.GetCaster();

        if (this.GetToggleState()) {
            // 技能开启 - 添加 Modifier
            caster.AddNewModifier(caster, this, "modifier_training_toggle", {});
        } else {
            // 技能关闭 - 移除 Modifier
            caster.RemoveModifierByName("modifier_training_toggle");
        }
    }
}

@registerModifier()
export class modifier_training_toggle extends BaseModifier {
    OnIntervalThink(): void {
        const caster = this.GetCaster()!;
        const ability = this.GetAbility()!;
        const manaCost = ability.GetSpecialValueFor("mana_per_second");

        // 每秒消耗魔法
        if (caster.GetMana() < manaCost) {
            ability.ToggleAbility(); // 魔法不足，自动关闭
            return;
        }

        caster.SpendMana(manaCost, ability);
    }

    OnCreated(): void {
        if (!IsServer()) return;
        this.StartIntervalThink(1.0);
    }

    IsHidden(): boolean { return true; }
}
```

## 5.3 多段施法技能

类似于火猫的残影拳，按一次技能后可以在短时间内多次使用。

```typescript
@registerAbility()
export class training_multi_cast extends BaseAbility {
    castCount: number = 0;
    maxCasts: number = 3;

    OnSpellStart(): void {
        const caster = this.GetCaster();
        const point = this.GetCursorPosition();
        this.castCount++;

        // 执行当前段的效果
        this.PerformCast(caster, point, this.castCount);

        if (this.castCount < this.maxCasts) {
            // 还有剩余段数，重置冷却让玩家可以继续使用
            this.EndCooldown();

            // 添加一个短时间的 Modifier 来追踪多段状态
            caster.AddNewModifier(caster, this, "modifier_training_multi_cast_window", {
                duration: 3.0, // 3 秒内必须使用下一段
            });
        } else {
            // 所有段数用完，重置计数器
            this.castCount = 0;
        }
    }

    PerformCast(caster: CDOTA_BaseNPC, point: Vector, castNumber: number): void {
        const damage = this.GetSpecialValueFor("damage") * castNumber;
        // 第几段伤害倍数递增 ...
        print(`Cast #${castNumber}, damage: ${damage}`);
    }
}

@registerModifier()
export class modifier_training_multi_cast_window extends BaseModifier {
    OnDestroy(): void {
        if (!IsServer()) return;
        // 时间窗口结束，重置段数
        const ability = this.GetAbility() as training_multi_cast;
        if (ability) {
            ability.castCount = 0;
        }
    }
}
```

## 5.4 连锁/弹跳技能

类似宙斯的弧闪电，在多个目标间弹跳。

```typescript
@registerAbility()
export class training_chain extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const target = this.GetCursorTarget()!;

        this.BounceToTarget(caster, target, this.GetSpecialValueFor("bounces"));
    }

    BounceToTarget(
        caster: CDOTA_BaseNPC,
        target: CDOTA_BaseNPC,
        bouncesRemaining: number
    ): void {
        const damage = this.GetSpecialValueFor("damage");
        const bounceRadius = this.GetSpecialValueFor("bounce_radius");

        // 造成伤害
        ApplyDamage({
            victim: target,
            attacker: caster,
            damage: damage,
            damage_type: DamageTypes.MAGICAL,
            ability: this,
        });

        if (bouncesRemaining <= 0) return;

        // 延迟后弹跳到下一个目标
        Timers.CreateTimer(0.2, () => {
            const nextTargets = FindUnitsInRadius(
                caster.GetTeamNumber(),
                target.GetAbsOrigin(),
                undefined,
                bounceRadius,
                UnitTargetTeam.ENEMY,
                UnitTargetType.HERO + UnitTargetType.BASIC,
                UnitTargetFlags.NO_INVIS,
                FindOrder.CLOSEST,
                false
            );

            // 找到一个不是当前目标的单位
            for (const next of nextTargets) {
                if (next !== target) {
                    // 播放弹跳特效
                    const particle = ParticleManager.CreateParticle(
                        "particles/units/heroes/hero_zuus/zuus_arc_lightning.vpcf",
                        ParticleAttachment.WORLDORIGIN, caster
                    );
                    ParticleManager.SetParticleControl(particle, 0, target.GetAbsOrigin());
                    ParticleManager.SetParticleControl(particle, 1, next.GetAbsOrigin());
                    ParticleManager.ReleaseParticleIndex(particle);

                    this.BounceToTarget(caster, next, bouncesRemaining - 1);
                    break;
                }
            }
        });
    }
}
```

## 5.5 技能联动

不同技能之间可以互相配合。例如先标记再引爆。

```typescript
// 技能 A：标记目标
@registerAbility()
export class training_mark extends BaseAbility {
    OnSpellStart(): void {
        const target = this.GetCursorTarget()!;
        target.AddNewModifier(this.GetCaster(), this, "modifier_training_marked", {
            duration: 10.0,
        });
    }
}

// 技能 B：引爆所有标记
@registerAbility()
export class training_detonate extends BaseAbility {
    OnSpellStart(): void {
        const caster = this.GetCaster();
        const enemies = FindUnitsInRadius(
            caster.GetTeamNumber(),
            caster.GetAbsOrigin(),
            undefined, FIND_UNITS_EVERYWHERE,
            UnitTargetTeam.ENEMY,
            UnitTargetType.HERO + UnitTargetType.BASIC,
            UnitTargetFlags.NONE, FindOrder.ANY, false
        );

        for (const enemy of enemies) {
            if (enemy.HasModifier("modifier_training_marked")) {
                const stacks = enemy.FindModifierByName("modifier_training_marked")!.GetStackCount();
                const damage = this.GetSpecialValueFor("damage_per_stack") * math.max(stacks, 1);

                ApplyDamage({
                    victim: enemy,
                    attacker: caster,
                    damage: damage,
                    damage_type: DamageTypes.MAGICAL,
                    ability: this,
                });

                enemy.RemoveModifierByName("modifier_training_marked");
            }
        }
    }
}
```

## 练习

1. **练习 A**：实现一个持续施法的治疗泉技能（持续施法期间治疗范围内的友方单位）
2. **练习 B**：创建一个三段斩技能（每段方向可以不同，第三段附带眩晕）
3. **练习 C**：实现一个弹跳攻击（最多弹跳 5 次，每次伤害递减 20%）
4. **练习 D**：设计两个联动技能（标记 + 引爆，或者蓄力 + 释放）

## 下一章

恭喜你已经掌握了进阶技能机制！最后让我们进入 [综合实战项目](./06-final-project.md)。
