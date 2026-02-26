## 部署到 Vercel

### 方式一：通过 Vercel 控制台（推荐）

1. 将仓库推送到 GitHub/GitLab。
2. 打开 Vercel 控制台，Import Project 并选择该仓库。
3. 保持默认设置即可（本项目已提供 `vercel.json`，前端输出目录为 `dist`，后端 API 在 `/api`）。
4. 点击 Deploy。

部署完成后：
- 前端：`https://<你的域名>/`
- 后端健康检查：`https://<你的域名>/api/health`
- 艺人列表：`https://<你的域名>/api/artists`

### 方式二：使用 Vercel CLI

1. 安装并登录：
   - `npm.cmd i -g vercel`
   - `vercel login`
2. 预览部署：`vercel`
3. 生产部署：`vercel --prod`

## 重要说明（数据库）

本项目使用 SQLite。
- 本地开发：数据库文件默认在项目根目录 `kpop.db`。
- Vercel 部署：数据库文件会创建在临时目录（无状态环境），实例重启后可能重建并重新种子化。

如需持久化数据（可编辑后台、长期保存导入结果），建议切换到托管数据库（例如 Postgres / Turso 等）。
