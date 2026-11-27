# MIKU552 的 Hexo 博客

博客地址：[hexo.miku552.top](https://hexo.miku552.top/)。主题为 Diaspora。

文章、主题和站点配置维护在 `hexo` 分支。推送后，GitHub Actions 通过 `npm ci` 安装依赖，用 `npm run build` 生成 `public/`，再部署到 GitHub Pages。旧的 `master` 分支保留切换前的静态产物。

本地使用 Node.js 24。运行 `npm ci` 后，用 `npm run server` 预览，或用 `npm run build` 生成静态文件。
