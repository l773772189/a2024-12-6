# 第四章：Modifier 与特效系统

> 难度：★★★☆☆ | 预计学习时间：3-4 小时

## 学习目标

- 理解 Modifier（修改器）的概念与用途
- 掌握常用 Modifier 属性和事件
- 学会创建光环、持续伤害、Buff/Debuff 等效果
- 使用粒子特效让技能更生动

## 4.1 什么是 Modifier

Modifier（修改器）是 Dota 2 中表示 Buff 和 Debuff 的核心系统。几乎所有持续性效果都通过 Modifier 实现：

- 技能的增益/减益效果（眩晕、减速、加速等）
- 光环效果
- 被动技能效果
- 持续伤害/治疗

## 4.2 TypeScript Modifier 基础

```typescript
@registerModifier()
export class modifier_training_slow extends BaseModifier {
    // 是否是负面效果
    IsDebuff(): boolean {
        return true;
    }

    // 是否隐藏（不显示图标）
    IsHidden(): boolean {
        return false;
    }

    // 是否可以被驱散
    IsPurgable(): boolean {
        return true;
    }

    // 修改移动速度（百分比）
    DeclareFunctions(): ModifierFunction[] {
        return [ModifierFunction.MOVESPEED_BONUS_PERCENTAGE];
    }

    GetModifierMoveSpeedBonus_Percentage(): number {
        return -this.GetAbility()!.GetSpecialValueFor("slow_percent");
    }
}
```

### 应用 Modifier

```typescript
// 在技能的 OnSpellStart 中
target.AddNewModifier(
    caster,           // 施加者
    this,             // 来源技能
    "modifier_training_slow",  // Modifier 类名
    { duration: 3.0 } // 参数
);
```

## 4.3 常用 Modifier 属性函数

### 数值修改

| 函数 | 说明 |
|------|------|
| `GetModifierMoveSpeedBonus_Percentage()` | 移速加成（百分比） |
| `GetModifierAttackSpeedBonus_Constant()` | 攻速加成 |
| `GetModifierPhysicalArmorBonus()` | 护甲加成 |
| `GetModifierBonusDamageOutgoing_Percentage()` | 输出伤害加成 |
| `GetModifierIncomingDamage_Percentage()` | 受到伤害修改 |
| `GetModifierHealthBonus()` | 额外生命值 |
| `GetModifierManaBonus()` | 额外魔法值 |
| `GetModifierBaseAttack_BonusDamage()` | 额外攻击力 |

### 状态控制

| 函数 | 说明 |
|------|------|
| `CheckState()` | 返回状态集合（眩晕、沉默、无敌等） |

```typescript
CheckState(): Partial<Record<ModifierState, boolean>> {
    return {
        [ModifierState.STUNNED]: true,     // 眩晕
        [ModifierState.SILENCED]: true,    // 沉默
        [ModifierState.INVISIBLE]: true,   // 隐身
        [ModifierState.INVULNERABLE]: true, // 无敌
        [ModifierState.DISARMED]: true,    // 缴械
    };
}
```

## 4.4 Modifier 事件回调

| 事件 | 触发时机 |
|------|----------|
| `OnCreated(params)` | Modifier 被创建时 |
| `OnDestroy()` | Modifier 被移除时 |
| `OnRefresh(params)` | Modifier 被刷新时（重复施加） |
| `OnIntervalThink()` | 定时触发（需要设置 `StartIntervalThink`） |
| `OnAttackLanded(event)` | 攻击命中时 |
| `OnDealDamage(event)` | 造成伤害时 |
| `OnTakeDamage(event)` | 受到伤害时 |
| `OnDeath(event)` | 死亡时 |

### 持续伤害示例 (DOT)

```typescript
@registerModifier()
export class modifier_training_dot extends BaseModifier {
    damage_per_tick!: number;

    OnCreated(params: object): void {
        if (!IsServer()) return;
        this.damage_per_tick = this.GetAbility()!.GetSpecialValueFor("damage_per_second");
        this.StartIntervalThink(1.0); // 每秒触发一次
    }

    OnIntervalThink(): void {
        ApplyDamage({
            victim: this.GetParent(),
            attacker: this.GetCaster()!,
            damage: this.damage_per_tick,
            damage_type: DamageTypes.MAGICAL,
            ability: this.GetAbility(),
        });
    }

    IsDebuff(): boolean { return true; }
    IsPurgable(): boolean { return true; }

    // 设置特效
    GetEffectName(): string {
        return "particles/units/heroes/hero_viper/viper_poison_debuff.vpcf";
    }

    GetEffectAttachType(): ParticleAttachment {
        return ParticleAttachment.ABSORIGIN_FOLLOW;
    }
}
```

