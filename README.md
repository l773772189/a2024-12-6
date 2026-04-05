# Dota 2 编辑器技能训练营

> 从零开始，系统学习 Dota 2 自定义游戏技能开发

本仓库是 **Dota 2 编辑器技能训练营** 的配套文案仓库，包含完整的教学文档、练习项目和参考资料。基于 [x-template](https://github.com/XavierCHN/x-template) 模板构建，使用 TypeScript 进行开发。

## 训练营大纲

本训练营分为 **6 个阶段**，由浅入深，循序渐进：

| 阶段 | 内容 | 难度 |
|------|------|------|
| 第一章 | [环境搭建与基础概念](./docs/01-getting-started.md) | ★☆☆☆☆ |
| 第二章 | [KV 系统与技能数据](./docs/02-kv-and-ability-data.md) | ★★☆☆☆ |
| 第三章 | [基础技能开发](./docs/03-basic-abilities.md) | ★★★☆☆ |
| 第四章 | [Modifier 与特效系统](./docs/04-modifiers-and-particles.md) | ★★★☆☆ |
| 第五章 | [进阶技能机制](./docs/05-advanced-mechanics.md) | ★★★★☆ |
| 第六章 | [综合实战项目](./docs/06-final-project.md) | ★★★★★ |

## 快速开始

### 环境要求

- Node.js >= 16.0.0
- Dota 2 及 Dota 2 Workshop Tools
- Visual Studio Code（推荐）
- Git

### 安装步骤

```bash
# 1. 克隆本仓库
git clone https://github.com/l773772189/a2024-12-6.git
cd a2024-12-6

# 2. 安装依赖
yarn install

# 3. 启动开发模式
yarn dev

# 4. 启动游戏测试
yarn launch map_name
```

## 目录结构

```
.
├── docs/                    # 教学文档
│   ├── 01-getting-started.md
│   ├── 02-kv-and-ability-data.md
│   ├── 03-basic-abilities.md
│   ├── 04-modifiers-and-particles.md
│   ├── 05-advanced-mechanics.md
│   └── 06-final-project.md
├── content/                 # 地图与 UI 资源
│   ├── maps/
│   └── panorama/
├── game/                    # 游戏逻辑
│   ├── scripts/
│   │   ├── npc/            # KV 技能数据
│   │   └── src/            # TypeScript 源码
│   ├── resource/
│   └── maps/
├── excels/                  # Excel 数据表
│   └── kv.xlsx
└── scripts/                 # 构建脚本
```

## 你将学到什么

- **KV 系统**：掌握 Dota 2 KeyValue 数据格式，学会配置技能、物品、单位等数据
- **技能开发**：从简单的点目标技能到复杂的组合技能，系统掌握技能开发流程
- **Modifier 系统**：理解 Buff/Debuff 机制，学会创建各种状态效果
- **粒子特效**：学会使用和控制粒子特效，让技能表现更生动
- **TypeScript 开发**：使用 TypeScript 代替 Lua，享受类型安全和现代开发体验
- **UI 开发**：使用 React-Panorama 开发自定义游戏界面

## 练习项目

每章都包含配套练习，难度递增：

1. **练习一**：创建一个简单的主动技能（伤害 + 冷却）
2. **练习二**：使用 Excel 配置技能数据并生成 KV
3. **练习三**：开发一个带有弹道的指向性技能
4. **练习四**：实现一个带有持续效果的 Modifier
5. **练习五**：开发包含多段施法的复合技能
6. **毕业项目**：独立设计并实现一个完整英雄（含 4 个技能）

## 常用命令

| 命令 | 说明 |
|------|------|
| `yarn dev` | 启动开发模式，监听文件变化并自动编译 |
| `yarn launch [map_name]` | 启动 Dota 2 并载入地图 |
| `yarn prod` | 生成发布版本 |
| `yarn compile` | 编译源代码 |

## 参考资料

- [Dota 2 Workshop Tools Wiki](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools)
- [ModDota 社区](https://moddota.com/)
- [x-template 模板项目](https://github.com/XavierCHN/x-template)
- [React-Panorama](https://github.com/ark120202/react-panorama)
- [TypeScriptToLua](https://github.com/TypeScriptToLua/TypeScriptToLua)

## 许可证

MIT License
