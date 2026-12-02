---
title: 三个网站的访问统计与 Google 收录
date: 2026-12-02
tags:
    - 网站维护
    - Google Analytics
    - Search Console
categories:
    - 项目记录
---

映码官网、个人主页和 Hexo 博客都整理好后，我想知道访客从哪里来，会看哪些页面，又会点哪个下载入口。之前也发现 Google 搜索里不太容易找到这几个站，于是把访问统计和收录一起检查了一遍。 [映码 5.0 与网站更新的前篇](/2026/11/27/lumarecode-5-and-site-update/)

## 访问统计怎么分

三个网站先接上了 Cloudflare Web Analytics，用来看浏览量和网页性能。主站托管在 Cloudflare Pages，映码官网和博客托管在 GitHub Pages，我给三个正式域名分别配置了统计站点，各自用脚本接入。 [Cloudflare Web Analytics 文档](https://developers.cloudflare.com/web-analytics/about/)

GA4 用来进一步看流量来源和访客的操作。三个站共用一个网站数据流，报表按主机名分开看。我还保存了三个比较对象，想看某一个站时可以直接选，也可以把它们放在同一份报表里对照。

每个网站单独保存访客对 GA4 统计的选择，访客同意后才加载 Google 代码。之后可以从页脚的「Cookie 设置」改选。界面也顺手调了几次，既要让选项看得清楚，也要给博客右下角的看板娘留出位置。

## 官网的两个下载入口

映码官网有两个主要的下载入口。一个是 Microsoft Store 徽章，另一个是「查看所有下载」，会带访客前往 GitHub 的最新发布页。起初 GA4 只记录了 GitHub 入口，后来把商店徽章和它的备用链接也接到了同一个 `download_click` 事件。

我在 GA4 里注册了「下载渠道」维度，用 `microsoft_store` 和 `github` 区分两个入口。总数可以看官网送出了多少次下载入口点击，拆开可以看访客更常往哪边走。实际安装量需要看发布平台的数据。 [映码官网下载区](https://lumarecode.miku552.top/zh/#downloads) · [GA4 事件级自定义维度](https://support.google.com/analytics/answer/14239696?hl=zh-Hans)

## Google 有没有收录

Search Console 里用 `miku552.top` 这一个网域资源覆盖三个正式站点，各站仍有自己的 sitemap。站点地图报告显示 Google 已成功读取三份 sitemap。接着我逐一用「网址检查」核对首页的收录状态。 [Search Console 网址检查说明](https://support.google.com/webmasters/answer/9012289?hl=zh-Hans)

检查时，主站和博客首页已经收录，映码中文首页显示「已发现，尚未编入索引」。实时测试确认页面可以编入索引后，我提交了索引请求。Google 把它加入优先抓取队列，后续是否收录还要等 Google 处理。

最后把这个网域资源与 GA4 关联，在 GA4 的 Search Console 报表里就能看到 Google 搜索词带来的曝光和点击，也可以按着陆页查看搜索流量和访问后的互动。 [Search Console 与 GA4 关联说明](https://support.google.com/analytics/answer/10737381?hl=zh-Hans)

## Codex 用量

这条 Codex 对话的用量也一起记在这里，涵盖映码开发、发布和网站维护。按本地记录，主对话的任务回合累计运行约 **74 小时 23 分钟**，包含工具执行和等待。

| 范围 | 输入 token | 输出 token | 合计 |
| --- | ---: | ---: | ---: |
| 主对话 | 1,912,698,001 | 5,599,132 | 1,918,297,133 |
| 7 个子任务 | 12,596,690 | 43,053 | 12,639,743 |
| 合计 | 1,925,294,691 | 5,642,185 | **1,930,936,876** |

缓存输入已计入输入列，约占总用量的 **98.5%**。输出包含模型推理。
