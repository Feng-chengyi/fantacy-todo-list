# 参与贡献

感谢你对 Fantacy Todo List 的兴趣。

## 开发环境

- Windows，Node.js ≥ 18（推荐 20+）
- `npm install` 安装依赖，`npm run dev` 启动开发模式

## 提交前检查

```bash
npm run typecheck
npm test
```

## 约定

- 核心逻辑（重复规则、统计、校验等）放在 `src/shared/`，并补单元测试
- 主进程与渲染进程只通过 `src/preload/` 暴露的白名单 API 通信
- 数据只存本地：不要引入任何遥测、统计上报或云端同步
- 提交信息建议使用 `feat:` / `fix:` / `docs:` / `refactor:` 前缀

## 报告问题

开 Issue 时请说明：Windows 版本、应用版本、复现步骤，以及期望与实际行为。涉及数据的问题请先导出备份再操作。
