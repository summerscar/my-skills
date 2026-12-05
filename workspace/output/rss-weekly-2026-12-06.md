---
layout: default
title: 前端技术周报 (2026-12-06)
date: 2026-12-06
category: RSS 周报
---

## 📰 前端技术周报 (2026-12-06)

### 📝 本周要点
- **RSC 无认证 RCE 漏洞 CVE-2026-126187（CVSS 9.5）** - React 团队 10 月 14 日披露：响应中同时含多个 typed array 且攻击者可控制值时，可触发远程代码执行；`react-server-dom-webpack/parcel/turbopack` 已在 19.0.9 / 19.1.10 / 19.2.9 / 19.3.1 修复，Next.js 的 16.4.1、15.5.28（后续 16.4.5、15.5.29）覆盖，RSC 服务应立即升级。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Vite 开发服务器 RCE（GHSA-p4f5-76q4-ffq7，Critical）** - 对暴露到网络（`--host` / `server.host`）的 dev server 发 HTTP 请求即可执行任意代码，已在 6.4.6 / 7.3.8 / 8.1.7 / 8.2.6 / 8.3.7 修复；4/5 版本无补丁，需升到 6.4.6+。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Node.js Brotli 漏洞 CVE-2026-111497 已被 CISA 列入 KEV** - 10 月 21 日安全版（v26.12.1 / v24.22.1 / v22.23.4）修复范围外写；内置 `fetch` 自动解 brotli、Express 5 / body-parser 2 都会踩到，建议升到 11 月 11 日版（v26.13.1 / v24.22.3 / v22.23.5）并重建容器。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Discord 桌面端去 Electron，改 Rust + GPUI** - CTO 宣布弃 Electron 与 React Native：移动端原生 UI + Rust 共享代码，Web 版逻辑改 WebAssembly；Windows 版截图内存占用 290MB（多账号场景，对比基准未公布），桌面 UI 采用 Zed 团队的 GPU 加速框架 GPUI。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **HTML 标准新增流式插入方法（10 年 Issue 关闭）** - 2026-11-05 合入标准：`streamHTML()` 等 12 个方法（6 个默认 + 6 个 Unsafe），可把网络流式 HTML 逐片解析进 DOM；默认版本接 HTML Sanitizer API，Chrome 已在 Canary 实现，Firefox 尚未。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Chrome 158 发布（11 月 17 日 Stable）** - 14 个功能默认开启；内置 XSLT 开始默认关闭；`<install>` 等值得关注。Safari 27.3 beta 跟进 Temporal、`using`、`popover="hint"`、CSS `@function` / `if()` / `corner-shape`，JS 新增迭代器方法 `Iterator.prototype.includes/chunks/zip` 与 `import defer`。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Chrome 157：HTML-in-Canvas 转正** - `<canvas content="drawable">` 内嵌的 HTML 可同时是 2D/WebGL/WebGPU 内容并保留 DOM（可选中、可被读屏器朗读、可站内搜索）；Three.js / PlayCanvas / Babylon.js / PixiJS 已支持。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Cross-Origin Storage API（WICG 提案）** - 按内容哈希（非 URL）跨站共享大文件缓存（AI 模型文件场景），Chrome/Firefox/Safari 已有扩展可试，Transformers.js 与 WebLLM 实验性支持。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Next.js 16.5：构建提速 + 缓存跨部署** - Turbopack 冷编译最快快 4 倍、内存更省；`use cache: remote` 条目可跨部署保留；新增 DevTools 时间线（可选手动开）与实验性 Go Route Handler（16.5.0-canary.40，需 Turbopack + Go 1.24+）；12 月 15 日还有 8 个高危补丁跟进。
  来源: React Status / FE News | [链接](https://react.statuscode.com/issues/500)
- **Storybook 11：官方 Coding Agent Skills** - 让 agent 查组件、写/测 story、并展示 UI 改动供审阅；Type-safe stories 成推荐方式，10.x 迁移指南已备好。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **NitroUI：是 React on Native，但不是 React Native** - Margelo（VisionCamera / Nitro Modules）新框架：React 跑在移动端 UI 线程，同步更新 iOS/Android 视图，自带 renderer/runtime/native 层。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Zalando 逆势加码 React Native** - 在 Shopify、Discord 等弃 RN 转向多原生路线的背景下，Zalando 说明为何继续双下注 RN。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Ricky Hanlon 离开 Meta（但不离开 React）** - 上一期要点，本周 React Status #499 仍为热门条目（React 核心团队人才外流系列）。
  来源: React Status | [链接](https://react.statuscode.com/issues/499)
- **「JavaScript 默认关一个月」体验（JS Weekly #813）** - 作者把 JS 关掉一个月后的观察；同刊：AG Grid vs TanStack Table 等 9 种表格方案对比（500K 行实测）、Hammerspoon 2 脚本后端从 Lua 换 JS。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **npm 支持一次 2FA 批量审批多个 staged 包** - 多包维护者福音；AST Explorer 新增 TS 7 解析器（WASM）；AWS Lambda 新增 Node.js 26 运行时。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **Vite 8.4** - 新增 dev server 可服务文件的可选 allow-list（下一 major 拟设为默认）；Rslib 1.1 可自动生成 package.json exports 并用 TS 7.1 输出类型声明。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **前端「卡窃取」新形态** - 5 家零售商结账页发现 skimmer，通过 WebRTC data channel 外传卡号。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **阮一峰周刊 #422：Anthropic 员工如何看待 AI** - Tao Lin 专访要点（超级智能 2027 年底、AI 安全成头号政治议题等 15 条）；Let's Encrypt 开始执行美国制裁；「AI 马尔萨斯主义」；工具推荐 11 个（Entropy、一点守护、ew-color-picker、AppScreenMark、蒙太奇字幕翻译器、101Movies、CablePeek、Argus、会译 HuiYi、裘钟 Rime Desktop、RustNet）。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)

### ⚛️ React/前端框架
- **Next.js 16.5（canary）** - Turbopack 冷编译最高提速 4 倍、内存占用下降；`'use cache: remote'` 条目可跨部署保留（缓存「活下来」）；新增 DevTools 慢请求时间线；实验性 Go Route Handler（`route.go`，与 TS 版并存，16.5.0-canary.40 起）。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Storybook 11** - 官方 agent skills：查组件、写/测 story、展示 UI diff 供人工审阅；Type-safe stories 成推荐；附 10.x 迁移指南。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **NitroUI（Margelo / Callstack）** - React 直跑移动端 UI 线程、同步驱动原生视图；「不是 React Native，是带自己 renderer/runtime/native 层的 React」。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Zalando：为什么继续加码 React Native** - 与 Shopify/Discord 路线相反的论证。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Dan Abramov 本周高频 PR** - 集中修复 Suspense 与 `<Activity>` 边界情况。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **shadcn/ui CLI 新增 UI SDK 底座** - 可基于 UI SDK（Vercel + shadcn 新出的 headless 行为库）、Base UI、Radix、React Aria 生成。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Ricky Hanlon 离开 Meta（#499，仍热）** - 「React 核心团队大多已离开 Meta」；2013 年首批公开代码推动者 Paul O'Shannessy 更早离开。
  来源: React Status | [链接](https://react.statuscode.com/issues/499)
- **Frontender Digest #494（11.23–29）** - Button Sounds（50+ 免费按钮音效）、Web is Losing Its Personality、Brice Deguigne '26 Three.js/WebGPU 3D 作品集、We... 等。
  来源: Frontender | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-494-23-29-november-2026-1aef15bf7134)
- **Frontender Digest #493（11.16–22）** - Remix v3：快页面薄生态、Solid 2.0「长持」、邮件集成（APIs/Webhooks/可投递性）、面向开发者的右键菜单、Cloudflare Browser Run 无头 Chrome。
  来源: Frontender | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-493-16-22-november-2026-0e7caff3f276)

### 📚 周刊摘要

#### 阮一峰科技爱好者周刊 #422
- **Anthropic 员工 Tao Lin 专访（15 条要点）** - 认为 2027 年底前后诞生全面超越人类智能的 AI；「未来更多由 AI 而非人类决定」；最可能结果是全民短暂转行后永久失业、依赖国家福利；建议 AI 研究降到当前速度 1/4；对齐仓促、超级智能是真实威胁。[链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **Let's Encrypt 执行美国制裁** - 使用条款新增：拒绝向受美制裁实体（俄、伊等）签发免费证书；提示使用风险，替代方案缺乏。
- **AI 马尔萨斯主义** - 智能过剩论：智能增长将超过人类消费速度，两种结局（智能无用 / 新消费方式）。
- **文章** - Passkey 的缺点（无法备份、恢复难）；Vibe Coding 安全设置（远程 VM + 凭证代理）；Qwen 模型选择指南。
- **工具推荐** - Entropy（命令行扫代码库找高熵行，识别写死的密码）；一点守护（Openwrt 儿童上网管理插件，微信小程序控制）；ew-color-picker（Web 应用插件式取色器）；AppScreenMark（免费 App 商店截图生成器，多模板）；蒙太奇字幕翻译器（开源 NMT 字幕翻译，前端 GH Pages + 后端 CF Workers）；101Movies（开源免费无广告影视站与 Web 播放器）；CablePeek（Mac 上 USB-C 端口旁显示设备速度/充电功率）；Argus（Rust 写 Windows 任务管理器，轻量单窗口）；会译 HuiYi（Win/Android 本地 AI 会议助手，语音识别+声纹分人+实时翻译）；裘钟 Rime Desktop（跨平台 Rime 输入法可视化配置）；RustNet（跨平台终端实时网络监控，看哪些进程在联网）。

#### FE News 2026-12 月刊
- **critical-script：배민（Baedal Minjik）Webview LCP 提速 30%** - 在 HTML 内联脚本里先于 bundle 发 API 请求，响应 Promise 存 window 全局缓存，axios 拦截器命中缓存免重复请求；Vite 插件 `*.critical.ts?as-critical-script` 自动内联，压缩超 8KB 即构建失败防 HTML 膨胀；两页 LCP 降 25.2~36.0%，已推广至约 80 页；MIT 开源。
- **Chrome 158 发布说明** - 14 项默认开启；内置 XSLT 开始默认关闭；`<install>` 等值得关注。
- **RSC RCE（CVE-2026-126187）** - 修复版本见「本周要点」；Next.js Cache Components 的 `use cache` 多 typed array 场景 16.4.1/15.5.28 起修复。
- **Vite dev server RCE（GHSA-p4f5-76q4-ffq7）** - 见「本周要点」。
- **Next.js 内存 5GB→1GB：react-query 计时器** - SSR 下 Query 的 5min cacheTime setTimeout 不取消（useEffect 不在服务器跑），AsyncLocalStorage 把已完成的请求钉住；修法：ServerQueryCache 里 `cacheTime: Infinity`；v4 cacheTime / v5 gcTime 在服务器默认 Infinity，但钩子里显式设有限值会复现；相关上游修复（TanStack/query#11320）截至 2026-11 未合。
- **Safari 27.3 beta** - 五大已获三浏览器支持的功能：Temporal、`using`、`popover="hint"`、`<dialog closedby>`、非 content 属性的 `attr()`；JS 新增迭代器方法与 `import defer`；CSS `@function`/`if()`/`corner-shape`（Firefox 正式版尚不支持）；自适应暗色模式（`color-scheme: only light` 可屏蔽）。
- **Node.js 10 月安全版** - Brotli OOB write（CVE-2026-111497，CISA KEV），建议 11 月版 + 重建镜像。
- **Chrome 团队：AI 写 Web 代码最常错的 10 件事** - 无障碍（焦点管理、reduced-motion）、UX（能 HTML/CSS 解决却用 JS，如 pointermove 模拟 scroll snap）、性能（INP 该用 scheduler.postTask 却手搓 setTimeout 队列）、安全（不主动加 CSP/cross-origin isolation）；无技能时检查项通过率 52%，带 Modern Web Guidance 技能 91%。
- **Cross-Origin Storage API** - 内容寻址跨站共享文件缓存，AI 模型文件 1GB~几十 GB 场景；Chrome/Firefox/Safari 扩展可试。
- **HTML-in-Canvas（Chrome 157 转正）** - canvas 内 HTML 保留 DOM 能力；2D `drawElementImage()` 自动更新几何，WebGL/WebGPU 需 `updateElementGeometry()`；三大游戏引擎已支持。
- **Framework Performance（e18e）** - 统一基准 9 个元框架（Next.js、TanStack Start、React Router、Nuxt、SolidStart、Solid 2.0、Astro、SvelteKit、Preact）；React RSC 逆序列化改普通解析+遍历，解析快 75%；Nuxt 内部链接 SSR 时间降 58%。
- **流式 HTML 插入方法** - 见「本周要点」。
- **Discord 去 Electron** - 见「本周要点」。
- **Next.js 16.5 Go Route Handler 教程** - 同功能 TS/Go 双实现对比：`route.go` + `http.HandlerFunc` 签名，动态段用 `r.PathValue`，需 `experimental.goRoutes` + Turbopack + Go 1.24+。

#### JavaScript Weekly #813
- **JS 默认关一个月** - 作者实验：站点关掉 JS 后的观察与体验。[链接](https://javascriptweekly.com/issues/813)
- **表格库九方对比** - 原生 `<table>` + 8 库（AG Grid、TanStack Table 等），500K 行实测性能与代码。
- **Hammerspoon 2** - macOS 自动化工具脚本后端 Lua→JavaScript。
- **IN BRIEF** - npm 批量 2FA 审批；AST Explorer 加 TS 7 WASM 解析器；WebRTC 卡窃取；Lambda Node.js 26 运行时。
- **RELEASES** - Vite 8.4（dev server allow-list）；Rslib 1.1（自动 exports + TS 7.1 类型输出）。

#### React Status #500
- 主打：Next.js 16.5 构建提速 + 缓存跨部署 + Go route（12 月 15 日 8 个高危补丁）。[链接](https://react.statuscode.com/issues/500)
- NitroUI（React on Native 非 RN）；Storybook 11 agent skills；Zalando 加码 RN；Dan Abramov 高频 PR；shadcn CLI 新 UI SDK 底座；React Miami CFP 至 12 月 22 日。

#### Frontend Focus #769
- **网站为何越长越像？AI 是否雪上加霜** - Ahmad Shadeed 回顾站点趋同史与 AI 强化千篇一律的机制，以及找回个性的方法。[链接](https://frontendfoc.us/issues/769)
- **corner-shape 斜面角详解** - Josh W. Comeau；Chromium 已支持（Firefox 162 Nightly / Safari 27.3 beta 跟进）。
- **CSS Mixins（`@mixin`/`@apply`）** - Microsoft 团队正在 Chromium 实现，实验 flag 可试。
- **IN BRIEF** - HTMHell  advent 日历回归；`<persistentwidget>` 提案（同站导航间存活）；`<body>` 内 `<style>` 在首子+`@scope` 下「技术上合法」；CSS `timeline-scope` 一文（共享一条滚动时间线驱动多个轮播）。

### 📖 JavaScript/TypeScript
- **「JavaScript 默认关一个月」** - JS Weekly #813 主打；关掉站点 JS 后的观察。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **Hammerspoon 2：macOS 27+ 用 JS 写自动化** - 脚本后端由 Lua 换 JS；通知、自动化脚本等。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **npm 一次 2FA 批量审批 staged 包** - 多包维护者便利；同刊提及 Lambda 新增 Node.js 26 运行时（Temporal API 上 serverless）。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **TS 7.1 解析器进 AST Explorer（WASM）** - 可在线查看 TS 7 如何读代码。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **Safari 27.3 新 JS 能力** - `Iterator.prototype.includes()/chunks()/zip()`；`import defer`（用到才评估模块）；`fetch()` 请求体可流式。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **JSer.info #783（Solid 2.0 长文）** - `createResource`/`batch`/`startTransition` 移除等破坏性变更解读（11-28 刊，仍在热榜）。
  来源: JSer.info | [链接](https://jser.info/2026-11-28/solid-2.0-modern-web-guidance-ladybird/)

### 🎨 CSS/样式
- **`corner-shape` 斜面角** - Chromium 支持、Firefox 162 Nightly 与 Safari 27.3 beta 跟进；解锁新 UI 边角处理（含 demo 与片段）。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/769)
- **CSS Mixins（`@mixin` / `@apply`）** - Microsoft 在 Chromium 实现中，实验 flag 可试；可复用声明块+嵌套规则、可选类型参数。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/769)
- **`timeline-scope`：一条滚动驱动多个轮播** - 一个滚动时间线共享给多个轮播动画。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/769)
- **Safari 27.3 CSS 新增** - `@function` 自定义函数、`if()` 条件取值、`corner-shape`；三者 Firefox 正式版未支持，需回退。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **`<body>` 内 `<style>` 合法化条件** - 首子元素 + 规则包在 `@scope` 内即「技术上有效」。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/769)

### 🛠️ 工具/构建
- **Vite 8.4** - dev server 可服务文件 allow-list（可选，下一 major 拟默认）。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **Rslib 1.1** - Rspack 系库构建工具：自动生成 package.json exports；TS 7.1 出类型声明。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **critical-script（MIT）** - Vite 插件：`*.critical.ts?as-critical-script` 内联关键脚本、8KB 上限防 HTML 膨胀，已用于约 80 个页面。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Storybook 11 agent skills** - 组件查询、story 编写测试、UI diff 审阅工作流。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **GitHub Trending 本周** - plannotator（agent 任务规划/标注工作区）；google-labs-code/stitch-skills（Stitch MCP 的 Agent Skills 库）；GoogleChrome/modern-web-guidance-src（给编码 agent 喂 Web 最佳实践）；n8n-io/nod（开源个人 agent，自带计算机）；alibaba/open-code-review（确定性管线+LLM agent 混合代码审查）；mvanhorn/last30days-skill（多源社交搜索 agent 技能）；ChromeDevTools/chrome-devtools-mcp（给 agent 的 Chrome DevTools）；tradermonty/claude-trading-skills（Claude Code 交易分析技能）。
  来源: GitHub Trending | [链接](https://mshibanami.github.io/GitHubTrendingRSS/weekly/all.xml)

### ⚡ 性能优化
- **Next.js 内存 5GB→1GB** - react-query v3 SSR 计时器钉住已完成请求（AsyncLocalStorage），`ServerQueryCache` 设 `cacheTime: Infinity` 即解；v4/v5 钩子里显式有限值会复现；修后 pod 从 4.8GiB 降到 1.2GiB。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **배민 critical-script 方案** - 内联脚本提前发 API + Promise 缓存，LCP 降 25.2~36.0%。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Framework Performance（e18e）基准** - 9 框架统一 Dev Time/Run Time 口径；React RSC 解析提速 75%、Nuxt 内部链接 SSR -58%。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **AI 最常错的性能项：INP** - 主线程响应性弱于 `scheduler.postTask()/yield()`，常手搓 setTimeout 队列。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)

### 🧪 测试/质量
- **Storybook 11 把 agent 写 story + 人工审 UI diff 纳入工作流** - type-safe stories 成推荐。
  来源: React Status | [链接](https://react.statuscode.com/issues/500)
- **Modern Web Guidance 技能评估** - 编码 agent 检查项通过率：无技能 52% → 带技能 91%（Chrome 团队 11 月 9 日口径）。
  来源: FE News / JSer.info | [链接](https://jser.info/2026-11-28/solid-2.0-modern-web-guidance-ladybird/)
- **Frontender Digest #491：Palantir 百万行 TS 的前端测试经验**。
  来源: Frontender | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-491-2-8-november-2026-e6e714568127)

### 🤖 AI/机器学习
- **Anthropic Tao Lin 专访要点** - 15 条激进观点（见周刊摘要）；AI 安全成「政治头号考量」。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **AI 马尔萨斯主义** - 智能过剩：增速超过消费速度；两种结局。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **AI 写 Web 代码最常错 10 件事** - 见性能/测试章节。
  来源: FE News / JSer.info | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Modern Web Guidance（Chrome）** - 给编码 agent 注入 Web 平台与浏览器兼容数据；GitHub Trending 榜首之一。
  来源: GitHub Trending | [链接](https://github.com/GoogleChrome/modern-web-guidance-src)
- **Qwen 模型选择指南** - 普通用户版：各模型定位与选择。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **会译 HuiYi** - Win/Android 本地 AI 会议助手：语音识别+声纹分人+实时翻译。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **Cross-Origin Storage API 的 AI 模型文件场景** - 1GB~几十 GB 模型文件跨站只下载一次。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)

### 🔒 安全
- **RSC RCE（CVE-2026-126187，CVSS 9.5）** - 修复版本清单见「本周要点」。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Vite dev server RCE（GHSA-p4f5-76q4-ffq7，Critical）** - 修复版本清单见「本周要点」。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **Node.js Brotli OOB write（CVE-2026-111497，CISA KEV）** - 不直接调 zlib 也不安全（内置 fetch / Express 5 / body-parser 2 都会解 brotli）；升 11 月版 + 重启 + 重建镜像。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-12)
- **WebRTC 卡窃取** - 5 家零售商结账页 skimmer，卡号走 WebRTC data channel 外传。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/813)
- **Let's Encrypt 执行美国制裁** - 拒签被制裁实体证书；国内替代缺乏，需评估风险。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **Vibe Coding 安全设置** - 远端 VM 跑 agent + 凭证代理管密钥。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)
- **Entropy（工具）** - 命令行扫代码库高熵行，找写死的密码/密钥。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html)

