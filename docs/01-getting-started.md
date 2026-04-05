# 第一章：环境搭建与基础概念

> 难度：★☆☆☆☆ | 预计学习时间：1-2 小时

## 学习目标

- 了解 Dota 2 自定义游戏的基本概念
- 完成开发环境的搭建
- 运行你的第一个自定义游戏地图
- 理解项目的文件结构

## 1.1 什么是 Dota 2 自定义游戏

Dota 2 自定义游戏（Custom Game）是基于 Valve 的 Source 2 引擎开发的游戏模式。通过 Dota 2 Workshop Tools，开发者可以：

- 创建全新的游戏模式和玩法
- 设计自定义英雄、技能和物品
- 制作自定义地图和场景
- 开发自定义 UI 界面

知名的自定义游戏包括：刀塔自走棋（Auto Chess）、Overthrow、Cavern 等。

## 1.2 开发环境搭建

### 1.2.1 必装软件

1. **Dota 2**：通过 Steam 安装
2. **Dota 2 Workshop Tools**：在 Steam 中，右键 Dota 2 → 属性 → DLC → 勾选 "Dota 2 Workshop Tools DLC"
3. **Node.js**（>= 16.0.0）：[下载地址](https://nodejs.org/)
4. **Visual Studio Code**：[下载地址](https://code.visualstudio.com/)
5. **Git**：[下载地址](https://git-scm.com/)

### 1.2.2 推荐安装

- **ValveResourceFormat**：用于反编译 Valve 资源文件
- **Photoshop / GIMP**：用于编辑贴图素材
- **Blender**（Steam 免费）：用于模型编辑

### 1.2.3 项目初始化

```bash
# 克隆项目
git clone <你的仓库地址>
cd <项目目录>

# 安装依赖（如果网络不佳，可以先切换镜像源）
yarn config set registry https://registry.npmmirror.com
yarn install

# 安装完成后，项目会自动将 content 和 game 文件夹
# 链接到 dota 2 beta/dota_addons/ 目录
```

### 1.2.4 VSCode 推荐插件

在项目的 `.vscode` 目录中已经配置了推荐插件，打开项目后 VSCode 会提示安装：

- ESLint - 代码规范检查
- Prettier - 代码格式化
- TypeScript 相关插件

## 1.3 项目结构总览

```
项目根目录/
├── content/                 # 对应 dota 2 beta/content/dota_addons/你的项目
│   ├── maps/               # 地图源文件（.vmap）
│   └── panorama/           # UI 源文件
│       └── src/            # React-Panorama UI 源码
│
├── game/                    # 对应 dota 2 beta/game/dota_addons/你的项目
│   ├── scripts/
│   │   ├── npc/           # KV 数据文件（技能、单位、物品等）
│   │   └── src/           # TypeScript 游戏逻辑源码
│   ├── resource/           # 资源文件
│   └── maps/              # 编译后的地图文件
│
├── excels/                  # Excel 数据表（会自动转换为 KV）
├── scripts/                 # 构建和辅助脚本
├── gulpfile.ts             # Gulp 构建配置
└── package.json            # 项目配置
```

### 关键概念

| 概念 | 说明 |
|------|------|
| **content** | 存放需要编译的源资源（地图、UI） |
| **game** | 存放游戏运行时需要的文件 |
| **KV (KeyValue)** | Valve 的数据格式，用于定义技能、物品等 |
| **NPC** | 非玩家角色，在 Dota 2 中泛指所有可交互的单位 |
| **Panorama** | Valve 的 UI 框架 |

## 1.4 启动你的第一张地图

```bash
# 启动开发模式（保持运行）
yarn dev

# 在另一个终端窗口启动游戏
yarn launch
```

启动后，Dota 2 Workshop Tools 会打开。你可以：

1. 在 Hammer 编辑器中打开或创建地图
2. 使用控制台命令加载地图进行测试
3. 在游戏中使用 `-refresh` 等指令热更新代码

## 1.5 开发工作流

```
编辑代码/KV/Excel
       ↓
  yarn dev 自动监听
       ↓
  自动编译 TypeScript → Lua
  自动转换 Excel → KV
  自动打包 React UI
       ↓
  游戏中测试验证
       ↓
  重复迭代
```

## 练习

1. 完成开发环境的搭建
2. 成功运行 `yarn dev` 并确保没有报错
3. 通过 `yarn launch` 启动 Dota 2 Workshop Tools
4. 浏览项目文件结构，熟悉各个目录的用途

## 下一章

准备好了吗？接下来我们将学习 [KV 系统与技能数据](./02-kv-and-ability-data.md)。
