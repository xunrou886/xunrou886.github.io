# 个人博客项目全流程

这个项目从一个静态博客开始，逐步做成可以登录、写图文笔记、保存草稿、管理历史版本的个人博客。本文用「发布一篇笔记」串起 Vue、Express、SQLite 和 GitHub Pages。照着走一遍，可以定位问题出在界面、请求、数据库，还是部署。

## 一眼看懂两条流程

```text
本机写作
浏览器里的 Vue 编辑器
    │ 点击「保存草稿」或「发布笔记」
    ▼
Vite 开发服务器（5173）
    │ 将 /api 请求转发到 Express
    ▼
Express 后端（3001）
    │ 校验登录身份、数据与版本
    ▼
SQLite
    │ 保存笔记和图片，返回笔记数据
    ▼
Vue 更新编辑器或跳转到阅读页

公网发布
SQLite 中已发布的笔记和图片
    ↓ 构建网页、导出数据
frontend/dist-pages
    ↓ 同步生成文件并推送到 GitHub
GitHub Pages 部署
    ↓ 打开公开站点核对
xunrou886.github.io
```

本机点「发布笔记」，会更新本机公开阅读页。公网更新还需要导出和推送。发布工作台可以比较两边的版本。

## 这个博客是怎样搭起来的

| 阶段 | 做了什么 | 在代码里从哪里看 |
| --- | --- | --- |
| 1. 搭页面 | 做首页公告板、笔记库、阅读页和管理页，用 Vue 连接交互。 | `frontend/src/App.vue`、`HomeBanner.vue` |
| 2. 接前后端 | 在 Vite 设置代理。浏览器用 Fetch 请求 Express，后端访问 SQLite。 | `frontend/vite.config.mjs`、`frontend/src/http.mjs`、`backend/app.mjs` |
| 3. 接站主登录 | 用 GitHub OAuth 授权，GitHub 回调后由后端确认绑定的站主账号并创建会话。 | `backend/github-oauth.mjs`、`backend/app.mjs` |
| 4. 做图文编辑 | 加 Markdown 工具栏、实时预览、图片上传、图片放大、自动恢复稿和历史版本。 | `frontend/src/NoteEditor.vue`、`NoteImageViewer.vue`、`note-recovery.js` |
| 5. 整理和管理笔记 | 加归档、标签、RSS、笔记互链、学习路线、回收站、图文 ZIP 和发布工作台。 | `NoteArchive.vue`、`ReadingRoutes.vue`、`NoteWorkbench.vue`、`backend/note-workbench.mjs` |
| 6. 分开本机与公网 | 本机运行完整应用。GitHub Pages 部署静态阅读版，导出已发布内容。 | `scripts/export-pages.mjs`、`frontend/src/pages-api.js` |

## 动手走一遍发布流程

1. **启动两端。** 在 PowerShell 进入项目目录运行下面的命令。打开本机首页，确认页面能加载。

   ```powershell
   Set-Location -LiteralPath 'F:\New project\personal-blog'
   npm.cmd run dev
   ```

2. **登录站主账号。** 打开登录窗口，选择管理员的 GitHub 登录。回调路由是 `/api/auth/github/callback`。浏览器回到博客后，请求 `/api/auth/session` 获取当前角色。
3. **在管理中心新建笔记。** 写标题、正文，试着插入一张图片。浏览器向 `POST /api/note-images` 上传图片，后端返回图片地址，编辑器把地址写进 Markdown。
4. **先保存草稿，再发布。** 新建笔记使用 `POST /api/notes`，后续更新使用 `PATCH /api/notes/:id`。后端根据提交的版本检查有没有被另一个页面修改过。
5. **确认本机阅读效果。** 发布后打开文章，检查正文、目录和图片放大。也可以刷新页面，确认内容已经写到数据库。浏览器的自动恢复稿用于找回未手动保存的文字，数据库中的历史用于回看已保存版本。
6. **需要同步公网时再导出。** 运行以下命令，把 `frontend/dist-pages` 的生成文件同步到 GitHub Pages 仓库并推送。部署成功后打开公网文章核对结果。

   ```powershell
   npm.cmd run build:pages
   npm.cmd run export:pages
   ```

[本机首页](http://127.0.0.1:5173/) · [发布工作台](#workbench) · [GitHub Pages](https://xunrou886.github.io/)

## 自主排查，从现象找到哪一步出错

| 现象 | 第一处观察 | 下一步 |
| --- | --- | --- |
| 本机首页打不开 | 终端里是否显示 Vite 已启动。 | 检查是否从项目目录运行了 `npm.cmd run dev`，再看端口占用或终端报错。 |
| 页面打开了，笔记读不出来 | 开发者工具 → Network → `/api/notes`。 | 检查 `/api/health`。接口也失败时看后端日志和 Vite 代理。 |
| 登录后仍没有管理入口 | Network 里查看 `/api/auth/session` 的角色。 | 用同一个主机名访问博客，核对 GitHub 登录回调地址。 |
| 保存时报 403 或 409 | 查看响应 JSON 和请求编号。 | 403 检查登录会话与请求来源；409 表示笔记版本冲突，先保留正文，再重新加载。 |
| 本机有文章，公网没有 | 检查 `frontend/dist-pages/published-notes.json` 是否含这篇笔记。 | 导出正确后，再看 GitHub Actions 的部署记录与公网页面。 |

修改代码后，可以用 `npm.cmd test` 验证接口和权限，再用 `npm.cmd run build` 验证前端能构建。需要备份真实笔记时运行 `npm.cmd run db:backup`。数据库、会话数据和 OAuth 配置应留在本机私人目录。