## 4.5 光环 Modifier

光环由两个 Modifier 组成：一个"光环提供者"和一个"光环效果"。

```typescript
// 光环提供者（挂在光环携带者身上）
@registerModifier()
export class modifier_training_aura extends BaseModifier {
    IsAura(): boolean { return true; }
    IsHidden(): boolean { return true; }

    GetAuraRadius(): number {
        return this.GetAbility()!.GetSpecialValueFor("aura_radius");
    }

    GetAuraSearchTeam(): UnitTargetTeam {
        return UnitTargetTeam.FRIENDLY;
    }

    GetAuraSearchType(): UnitTargetType {
        return UnitTargetType.HERO + UnitTargetType.BASIC;
    }

    GetModifierAura(): string {
        return "modifier_training_aura_effect"; // 光环效果的类名
    }
}

// 光环效果（自动施加给范围内的单位）
@registerModifier()
export class modifier_training_aura_effect extends BaseModifier {
    DeclareFunctions(): ModifierFunction[] {
        return [ModifierFunction.PHYSICAL_ARMOR_BONUS];
    }

    GetModifierPhysicalArmorBonus(): number {
        return this.GetAbility()!.GetSpecialValueFor("bonus_armor");
    }
}
```

## 4.6 粒子特效系统

### 创建粒子特效

```typescript
// 创建特效
const particle = ParticleManager.CreateParticle(
    "particles/your_particle.vpcf",       // 特效路径
    ParticleAttachment.ABSORIGIN_FOLLOW,  // 附着方式
    target                                 // 附着单位
);

// 设置控制点（Control Point）
ParticleManager.SetParticleControl(particle, 0, startPosition);
ParticleManager.SetParticleControl(particle, 1, endPosition);

// 释放特效索引（特效播放完毕后自动清理）
ParticleManager.ReleaseParticleIndex(particle);
```

### 常用附着方式

| 附着方式 | 说明 |
|----------|------|
| `WORLDORIGIN` | 世界原点 |
| `ABSORIGIN` | 单位脚底（不跟随） |
| `ABSORIGIN_FOLLOW` | 单位脚底（跟随移动） |
| `OVERHEAD_FOLLOW` | 单位头顶（跟随移动） |
| `CUSTOMORIGIN` | 自定义位置 |

### 在 Modifier 中使用特效

```typescript
// 方式一：通过 GetEffectName（简单场景）
GetEffectName(): string {
    return "particles/units/heroes/hero_cm/cm_frostbite.vpcf";
}

// 方式二：手动管理（复杂场景）
OnCreated(): void {
    if (!IsServer()) return;
    this.particleIndex = ParticleManager.CreateParticle(
        "particles/my_effect.vpcf",
        ParticleAttachment.ABSORIGIN_FOLLOW,
        this.GetParent()
    );
}

OnDestroy(): void {
    if (!IsServer()) return;
    if (this.particleIndex) {
        ParticleManager.DestroyParticle(this.particleIndex, false);
        ParticleManager.ReleaseParticleIndex(this.particleIndex);
    }
}
```

## 4.7 寻找游戏内的特效资源

想要使用原版 Dota 2 的特效？可以通过以下方式查找：

1. 使用 **ValveResourceFormat (VRF)** 浏览 `dota 2 beta/game/dota/pak01_dir.vpk`
2. 在 `particles/` 目录下按英雄名查找
3. 常用路径格式：`particles/units/heroes/hero_xxx/xxx_ability.vpcf`

## 练习

1. **练习 A**：创建一个眩晕 Modifier，持续 2 秒，带有眩晕特效
2. **练习 B**：实现一个持续回血的 Buff（每秒恢复 X 点生命）
3. **练习 C**：创建一个减甲光环（参考影魔的魂之挽歌光环）
4. **练习 D**：将第三章的技能加上合适的粒子特效

## 下一章

Modifier 和特效系统掌握后，我们来挑战 [进阶技能机制](./05-advanced-mechanics.md)。