### 🐙 GitHub/开源
- **本周 Trending（8 项，多为 agent 技能/MCP 生态）** - 见「工具/构建」章节列表；plannotator、stitch-skills、modern-web-guidance-src、n8n nod、alibaba open-code-review、last30days-skill、chrome-devtools-mcp、claude-trading-skills。
  来源: GitHub Trending | [链接](https://mshibanami.github.io/GitHubTrendingRSS/weekly/all.xml)
- **alibaba/open-code-review** - 混合架构（确定性管线 + LLM agent）行级评论，内置多语言规则集（NPE、线程安全、XSS、SQL 注入），OpenAI/Anthropic 兼容。
  来源: GitHub Trending | [链接](https://github.com/alibaba/open-code-review)
- **n8n nod** - 开源个人 agent：自带计算机，追账单、备会前、退试用，行动前先问；本地运行自选模型。
  来源: GitHub Trending | [链接](https://github.com/n8n-io/nod)

### 💬 Hacker News 热门（Show HN）
- **guitarist.tools** - 186 分 / 59 评论。[链接](https://guitarist.tools)
- **misa77（welcome-to-the-sunny-side）** - 284 分 / 92 评论。[链接](https://github.com/welcome-to-the-sunny-side/misa77/tree/main)
- **nixorium** - 149 分 / 52 评论。[链接](https://github.com/giovantenne/nixorium)
- **HyScribe** - 94 分 / 80 评论。[链接](https://github.com/hyscaler/HyScribe)
- **microtun-boot** - 76 分 / 25 评论。[链接](https://github.com/microtun/microtun-boot)
- **weavon** - Rust 写的 Pandoc 3.13 替代：9.3MB 单二进制（vs Pandoc 195MB + 数 GB TeX Live），无运行时依赖。[链接](https://github.com/weavon/weavon)
- **bolotossource** - x64 hobby OS（BoltOS），约 17 万行，AI 辅助占比约 10%。[链接](https://github.com/adriantips/boltossource)
- **registreasy** - 极简自建 Docker 镜像仓库：两密码即开，介于裸 CLI 与复杂权限系统之间。[链接](https://github.com/dellarb/registreasy)

### 🔗 其他
- **MDN Blog 近期** - 最新一篇为 2026-06-15「Introducing the MDN MCP server」（MDN 官方 MCP server，给编码 agent 提供 Web 平台文档），其后 4 月「MDN 新前端内部揭秘」；本周无新 MDN 博文。
  来源: MDN Blog | [链接](https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/)
- **HTMHell 2026 advent 日历** - 每天一篇 Web 开发文章。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/769)
- **Blue Beanie Day 20 周年** - Web 标准与无障碍支持日。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/769)

### ⚠️ 抓取失败源
- **FE News (Substack)** - 批量抓取 `arr.slice` 解析失败且 tavily 兜底工具名变更（`tavily_tavily_extract` 未知）；已用 `fetch_url.js` 兜底抓 archive 页与 2026-12 月刊正文，内容已收录，**不影响本期完整性**。

---
📅 抓取时间: 2026-12-06 06:35
📡 数据源: 9/10 成功（FE News 批量失败、经 fetch_url.js 兜底补齐，实际 10/10 覆盖）
