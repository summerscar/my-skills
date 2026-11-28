---
layout: default
title: 前端技术周报 (2026-11-29)
date: 2026-11-29
category: RSS 周报
---

## 📰 前端技术周报 (2026-11-29)

### 📝 本周要点
- **Ricky Hanlon 离开 Meta（但不离开 React）** - 把 React「从每周 400 万下载到 2.5 亿下载」推上去的 Ricky 已离开 React 的诞生地，他指出「React Core 团队的大部分人都离开了 Meta」；更早些时候，2013 年推动 React 首批公开代码的 Paul O'Shannessy 也离开了 Meta。React 今年成立自己的基金会，方向已经明了。
  来源: React Status | [链接](https://react.statuscode.com/issues/499)
- **Deno 团队加入 Cloudflare** - Ryan Dahl 宣布 Deno 团队全员并入 Cloudflare：不再单独开发运行时与托管服务，而是与 Cloudflare Workers、Durable Objects 团队合力做一个平台；Deno 运行时将在 1 年维护期后停止开发，Deno Deploy 约 6 个月后结束，JSR 迁移至 Cloudflare。
  来源: FE News / JSer.info | [链接](https://jser.info/2026-10-16/cloudflaredeno-tanstack-start-1.0-bun-1.4.3-panda-css-2.0/)
- **Tailwind Labs 加入 Shopify** - Adam Wathan 宣布 Tailwind Labs 并入 Shopify；Tailwind CSS 每周安装量超 1.1 亿次，ChatGPT、X、Cloudflare、Reddit 都在用。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **Next.js 16.4 全面转向 Cache Components** - 新应用默认开启 `'use cache'` 的 Cache Components 模型（Next.js 17 将成默认），并推出 next-bundle-optimizer 智能体技能：v0 与 vercel.com 借此砍掉近 2MB 无用 JS。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **Solid 2.0 正式版发布** - 破坏性变更：移除 `createResource` / `batch` / `startTransition`，SolidStart 废弃；`createMemo` 可处理 Promise/异步迭代器并带 `Loading`/`isPending`，服务端函数并入核心，`live` 支持 SSE 持续数据，实验性支持 ReactiveScript/TSRX。
  来源: JavaScript Weekly / JSer.info | [链接](https://jser.info/2026-11-28/solid-2.0-modern-web-guidance-ladybird/)
- **Ladybird 浏览器 alpha 版** - 从零写引擎（非任何现有引擎的 fork）的独立浏览器首个可用版本，支持 macOS/Linux、自动更新、WebDriver 自动化与 Firefox DevTools 协议；Simon Willison 评价「惊人地有野心」。
  来源: Frontend Focus / JSer.info | [链接](https://frontendfoc.us/issues/768)
- **React 19.3 发布** - 实验性的 `<ViewTransition>` 与 Fragment Refs 转正，新增 `browser()` API（组件仅在浏览器渲染、跳过服务器渲染），并适配 Trusted Types；随 Next.js 16.4 搭载。
  来源: FE News / JSer.info | [链接](https://jser.info/2026-09-29/react-19.3-pnpmpythoncargo-vite-1.0/)
- **Chrome 154：iframe 自动随内容缩放** - 注释挂件、社媒嵌入等未知内容高度的场景可直接受益。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **Firefox 159：滚动驱动动画默认开启** - 继 Chrome、Safari 后，主流浏览器全部支持 scroll-driven animations。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **TypeScript 7 的 Rust 移植 tsrs** - Cloudflare 与 VoidZero 推出 Rust 版 TypeScript（Oxc 工具链内孵化，非 fork，语言设计仍由 TS 团队负责），此前 Go 版 typescript-go（TS 7.0）已成 npm 官方包。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **Vite 开发服务器 RCE 漏洞，请升级** - 暴露到网络（`--host` / `server.host`）的 dev server 存在远程代码执行缺陷，请升级到 8.3.7 / 8.2.5 / 8.1.7 / 7.3.8 / 6.4.6。
  来源: React Status | [链接](https://react.statuscode.com/issues/497)
- **阮一峰周刊 #421：AI 的疯狂造富** - Anthropic 上市造就 600 个亿万富翁；维基百科真人流量创新低；Ladybird、ScreenPlay、Locus 等 11 个工具推荐。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html)

### ⚛️ React/前端框架
- **React 19.3** - `<ViewTransition>` 与 Fragment Refs 稳定化；`react-dom` 新增 `browser()` 把组件排除在服务端渲染之外；Context 在 Server Components 中可直接渲染。
  来源: FE News / JSer.info | [链接](https://jser.info/2026-09-29/react-19.3-pnpmpythoncargo-vite-1.0/)
- **Next.js 16.4 与 Cache Components** - 新 `create-next-app` 应用默认开启 Cache Components（`'use cache'` 标记组件子树可缓存），替代 App Router 的隐式缓存；Next.js 17 将设为默认。配套 next-bundle-optimizer 技能已为 v0/vercel.com 减少约 2MB JS。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **Remix 3 首个稳定版** - 在 Remix Jam 2026（10 月 2 日多伦多）随发布：单包 remix 含路由、数据库管理、schema 校验、不打包的 asset server 与新 UI 运行时（React Router 被视为「前代的 Remix v2」；UI 运行时基于自研 remix/component 而非 React）。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **TanStack Start 1.0 稳定** - 全栈框架 1.0 承诺不改核心应用模型：继承 TanStack Router 全链路类型安全，构建默认 Vite、支持 Rsbuild，部署走 Nitro 或托管方 Vite 插件。
  来源: FE News | [链接](https://nitro.build/)
- **htmx 4.0.0 发布** - 内部请求从 XMLHttpRequest 换成 `fetch()`；最大变化：属性默认不再向子元素继承，需 `:inherited` 后缀。
  来源: FE News | [链接](https://htmx.org/)
- **shadcn 的下一步：UI SDK** - shadcn 与 Vercel 的无头 UI 行为库（50+ 可访问行为：roving focus、typeahead、弹层、拖放等），支持 React/Vue/Svelte/Solid/Web Components——「我们需要相同的 interface behaviors」。
  来源: React Status / JavaScript Weekly | [链接](https://react.statuscode.com/issues/497)
- **Redux Toolkit 3.0 路线图** - ESM-only、以 React 19 为基线；先出 2.x 铺垫（本周 2.14），3.0 预计 6–8 个月后。
  来源: React Status | [链接](https://react.statuscode.com/issues/496)
- **Discord 弃用 Electron + React Native 改 Rust 重写** - CTO 展示基于 GPUI 的 Rust 桌面客户端（290MB 内存），移动端保留原生 UI、与桌面共享 Rust 代码。
  来源: React Status | [链接](https://react.statuscode.com/issues/496)
- **React Flow 13** - 节点编辑/工作流 UI 库两年来的首个大版本，`useNode` 等新 hook 减少大画布重渲染；Vue Flow 也归入 xyflow 家族。
  来源: React Status | [链接](https://react.statuscode.com/issues/498)
- **Making React Context Cheap with React Compiler** - 5000 个单选按钮示例：React Compiler 减少 Context 值变化引发的全量重渲染（React 尚无 `useContextSelector`）。
  来源: FE News | [链接](https://jjenzz.com/)
- **Understanding React Internals** - Alexandre Trotel 把 React 当作「决定何时渲染什么、什么延后的调度器」来讲解：SSR、hydration、render/commit 阶段、hooks 顺序。
  来源: FE News | [链接](https://www.alexandretrotel.org/)
- **How X (Twitter) 重构 Web 端** - 3 个服务合并为一个 React + Vite + Fastify 应用；Yagiz（Node 性能优化名人）讲解流式架构与数百个小 JS 文件拖慢启动的瓶颈。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/810)

### 📚 周刊摘要

#### 阮一峰科技爱好者周刊 #421（AI 的疯狂造富）
- **Anthropic 上市造富** - 上市造就 600 个亿万富翁（比洛杉矶全市现有数还多），大部分二三十岁；2024 年授予的期权每股 1.30 美元，上市后股价 80+ 美元。
- **维基百科真人流量创新低** - 2025 年起一路下行；「个人网站现在需要一点傻气，流量都来自 AI 机器人」。
- **17 项编码基准综合排名** - 前三 Fable 5.2、Astra 6.2、Neon 4；国产最高 Qwen 4 Max（第 10）。
- **AI 连发数学发现** - 数量之多已不发新闻稿直接上 GitHub，传说 RSA 被破；Scott Aaronson 连发四个「我的天啊」。
- **重力通信实验** - 昆士兰大学用电梯配重变化经重力仪传二进制，每分钟 1 bit，不可屏蔽。
- **Signal 防截图功能** - 微软/苹果将自动截图训练模型，Signal 默认开启窗口防截图。
- **本周工具推荐**：
  - **Ladybird** - 全新引擎浏览器 alpha，可能取代 Firefox 位置
  - **ScreenPlay** - Win/macOS 开源动态壁纸
  - **Plasmo** - Chrome 插件开发框架
  - **Trace** - macOS 菜单栏应用使用记录工具
  - **Uptime Polaris** - 可部署 Cloudflare Worker 的开源监控
  - **GuestPass** - 把 Claude Code/Codex/Gemini CLI 会话变成链接经 Cloudflare tunnel 分享
  - **vl** - 终端版 VS Code 体验
  - **Locus** - Rust+GPUI 的 Windows 单 exe 数据库客户端
  - **TabRetake** - 自动操作网页并录制演示视频
  - **AllInOneIME** - macOS 开源输入法，@ 开头调 AI
  - **deflate x-ray** - 用动画展示文件压缩过程
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html)
- 上期 #420（最分心的一年）：Hugging Face 布道师回顾 2026——同时带 4–10 个 Agent 做 3–4 个项目、日耗数百万 token，成果不少但都浅尝辄止，「AI 写码不代表打造可靠产品容易」。[链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html)

#### FE News 2026-11 月刊
- **行业大事件**：Tailwind Labs 并入 Shopify；Deno 团队加入 Cloudflare（Deno 1 年维护期后停开发、Deno Deploy 6 个月后结束、JSR 迁移）。
- **The AI cost of JavaScript frameworks** - Nolan Lawson 让 Claude 在 12 种 JS 栈各构建 5 次同一应用：成本差异大但区间多有重叠；更清晰的是发到浏览器的 JS 中位数：Astro 0KB、Hono+htmx 18K、SvelteKit 36K、React Router/TanStack Start/Next.js 115–142K。
- **Notion 用 CRDT 处理协同编辑** - 放弃 last-write-wins 块级记录，2025 年 7 月上线 CRDT 系统以应对离线模式风险。
- **JPEG XL vs AVIF** - Jake Archibald 实测编码工具（avifenc/cjxl/jixel）+ 感知质量指标，比较大小与解码时间。
- **Linear 从 styled-components 迁到 StyleX** - 解决渲染中注入 CSS 的性能成本与 React 18 后的退化；组件外覆盖样式难追踪回归、Agent 易写错。
- **tsrs：TypeScript 的 Rust 移植**（见本周要点）。
- **浏览器**：Chrome 154 iframe 自适应内容；Chrome 155 扩展 Tabs Split View API；Firefox 159 滚动驱动动画默认开启。
- **AI/模型**：Felix Rieseberg「如何更野心勃勃地用 AI」教程（500 万浏览）；Harvard CS2680 现代 AI 系统课程；Anthropic 相关 Claude Code Desktop。
- **代码与工具**：
  - **pgrun / PostgreSQL internals** - 把 PG 服务器内部画成等轴 3D 机械装置的交互可视化；pgrun 为 Agent/CI 生成一次性 PG 分支数据库
  - **AI JS Day 2026** - JetBrains 11 月 13 日面向前端的免费直播活动
  - **Dragology** - 声明式拖放实验库（React/SVG）
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)

#### React Status 近四周 headliner（#496–#499）
- #499：Ricky Hanlon 离开 Meta；TanStack Query v6 路线图（ESM-only、React 19 基线）；「你的工具在藏 npm audit：create-next-app 新应用显示 0 漏洞但 Next 打包了 100+ 包」——Prototype Pollution Report 对比各框架 vendored 依赖。
- #498：React Flow 13；Sentry 接 coding agent 自动修生产错误的配方；「Next.js 今年为何 51 条安全通告」（70% 漏洞藏在一岁以上的老代码里，AI 让老 bug 更易被找到）；⚠️ React2Shell 未打补丁服务器遭 React2STEAL 攻击，建议立即检查。
- #497：shadcn UI SDK；e18e 元框架持续基准（Next/Nuxt/Astro 安装、构建、SSR 吞吐 + CWV，已推动 Nuxt/React/Solid 修复）；⚠️ Vite dev server RCE 需升级；Storybook 11 beta 官方博文（12 月正式发布）。
- #496：Discord Rust 重写；本地跑 AI 编码模型教程；RTK 3.0 路线图；⚠️ 升级 Next.js 16.4.5 / 15.5.29（11 月安全发布修复 7 条通告，多为 Cache Components bug）；「AI slop PR 淹没了维护者」争论。
  来源: React Status | [#496](https://react.statuscode.com/issues/496) [#497](https://react.statuscode.com/issues/497) [#498](https://react.statuscode.com/issues/498) [#499](https://react.statuscode.com/issues/499)

#### JavaScript Weekly 近四期（#809–#812）
- #812：**Nudeps**（Lea Verou & Dmitry Sharabin）— `npx nudeps install` 生成 import map，浏览器里直接按名 import npm 包、无打包器，承接《Web Dependencies are Broken》；jQuery 4.1 / 3.8（3.x 末班车）修复 selector 卡死 bug；Chrome 157/158 DevTools 支持 scopes 提案的原始变量名调试；TC39 议程：text imports 升 stage 4、immutable ArrayBuffers stage 3、AbortController 取消 stage 2；webpack 5.113 内建 HTML/CSS 支持。
- #811：npkill 1.0（两年首更，清 node_modules 也清 .next/.turbo 等缓存，20 个生态 profile）；UI SDK 行为库；Chrome 团队提议 Cross-Origin Storage API（跨站共享 AI 模型/WASM 大资产，只下一次）；Val Town 关停（1/10 停服、2 月开源）；Bun AOT 编译器技术详解。
- #810：X 重构 Web 端（见上）；Standard Webhooks 月下载 1.18 亿（OpenAI/Anthropic/Gemini 都在用 Svix 开放规范的签名 webhook）；Parcel 3 alpha——Rust 重写、冷构建比 Parcel 2 快至 100 倍、独立二进制免 Node、原生插件支持 Rust/Go/Swift；State of JS 2026 调查开跑；ESLint 官方 shell 脚本 lint 插件（@eslint/shell）；Playwright 1.65 支持在 Bun 上跑 + 新 failures reporter。
- #809：AI 成本框架对比（同 FE News）；指纹脚本用「禁忌主题命名 + 隐形 Unicode 提示」骗 LLM 拒绝分析的抗分析手法（fingerprint.garden）；GitHub Octoverse 2026：TypeScript 按贡献者计成 GitHub 第一语言（JS 第三），约 44% 的 TS 合并 PR 有 AI 参与。
  来源: JavaScript Weekly | [#809](https://javascriptweekly.com/issues/809) [#810](https://javascriptweekly.com/issues/810) [#811](https://javascriptweekly.com/issues/811) [#812](https://javascriptweekly.com/issues/812)

#### Frontend Focus 近四期（#765–#768）
- #768：「2027 浏览器能直接做的事」（HTML-in-Canvas、`<model>` 元素、HDR、端侧 AI、硬件 API + 支持度表）；Nudeps；Firefox 161 支持 `css random()` + 压缩字典传输；Ladybird alpha；Mozilla：欧盟 DMA 三年了 iOS 仍无非 WebKit 浏览器。
- #767：**State of HTML 2026**：`<details>/<summary>` 72.5%、`<dialog>` 67.8%、Popover API 40%；`<select>`/日期输入最难美化；`<datalist>` 使用率 30%→44% 但好感 44%→34%；Kilian 总结「行业在动荡，但基础很好」；Chrome 团队测试前沿 coding agent：无引导仅 ~50% web 最佳实践检查通过，装了 Modern Web Guidance 后 ~90%（易错：可访问性/性能/安全）。
- #766：Site Seeing（Ahmad 的浏览器工具：模拟软键盘/分屏/Dock DevTools/异形内嵌浏览器下的响应式预览）；Modern Web Guidance 1.0 稳定（Lea Verou、Edge 的 Patrick Brosset、Firefox 的 Jake Archibald 共同 owner）；Firefox 160 桌面 Web Speech 端侧语音识别；GitHub 开始识别 ACCESSIBILITY.md。
- #765：Safari 27.3 自适应深色模式（~40% 页面在暗色下加载但仅 10% 直接支持）；CSSWG 决议 `appearance: base` 下 form 控件默认 `cursor: pointer`；Chrome 158 beta（`<install>` 元素、`:playing`/`:paused`、`::highlight`）；Google 支持 robots.txt 共享 AI 训练偏好控制（基于 IETF AIPREF）。
  来源: Frontend Focus | [#765](https://frontendfoc.us/issues/765) [#766](https://frontendfoc.us/issues/766) [#767](https://frontendfoc.us/issues/767) [#768](https://frontendfoc.us/issues/768)

#### JSer.info 近两期（#782–#783）
- #783：Solid 2.0 细节（见要点）；Modern Web Guidance CLI 可导入；Prettier 3.10（Yuku 官方插件 @prettier/plugin-yuku、Flow 模板字面量类型与 in/out variance、Structs 提案）；jQuery 4.1.0/3.8.0；fontkit v3.0（ESM-only，Node/浏览器构建分离，按需注册字体格式/整形器）；pnpm 12.23.0（`pnpm edit`、`catalog migrate`、`link --hard`、`update --tag`）。
- #782：TypeScript 7.1 Beta（Ambient Modules Import Attributes、`import source()`、`--target es2026`、Promise.allKeyed、Content Mappers）；Node.js 26.13.0 LTS（代号 Lithium，2029-04 支持；25+ Linux 二进制链接 libatomic）；Node.js 27 Alpha（发布节奏改为一年一个 major：6 月 Alpha + 6 月 Current + 30 月 LTS，2027-10 转 LTS；V8 15.6，堆上限默认值变化、v8.serialize 输出格式不兼容）；Node.js 22.23.4/24.22.1/26.12.1 安全发布（10 条含 High：NUL 切断 DNS 解析、TLS 证书主机名校验绕过、Brotli 解码器越界写）；Safari 27.1（iPhone Duo 的 Device Posture / Viewport Segments API）；Nuxt 4.6（`nuxt init` 移除、nuxt/server 公共 API、routeTypedFetch 刷新 $fetch 类型推断、实验性 @nuxt/vite-server）。
  来源: JSer.info | [#782](https://jser.info/2026-11-09/typescript-7.1-beta-node.js-26-lts27-alpha-safari-27.1/) [#783](https://jser.info/2026-11-28/solid-2.0-modern-web-guidance-ladybird/)

### ⚡ JavaScript/TypeScript
- **Nudeps：浏览器里无打包器 import npm 包** - `npx nudeps install` 自动维护 import map，直接 `import 'lodash'`。
  来源: JavaScript Weekly #812 | [链接](https://javascriptweekly.com/issues/812)
- **jQuery 4.1 / 3.8 发布** - 修复可卡死页面的 selector bug；3.8 是 3.x 最后一个功能版本，4.1 新增 `jqXHR.responseURL`、表单自定义元素 serialize 支持。
  来源: JSer.info / JavaScript Weekly | [链接](https://jser.info/2026-11-28/solid-2.0-modern-web-guidance-ladybird/)
- **TypeScript 7.1 Beta** - es2026 target/lib、`import source()`、Content Mappers；TS 7.0 的 Go 版 tsc 已上 npm，现又出 Rust 版 tsrs（实验性 WASM 构建已驱动 TypeScript Playground v2）。
  来源: JSer.info / FE News | [链接](https://jser.info/2026-11-09/typescript-7.1-beta-node.js-26-lts27-alpha-safari-27.1/)
- **Node.js 26 LTS（Lithium）+ 27 Alpha** - 26 支持至 2029-04；27 起一年一个 major（6 月 Alpha/6 月 Current/30 月 LTS）。
  来源: JSer.info #782 | [链接](https://jser.info/2026-11-09/typescript-7.1-beta-node.js-26-lts27-alpha-safari-27.1/)
- **Parcel 3 alpha（Rust 重写）** - 冷构建快至 100 倍，独立二进制免 Node，Rust/Go/Swift 原生插件，JS 插件跑在嵌入式 QuickJS。
  来源: JavaScript Weekly #810 | [链接](https://javascriptweekly.com/issues/810)
- **TC39 新议程** - text imports stage 4、immutable ArrayBuffers stage 3、AbortController 取消 stage 2。
  来源: JavaScript Weekly #812 | [链接](https://javascriptweekly.com/issues/812)
- **Bun AOT 编译器技术深潜** - Bun 团队公布其 ahead-of-time 编译器原理。
  来源: JavaScript Weekly #811 | [链接](https://javascriptweekly.com/issues/811)

### 🎨 CSS/样式
- **Modern CSS 可能让你的前端更复杂** - 用容器查询/:has() 替代 JS 能瘦身代码却引入别处 bug（如 container-type 把 flex 子项塌成 0 宽），四个实例。
  来源: Frontend Focus #765 | [链接](https://frontendfoc.us/issues/765)
- **CSSWG 决议** - `appearance: base` 下表单控件默认 `cursor: pointer`（Cory LaViska 详解数据与反对意见）。
  来源: Frontend Focus #765 | [链接](https://frontendfoc.us/issues/765)
- **CSS Mixin 之美** - CSS 引入可复用片段（Mixin），将改变编写方式（阮一峰推荐）。
  来源: 阮一峰 #421 | [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html)
- **检测元素重叠（纯 CSS）** - Ahmad Shadeed：装饰层与内容重叠时点无法用固定断点媒体查询，纯 CSS 方案。
  来源: FE News | [链接](https://ishadeed.com/)
- **CSS 新特性速览** - `caret-*` 与自定义光标可访问性、`scroll-state()`、5 个文本样式新值、GSAP 交错滚动驱动动画、PropFLIP（4 个 @property + 1 个 transition）；Firefox 161 `random()`；Chrome 158 `::highlight`。
  来源: Frontender Digest #493 | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-493-16-22-november-2026-0e7caff3f276)
- **State of HTML 2026 样式面** - `<select>` 与日期输入最难美化；customizable select 最受浏览器支持拖累（Firefox 未发）。
  来源: Frontend Focus #767 | [链接](https://frontendfoc.us/issues/767)

### 🛠 工具/构建
- **webpack 5.113** - 内建 HTML/CSS 支持基础上，`<style module>` 类名 scope 并同步更新 HTML 中引用名。
  来源: JavaScript Weekly #812 | [链接](https://javascriptweekly.com/issues/812)
- **Storybook 11 beta** - React 项目组件元数据更快更准、类型安全 stories、官方 Agent skills；12 月正式发布。
  来源: React Status #497 | [链接](https://react.statuscode.com/issues/497)
- **npkill 1.0** - 清 node_modules + .next/.turbo 等构建缓存，20 个生态 profile。
  来源: JavaScript Weekly #811 | [链接](https://javascriptweekly.com/issues/811)
- **e18e 元框架持续基准** - Next/Nuxt/Astro 的安装、构建、SSR 吞吐 + Core Web Vitals，逐版本跟踪，已推动 Nuxt/React/Solid 修复。
  来源: React Status #497 | [链接](https://react.statuscode.com/issues/497)
- **Remotion Studio 变成可回写代码的可视化编辑器** - 拖拽/裁剪/关键帧，编辑写回源码。
  来源: React Status #498 | [链接](https://react.statuscode.com/issues/498)
- **Galactica** - 追踪 JS/TS 导入、定位改动影响的测试、浏览依赖图（Frontender Digest #493）。
  来源: Frontender | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-493-16-22-november-2026-0e7caff3f276)

### 🚀 性能优化
- **Ship less JavaScript in Next.js（v0）** - 用 next-bundle-optimizer 技能，v0 中代码编辑器从「先给实验组外的用户也加载」修掉，多数页面减 150KB。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **设计系统默认就该快** - 基准 10 个流行设计系统的下拉/复选框列表，定位卡顿并给回归测试（Frontend Focus #765）。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)
- **JPEG XL vs AVIF 实测** - 按 SSIMULACRA2/ColorVideoVDP 匹配人眼画质后比大小与解码时间，覆盖照片/截图/插画/透明/HDR。
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **X 重构瓶颈：数百个小 JS 文件拖慢启动**（见「React/前端框架」X 条目）。

### 🧪 测试/质量
- **Playwright 1.65** - test runner 支持在 Bun 下运行，新增 failures reporter。
  来源: JavaScript Weekly #810 | [链接](https://javascriptweekly.com/issues/810)
- **ESLint 官方 shell lint** - @eslint/shell 插件：Bash/sh/mksh 的 ShellCheck 式规则。
  来源: JavaScript Weekly #810 | [链接](https://javascriptweekly.com/issues/810)
- **Prettier 3.10** - Yuku 官方插件；Flow 模板字面量类型/in out variance；Structs/Import Sync 提案支持；BOM 配置文件。
  来源: JSer.info #783 | [链接](https://jser.info/2026-11-28/solid-2.0-modern-web-guidance-ladybird/)
- **百万行 TS 的前端测试教训**（Palantir，Frontender Digest #491）。
  来源: Frontender | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-491-2-8-november-2026-e6e714568127)

### 🤖 AI/机器学习
- **The AI cost of JavaScript frameworks** - 12 栈 × 5 次构建的成本/质量对比（详见「周刊摘要」）。
  来源: JavaScript Weekly #809 | [链接](https://javascriptweekly.com/issues/809)
- **The top 10 things AI gets wrong in web development** - Chrome 团队：前沿 agent 无引导仅 ~50% 通过 web 最佳实践检查，装 Modern Web Guidance 后 ~90%。
  来源: JavaScript Weekly #811 / Frontend Focus #767 | [链接](https://javascriptweekly.com/issues/811)
- **Modern Web Guidance 1.0** - 给 coding agent 的 web 平台/Best Practices 技能集，Lea Verou/Brosset/Archibald 等多方共维；`modern-web-guidance` CLI 导入。
  来源: Frontend Focus #766 / JSer.info | [链接](https://frontendfoc.us/issues/766)
- **本地跑 AI 编码模型** - 本地模型够日常编码用，接进编辑器/终端 agent，代码私有、无按 token 账单（React Status #496 / Frontend Focus #766）。
  来源: React Status | [链接](https://react.statuscode.com/issues/496)
- **AI 数学发现狂潮** - 重大数学结果直接上 GitHub；Scott Aaronson「我的天啊 x4」；黄仁勋回归 NVIDIA 前 Polymarket 交易一天 14 倍（阮一峰 #421）。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html)
- **指纹脚本骗 LLM** - 用禁忌主题命名标识符 + 隐形 Unicode 藏提示，让 LLM 拒绝分析（fingerprint.garden 展示）。
  来源: JavaScript Weekly #809 | [链接](https://javascriptweekly.com/issues/809)
- **GitHub Octoverse 2026** - TypeScript 成 GitHub 第一语言（按贡献者），~44% TS 合并 PR 有 AI 参与。
  来源: JavaScript Weekly #809 | [链接](https://javascriptweekly.com/issues/809)

### 🔒 安全
- **⚠️ Vite dev server RCE** - 暴露网络的 dev server 可远程代码执行：升 8.3.7 / 8.2.5 / 8.1.7 / 7.3.8 / 6.4.6。
  来源: React Status #497 | [链接](https://react.statuscode.com/issues/497)
- **Next.js 16.4.5 / 15.5.29 安全发布** - 修复 7 条通告，多为 Cache Components bug。
  来源: React Status #496 | [链接](https://react.statuscode.com/issues/496)
- **React2STEAL 在打未打补丁的 React2Shell 服务器** - 建议检查你的应用（React Status #498）。
  来源: React Status | [链接](https://react.statuscode.com/issues/498)
- **Why Next.js 今年 51 条安全通告** - AI 让老 bug 更易被发现，70% 漏洞藏在一岁以上代码；官方讲应对策略。
  来源: React Status #498 | [链接](https://react.statuscode.com/issues/498)
- **Node.js 10 条漏洞安全发布** - 22.23.4/24.22.1/26.12.1（High：NUL 切断 DNS 解析、TLS 证书校验绕过、Brotli 解码器越界写等）。
  来源: JSer.info #782 | [链接](https://jser.info/2026-11-09/typescript-7.1-beta-node.js-26-lts27-alpha-safari-27.1/)
- **SSH 私钥不再落盘** - 存进 Bitwarden 的做法（阮一峰 #421 推荐文）。
  来源: 阮一峰 | [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html)

### 🐙 GitHub/开源
- **backnotprop/plannotator** - Agent 工作区：塑形、决策、计划、批注、评审代码，一键把团队反馈发给 agent。
  来源: GitHub Trending | [链接](https://github.com/backnotprop/plannotator)
- **n8n-io/nod** - n8n 的开源个人 agent：有自己的「电脑」，追发票、备会议、在真实网站取消试用，行动前会询问，跑在本机自选模型。
  来源: GitHub Trending | [链接](https://github.com/n8n-io/nod)
- **alibaba/open-code-review** - 阿里规模的代码评审工具：确定性管线 + LLM Agent 混合架构，行级评论，内置 NPE/线程安全/XSS/SQL 注入多语言规则集。
  来源: GitHub Trending | [链接](https://github.com/alibaba/open-code-review)
- **ChromeDevTools/chrome-devtools-mcp** - Chrome DevTools 官方 MCP server，给 coding agent 用。
  来源: GitHub Trending | [链接](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- **GoogleChrome/modern-web-guidance-src** - 让 coding agent 跟上 web 最佳实践的官方技能库（对应 Modern Web Guidance 1.0）。
  来源: GitHub Trending | [链接](https://github.com/GoogleChrome/modern-web-guidance-src)
- **google-labs-code/stitch-skills** - 配合 Stitch MCP 的 Agent Skills 库，遵循开放标准，兼容 Antigravity/Gemini CLI/Claude Code/Cursor。
  来源: GitHub Trending | [链接](https://github.com/google-labs-code/stitch-skills)
- **tradermonty/claude-trading-skills** - 面向股票投资者的 Claude Code 技能：市场分析、技术图表、经济日历、筛选器。
  来源: GitHub Trending | [链接](https://github.com/tradermonty/claude-trading-skills)
- **mvanhorn/last30days-skill** - 跨 Reddit/X/YouTube/HN/Polymarket 调研任意话题并合成有据摘要的 agent skill。
  来源: GitHub Trending | [链接](https://github.com/mvanhorn/last30days-skill)

### 📈 Hacker News 热门
- 本期 HN Show 源抓取失败（HTTP 502，且 gom 兜底工具名失效），已按流程标注，不影响其他分类。
- 替代参考：Frontender Digest #493 本周热文包括 **Cloudflare Browser Run（给 AI agent 的 headless Chrome）**、**ChatGPT Sites 深潜**、**Remix v3 速评**、**context menu 面向开发者**等。
  来源: Frontender | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-493-16-22-november-2026-0e7caff3f276)

---
📅 抓取时间: 2026-11-29 06:32
📡 数据源: 8/10 成功（FE News、Hacker News Show 主抓失败；FE News 已通过页面抓取补齐月刊正文，HN Show 未恢复已标注）
