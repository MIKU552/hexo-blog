---
title: 从一份 Mi-Log 配置到映码 5.0
date: 2026-11-27
tags:
    - LumaRecode
    - Hexo
    - 网站维护
categories:
    - 项目记录
---

映码起于一份小米 Mi-Log 的 ACES 配置包。我想知道手机拍下来的素材能不能用包里的 LUT，以及开启 Log 模式后，画面究竟保留了多少高光细节。那时还没有应用，桌上只有几段用来对比的录像。后来我想把这些素材直接转成能分享的 HDR 视频，才有了第一批 FFmpeg 脚本。

<!-- more -->

## 从检查配置包到第一次转码

配置包里有转 Rec.709 的 LUT 和供 DaVinci Resolve 使用的 DCTL。检查原片时，相机写入的录制标记确认它是 10 位 Mi-Log，但传递曲线没有用常见的标准标签。我还想知道，录制模式改变之后，画面里的细节有没有实际变化。于是固定感光度和白平衡，分档调整快门，对比普通录像和 Log 原片里同一处亮区域。一次测试中，Log 片段里原本看得见的纸面纹理，在曝光更高的一档就变成了平坦的亮块。后期再换 LUT，也找不回已经剪掉的高光。 [小米 Mi-Log ACES 配置](https://www.mi.com/global/product/aces/)

接下来试了在 Resolve 里通过 ACES 输出 HDR，也梳理了 BT.2020 色域、HLG 和 PQ 传递曲线各管什么。日常分享用不到每次都进剪辑软件，于是把对应的 Log 转换、10 位 HLG 输出和已有的编码参数接进 FFmpeg。最先处理 Mi-Log 和 DJI Pocket 3 的 D-Log M，随后加上 Samsung Log，用 APV 样片跑通了解码和转码。Pocket 3 还有个有意思的例子。D-Log M 素材的常规色彩字段可能写成 BT.709，要结合相机元数据判断输入。这个细节后来成了自动识别的一部分。 [早期转换与素材识别说明](https://github.com/MIKU552/LumaRecode/blob/v2.0.0/README.md)

## 从脚本到 Windows 应用

第一版界面用 PySide6 和 Qt 调用 FFmpeg，把 LUT 和之前测过的 H.264、HEVC、AV1 编码档放到一起。编码档多了以后，改为先选快速分享或软件归档，再挑编码器和质量。色彩处理也有了固定的入口，分成 Log 转 HDR、Log 转 SDR 和 HDR 转 SDR。选定 HDR 时，界面会收起不适用的编码档，输出后再核对位深、色域和传递曲线。这样同一套流程能从相机素材识别走到成片，少了几次手动填参数和查文件的步骤。 [2.0 使用说明](https://github.com/MIKU552/LumaRecode/blob/v2.0.0/README.md)

3.0 把 Windows 界面迁到了 WinUI 3。那一轮花了不少时间调窗口在不同宽度下的布局、主题、强调色和菜单动画，也把速度、已转换时长和预计剩余时间补到进度区。3.x 后来加了可供脚本调用的素材探测、转换预案和批量转码命令。界面从中英双语扩展到日语和西班牙语，项目在 3.8 定下了「映码 · LumaRecode」这个名字。 [映码版本记录](https://github.com/MIKU552/LumaRecode/blob/main/CHANGELOG.md)

4.0 把转换核心和命令行迁到 C#/.NET，图形界面与命令行共用编码规则，发行包也去掉了 Python 运行时。功能继续往素材处理延伸。4.2 补上 Apple Log 和 Apple Log 2，4.3 加入逐帧预览和裁剪，还能从视频导出 HDR AVIF、Ultra HDR JPEG 和 Android 动态照片。到 4.4.3，Windows 已经有 x64 和 ARM64 的自包含单文件版本。后来重构 5.0 时，这些已经在用的流程也一起带进了新架构。 [映码版本记录](https://github.com/MIKU552/LumaRecode/blob/main/CHANGELOG.md)

## 5.0 跨平台重构与发布

5.0 开始同时发布 Windows 11 和 Apple Silicon Mac 版本。Windows 继续用 WinUI 3，Mac 用 SwiftUI。两端共用 C/C++ 与 Rust 实现的核心，处理素材探测、帧索引、编码规划和输出校验。Mac 版试用时，有人发现单帧导出难以点到，预览下方的视频信息也被底栏挡住了。随后把导出入口移到底栏，并给素材信息留出了完整的显示空间。 [5.0 发布说明](https://github.com/MIKU552/LumaRecode/releases/tag/v5.0.0) · [macOS 布局修复](https://github.com/MIKU552/LumaRecode/commit/4fa2a12)

发布期间还试过把 FFmpeg 对应源码收集拆成单独任务，与应用构建一起跑。任务间要传递大文件，实际周转没有更省事，最后将打包放回各平台的构建任务。Mac 的 Full DMG 也改成先写入可写磁盘映像，再压缩分发。重构合回 `main` 后，官网把两个平台的下载链接合成一个 Releases 入口。发布说明里按系统、架构和包型列出下载表，这张表也放进了后续的发布流程。 [GitHub Releases](https://github.com/MIKU552/LumaRecode/releases) · [构建调整](https://github.com/MIKU552/LumaRecode/commit/5876aa2)

## 上架 Microsoft Store 以后

第一次上架在 Partner Center 逐页填，提交带 x64 和 ARM64 的安装包，以及四种语言的商店资料。通过认证后，GitHub Actions 接管了后续送审。正式 GitHub Release 发布成功，工作流才提交对应的商店包，商店仍会正常认证。附加许可条款也改为指向通用 Releases 页，日后每个版本的分发说明都能从同一处找到。 [Microsoft Store 商店页](https://apps.microsoft.com/detail/9N71VF8GJT6F) · [项目分发说明](https://github.com/MIKU552/LumaRecode/blob/main/docs/dependencies.md)

实际装上商店版，才发现任务栏图标带着一块底，开始菜单里的图标也很模糊。5.0.1 补了透明和高分辨率资源，安装后问题仍在。接着在 5.0.2 修正了应用清单引用的图标路径。5.0.3 又处理了启动时跳出的控制台和黑色首帧，让主题一致的启动图标过渡到主界面，同时加入亚克力材质选项，修掉了鼠标悬停时误弹出的 Esc 提示。 [5.0.3 发布说明](https://github.com/MIKU552/LumaRecode/releases/tag/v5.0.3)

## 官网、主页和博客

项目官网换上了新截图。点外观图标可以选跟随系统、浅色或深色，默认跟随系统，页面和应用截图会一起切换。个人主页用 Material 3 Expressive 重做了布局，补上多语言和外观选项。窄屏下项目卡片上下排列，页面内容较少时，页脚也会贴在浏览器视口底部。主站迁到 Cloudflare Pages，`miku552.top` 自动跳转到 `www.miku552.top`，站点地图统一交给同一个 Google Search Console 网域资源管理。 [映码官网](https://lumarecode.miku552.top/zh/) · [个人主页](https://www.miku552.top/)

Hexo 博客同步更新了导航和主题配置，也整理了旧内容和仓库历史。现在推送 Hexo 源码后，由 GitHub Actions 构建并部署到 GitHub Pages，原来的访问地址继续使用。 [Hexo 博客](https://hexo.miku552.top/)

## Codex 用量

按 Codex 的本地记录，主对话的任务回合累计运行约 **74 小时 23 分钟**，包含工具执行和等待。下面是主对话和子任务的 token 用量。

| 范围 | 输入 token | 输出 token | 合计 |
| --- | ---: | ---: | ---: |
| 主对话 | 1,912,698,001 | 5,599,132 | 1,918,297,133 |
| 7 个子任务 | 12,596,690 | 43,053 | 12,639,743 |
| 合计 | 1,925,294,691 | 5,642,185 | **1,930,936,876** |

缓存输入已计入输入列，约占总用量的 **98.5%**。输出包含模型推理。
