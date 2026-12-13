# Fantacy Todo List

一款 Windows 桌面日历待办应用，内置 2D 桌宠陪伴。

所有数据都保存在你自己的电脑上：无需注册账号，没有云端同步，没有广告，没有遥测。断网也能完整使用，卸载应用也不会删除你的数据。

## 下载

[下载 Windows 安装包（v3.2.0）](https://github.com/Feng-chengyi/fantacy-todo-list/releases/tag/v3.2.0) — 安装包未做代码签名，SmartScreen 提示时点击「更多信息」→「仍要运行」即可。

## 界面

![主界面（示例数据）](docs/screenshots/main.png)

![时间轴（示例数据）](docs/screenshots/timeline.png)

## 功能

### 日历与待办

- **月历 / 周视图**：无限滚动翻月，今日任务一目了然；顶部一键切换周视图
- **待办集**：按分组管理任务，收集箱先收纳未定日期的想法，想清楚再安排到具体日期
- **优先级**：高 / 中 / 低三档，颜色区分
- **重复任务**：每天 / 每周 / 每月 / 每年 / 自定义间隔，支持结束日期与次数；某一天可单独完成或跳过，不影响其他日期
- **拖拽改期**：拖拽任务即可改期，重复任务整体平移，不生成新任务
- **放弃状态**：保留记录，但不再占用注意力
- **全局搜索与快捷键**：快速找到任务，键盘优先操作

### 计时与统计

- **正向计时**：任务卡一键开始计时，悬浮窗常驻桌面；结束时用时累加进任务，不足 5 秒的计时不计入统计
- **专注统计**：累计次数 / 时长 / 日均，支持按日、周、月与自定义区间查看分布
- **时间轴与年度回顾**：回看任务与专注的时间分布

### 2D 桌宠

- 常驻桌面陪伴，内置「泡泡猫 / 星灵 / 像素豆」三个自绘角色
- 待机呼吸、随机眨眼、点击反应；完成待办时撒花庆祝
- 拖拽实时跟随、滚轮调整大小、右键菜单切换角色与查看今日待办
- **自定义桌宠**：用一张照片或表情包在本地制作专属桌宠（自动去背景、像素化、合成动画帧），可导出 `.petpack` 文件分享给他人导入，图片全程不上传

### 主题与提醒

- 自定义主题配色，支持日落自动切换
- 任务提醒与倒数日，桌宠气泡提示今日待办

### 数据安全

- 任务数据以 JSON 保存在本地：`%APPDATA%\fantacy-todo-list-react\fantacy-todo-list\`
- 一键导出完整数据（任务 + 配置）备份，导入时校验后恢复
- 不联网、不上传、无遥测；卸载应用不会删除数据

## 快速开始

环境要求：Windows，Node.js ≥ 18（推荐 20+）

```bash
npm install   # 安装依赖（.npmrc 已配置镜像加速，海外用户可删除该文件走官方源）
npm run dev   # 开发模式运行（日历主窗口 + 桌宠窗口）
```

## 打包安装包

```bash
npm run build:win   # 生成 Windows NSIS 安装包到 dist/
```

安装包为 `dist/Fantacy Todo List Setup *.exe`，双击安装即可。

## 测试与检查

```bash
npm run typecheck   # TypeScript 类型检查（node + web）
npm test            # 单元测试（Vitest，覆盖重复引擎、统计、校验等核心逻辑）
npm run build       # 构建 main / preload / renderer 三端产物
```

## 技术栈

Electron · React 18 · Vite · TypeScript · Tailwind CSS · Zustand · @dnd-kit · date-fns

## 项目结构

```
fantacy-todo-list/
├── electron.vite.config.ts   # electron-vite 三端构建配置
├── electron-builder.yml      # 打包配置（NSIS）
├── resources/                # 应用图标
├── scripts/                  # 图标与桌宠精灵图生成脚本
├── docs/                     # PRD / 架构 / 增量设计 / 代码导读
└── src/
    ├── shared/               # 跨进程共享类型、核心逻辑与单元测试
    ├── main/                 # Electron 主进程（窗口 / 托盘 / 存储 / IPC）
    ├── preload/              # 预加载脚本（contextBridge 白名单）
    ├── renderer/             # 主窗口（日历待办 UI）
    └── pet/                  # 桌宠窗口（精灵图渲染与交互）
```

## 设计文档

- [产品需求文档](./docs/01-PRD.md)
- [架构设计](./docs/02-Architecture.md)
- [P1 增量设计](./docs/03-增量设计-P1.md)
- [代码导读](./docs/04-Code-Wiki.md)

## 参与贡献

欢迎 Issue 与 PR，见 [CONTRIBUTING.md](./CONTRIBUTING.md)。版本变化见 [CHANGELOG.md](./CHANGELOG.md)。

## 许可

源代码以 [MIT 许可](./LICENSE) 发布。桌宠为纯 2D 自绘角色，无第三方运行时资产，见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
