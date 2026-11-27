---
title: 从映码 5.0 到博客迁移
date: 2026-11-27
tags:
    - LumaRecode
    - Hexo
    - 网站维护
categories:
    - 项目记录
---

这轮更新从映码 5.0 的跨平台发布开始，后来一路做到 Microsoft Store 上架、个人主页改版和 Hexo 博客迁移。许多问题都是在快要发布时才看清的。安装包里的图标路径、手机上的页脚，以及构建机器的时区，都能直接影响最后交到用户手里的东西。

<!-- more -->

## 映码 5.0 跨平台发布

从 4.4.3 升到 5.0，映码第一次同时发布 Windows 11 和 Apple Silicon Mac 版本。Windows 界面使用 WinUI 3，Mac 使用 SwiftUI，两端共用 C/C++ 与 Rust 实现的转码核心。素材探测、帧索引、编码规划和输出校验都走这套核心。Windows 的快速分享扩展了硬件编码器选择，预览可以连续播放和逐帧定位。Mac 则加入了原生预览、按帧裁剪、单帧导出和实况照片工作流。 [5.0 发布说明](https://github.com/MIKU552/LumaRecode/releases/tag/v5.0.0)

Mac 的两处问题是在实际试用时发现的。右侧设置栏里的单帧导出入口容易被挤到视野下方，预览下方的素材信息也会被窗口底栏遮住。后来把单帧导出放到底栏，并让视频和音频信息有足够的显示空间。构建方面，大体积的 Full DMG 改为先写入可写磁盘映像，再压缩成分发包。 [macOS 布局和打包修复](https://github.com/MIKU552/LumaRecode/commit/4fa2a12) · [Full DMG 构建修复](https://github.com/MIKU552/LumaRecode/commit/b6c79bd)

构建日志里成串的源码压缩包，主要是为随包分发的 FFmpeg 及相关依赖准备对应源码。我们试过将源码收集拆成独立任务，与应用构建并行。考虑到下载、暂存和任务之间传递文件的开销，最后把打包放回各平台的构建任务。内置 FFmpeg 的正式分发包使用 9.1，同时提供对应源码和校验和。Mac 用户可以选择自带依赖的 Full DMG，或使用已有 FFmpeg 的标准 DMG。需要另外安装 .NET Runtime 的选项会在 Windows 下载表里标出。 [构建调整](https://github.com/MIKU552/LumaRecode/commit/5876aa2) · [安装与分发说明](https://github.com/MIKU552/LumaRecode/blob/main/docs/dependencies.md)

重构合回 `main` 后，正式版本也从 `main` 发出。这次把 4.4.3 到 5.0 的主要变化写进大版本说明，按系统、架构和包型整理了下载表。官网用一个入口进入 Releases，读者可以在表里找到 Windows 的 MSI、ZIP 或 EXE，也能快速区分两个 Mac DMG。下载指引表格也纳入了之后的发布流程。 [映码官网](https://lumarecode.miku552.top/zh/) · [GitHub Releases](https://github.com/MIKU552/LumaRecode/releases)

## Microsoft Store 上架和 Windows 修复

第一次上架是在 Partner Center 手动提交的。流程包括选择类别、填写年龄分级、上传含 x64 和 ARM64 的商店包，以及准备简体中文、英语、日语和西班牙语的商店资料。截图统一成四张，先放浅色的「视频转换与素材信息」和「从视频导出图片」，再放同样两页的深色截图。应用上架后，把四种语言的附加许可条款都改为链接到通用 Releases 页，方便用户查找各版本随包分发的 FFmpeg 对应源码。 [Microsoft Store 商店页](https://apps.microsoft.com/detail/9N71VF8GJT6F)

商店后续更新接到了 GitHub Actions。正式 GitHub Release 成功发布后，工作流会核对同一次发布里的商店包并提交认证。发布与送审之间少了一次手动触发，商店审核仍由 Partner Center 处理。 [项目发布文档](https://github.com/MIKU552/LumaRecode/blob/main/docs/dependencies.md)

上架后先后发了三个小版本。5.0.1 补了透明和高分辨率图标，实际安装时任务栏仍然有底板，开始菜单里的图标也仍然模糊。5.0.2 修正了打包资源与应用清单之间的路径，让 Windows 能找到对应的图标。5.0.3 处理了启动时的后台控制台和黑色首帧，用随主题变化的启动图标衔接主界面，还添加了原生亚克力选项，去掉了整个窗口悬停时误弹出的 Esc 提示。 [5.0.3 发布页](https://github.com/MIKU552/LumaRecode/releases/tag/v5.0.3) · [版本记录](https://github.com/MIKU552/LumaRecode/blob/main/CHANGELOG.md)

## 项目网站、个人主页和域名

映码官网换上了重新截取的四语界面图。外观按钮改成太阳和月亮图标，点开后可以选跟随系统、浅色和深色，默认跟随系统。主题切换会更新整页的颜色，应用截图也会跟着切换。 [映码官网](https://lumarecode.miku552.top/zh/)

个人主页统一使用 **MIKU552** 这个名字。我用 Material 3 Expressive 的大色块和圆角重做了布局，把薄荷青、深青和淡紫用在不同的页面层级。`#39C5BB` 作为配色参考。主页支持四种语言和三种外观，窄屏下项目卡片纵向排列。页面很短时，页脚贴住浏览器视口底部，内容很长时则随页面自然向下。主页和博客也用了同一个公开联系邮箱。 [新版个人主页](https://www.miku552.top/) · [Material 3](https://m3.material.io/get-started)

域名迁移时遇到的实际障碍是 `www` 的 HTTPS 证书。先保留裸域的访问入口，等 Cloudflare Pages 上的新站和证书可用，再将 `miku552.top` 永久重定向到 `www.miku552.top`。这条 301 会带上原有路径和查询参数。主站源码继续放在 GitHub，推送后由 Cloudflare Pages 自动发布。规范网址、各语言页面的关联链接和站点地图一起切到了 `www`。Google Search Console 也读取了新站点地图，主站、映码官网和博客的站点地图都在同一个网域资源下管理。 [Cloudflare 域名跳转说明](https://developers.cloudflare.com/fundamentals/manage-domains/redirect-domain/)

## Hexo 博客自动部署和历史清理

博客「关于」页改用了新的主页地址，主题里的 GitHub 和邮件按钮换成了本地图标。Diaspora 上游已经归档，所以这次在检入仓库的那份主题里修模板和配置。清理旧文章时也找回了一篇原正文，把作者想略去的服务名留成占位符。 [博客关于页](https://hexo.miku552.top/about/) · [Diaspora 主题](https://github.com/Fechin/hexo-theme-diaspora)

博客从本地编译后推送静态网页，改成了提交 Hexo 源码后自动发布。推送 `hexo` 分支会让 GitHub Actions 用 `npm ci` 安装锁定的依赖，再用 `npm run build` 生成 `public/` 交给 GitHub Pages。切换后发现，构建机器的默认时区会让两篇文章的日期路径提前一天。给构建步骤设置和博客一致的时区后，原来的文章链接和站点地图都能继续使用。 [博客部署工作流](https://github.com/MIKU552/hexo-blog/blob/hexo/.github/workflows/pages.yml) · [Hexo 部署文档](https://hexo.io/docs/github-pages)

隐私清理最后还查了提交记录、历史文件和 Issues。重写公开分支之后，抽查时仍能用旧提交地址读到早期内容。因此把清理过的历史迁到了一个独立的新仓库，同时迁移了保留的讨论及其评论。博客的自动部署和原域名在新仓库验通后，才删除旧仓库。删除后重新从公开接口抽查，旧仓库和相关旧提交都已无法访问。 [新博客仓库](https://github.com/MIKU552/hexo-blog)
