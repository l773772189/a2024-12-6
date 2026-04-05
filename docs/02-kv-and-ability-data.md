# 第二章：KV 系统与技能数据

> 难度：★★☆☆☆ | 预计学习时间：2-3 小时

## 学习目标

- 理解 KeyValue (KV) 数据格式
- 掌握技能 KV 的基本结构
- 学会使用 Excel 管理 KV 数据
- 了解 DataDriven 与 Lua/TypeScript 技能的区别

## 2.1 什么是 KV (KeyValue)

KV 是 Valve 引擎使用的数据格式，类似于 JSON，用于定义游戏中的各种数据。Dota 2 中几乎所有的游戏数据都是通过 KV 定义的。

### KV 基本语法

```
"技能名称"
{
    "key1"    "value1"
    "key2"    "value2"

    "嵌套块"
    {
        "key3"    "value3"
    }
}
```

### KV 与 JSON 的对比

```
// KV 格式
"my_ability"
{
    "AbilityBehavior"    "DOTA_ABILITY_BEHAVIOR_UNIT_TARGET"
    "AbilityUnitDamageType"    "DAMAGE_TYPE_MAGICAL"
    "AbilityCooldown"    "10.0"
}

// 等价的 JSON
{
    "my_ability": {
        "AbilityBehavior": "DOTA_ABILITY_BEHAVIOR_UNIT_TARGET",
        "AbilityUnitDamageType": "DAMAGE_TYPE_MAGICAL",
        "AbilityCooldown": "10.0"
    }
}
```

## 2.2 技能 KV 详解

一个完整的技能 KV 定义通常放在 `game/scripts/npc/npc_abilities_custom.txt` 中。

### 基本字段说明

| 字段 | 说明 | 示例值 |
|------|------|--------|
| `BaseClass` | 技能基类 | `ability_datadriven` 或 `ability_lua` |
| `AbilityTextureName` | 技能图标 | `zuus_arc_lightning` |
| `AbilityBehavior` | 技能行为 | `DOTA_ABILITY_BEHAVIOR_UNIT_TARGET` |
| `AbilityUnitTargetTeam` | 目标队伍 | `DOTA_UNIT_TARGET_TEAM_ENEMY` |
| `AbilityUnitTargetType` | 目标类型 | `DOTA_UNIT_TARGET_HERO \| DOTA_UNIT_TARGET_BASIC` |
| `AbilityUnitDamageType` | 伤害类型 | `DAMAGE_TYPE_MAGICAL` |
| `AbilityCooldown` | 冷却时间 | `10.0 9.0 8.0 7.0`（对应4个等级） |
| `AbilityManaCost` | 魔法消耗 | `100 120 140 160` |
| `AbilityCastRange` | 施法距离 | `600` |
| `AbilityCastPoint` | 施法前摇 | `0.3` |

### 技能行为类型 (AbilityBehavior)

| 行为 | 说明 |
|------|------|
| `DOTA_ABILITY_BEHAVIOR_NO_TARGET` | 无目标（按下即释放） |
| `DOTA_ABILITY_BEHAVIOR_UNIT_TARGET` | 指向单位 |
| `DOTA_ABILITY_BEHAVIOR_POINT` | 指向地点 |
| `DOTA_ABILITY_BEHAVIOR_PASSIVE` | 被动技能 |
| `DOTA_ABILITY_BEHAVIOR_CHANNELLED` | 持续施法（吟唱） |
| `DOTA_ABILITY_BEHAVIOR_TOGGLE` | 切换型技能 |
| `DOTA_ABILITY_BEHAVIOR_AURA` | 光环技能 |
| `DOTA_ABILITY_BEHAVIOR_AOE` | 显示 AOE 范围指示器 |

多个行为可以用 `|` 组合，例如：
```
"AbilityBehavior"  "DOTA_ABILITY_BEHAVIOR_POINT | DOTA_ABILITY_BEHAVIOR_AOE"
```

### 伤害类型 (AbilityUnitDamageType)

| 类型 | 说明 |
|------|------|
| `DAMAGE_TYPE_MAGICAL` | 魔法伤害（受魔抗减免） |
| `DAMAGE_TYPE_PHYSICAL` | 物理伤害（受护甲减免） |
| `DAMAGE_TYPE_PURE` | 纯粹伤害（不受减免） |

## 2.3 自定义技能数据 (AbilitySpecial / AbilityValues)

通过 `AbilitySpecial` 或 `AbilityValues` 可以定义技能的自定义数值，支持多等级。

### AbilitySpecial 写法（传统）

```
"AbilitySpecial"
{
    "01"
    {
        "var_type"    "FIELD_FLOAT"
        "damage"      "100 200 300 400"
    }
    "02"
    {
        "var_type"    "FIELD_FLOAT"
        "radius"      "300"
    }
    "03"
    {
        "var_type"    "FIELD_FLOAT"
        "duration"    "3.0 4.0 5.0 6.0"
    }
}
```

### AbilityValues 写法（新版，推荐）

```
"AbilityValues"
{
    "damage"      "100 200 300 400"
    "radius"      "300"
    "duration"    "3.0 4.0 5.0 6.0"
}
```

## 2.4 使用 Excel 管理 KV 数据

本项目支持使用 Excel 来管理 KV 数据，比直接编辑文本文件更直观方便。

### 使用方法

1. 在 `excels/` 目录下编辑 `kv.xlsx`
2. `yarn dev` 会自动监听文件变化，将 Excel 内容转换为 KV 文件
3. 转换后的 KV 文件会自动放到 `game/scripts/npc/` 目录

### Excel 表格格式

| 列 | 说明 |
|----|------|
| 第一列 | 技能/单位/物品的名称（Key） |
| 其余列 | 对应的属性和值 |

具体的 Excel 格式请参考 `excels/kv.xlsx` 中的示例。

## 2.5 DataDriven vs TypeScript 技能

| 特点 | DataDriven | TypeScript (TSTL) |
|------|-----------|-------------------|
| 实现方式 | 纯 KV 配置 | 代码编写 |
| 灵活性 | 较低 | 很高 |
| 学习难度 | 较低 | 中等 |
| 适用场景 | 简单技能 | 复杂技能逻辑 |
| 热更新 | 支持 | 需要重新编译 |
| 调试 | 困难 | 较容易 |

**建议**：本训练营推荐使用 TypeScript 来开发技能，既能享受类型安全的好处，又能处理复杂的游戏逻辑。

## 练习

1. 在 `game/scripts/npc/` 目录下查看已有的 KV 文件结构
2. 尝试在 `excels/kv.xlsx` 中添加一个简单的技能定义
3. 运行 `yarn dev`，观察 Excel 到 KV 的转换过程
4. 修改技能的 `AbilityCooldown` 和 `AbilityManaCost`，在游戏中验证效果

## 下一章

掌握了 KV 基础后，接下来我们开始 [基础技能开发](./03-basic-abilities.md)。
