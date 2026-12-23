# 参与贡献

感谢对 VideoAIGuard 的关注与支持。

## 仓库分工

- **[VideoAIGuard/plugin](https://github.com/VideoAIGuard/plugin)**：Chrome / Edge / Firefox 浏览器扩展源码。
- **[VideoAIGuard/server](https://github.com/VideoAIGuard/server)**：共享缓存网关、AI 评论复核服务与实时审核看板。

## 本地开发

### 浏览器扩展（`plugin`）

```bash
git clone https://github.com/VideoAIGuard/plugin.git
cd plugin
npm install
npm test
npm run build
```

构建完成后，在浏览器扩展管理页开启开发者模式，加载 `builds/chrome/` 或 `builds/firefox/` 即可调试。

### 共享后端（`server`）

```bash
git clone https://github.com/VideoAIGuard/server.git
cd server/server
npm install
npm test
```

## 提交规范

1. 建议基于 `dev`（扩展仓库）或 `main`（后端仓库）切出独立功能分支进行开发。
2. 提交信息推荐使用 Conventional Commits 前缀：`feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`chore:`。
3. 提交 PR 前请确保所有单元测试通过、TypeScript 零报错，且不包含任何真实 API Key、`.env` 文件或临时调试产物。
