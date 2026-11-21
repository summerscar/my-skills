---
layout: default
title: 前端技术周报 (2026-11-22)
date: 2026-11-22
category: RSS 周报
---

## 📰 前端技术周报 (2026-11-22)

### 📝 本周要点
- **Tailwind Labs 并入 Shopify** - 创始人 Adam Wathan 宣布 Tailwind Labs 加入 Shopify；Tailwind CSS 保持 MIT 开源，但付费业务 Tailwind Plus 与 ui.sh 停止新增订阅，团队将在 Shopify 真实产品环境中继续维护框架。
  来源: FE News | [链接](https://tailwindcss.com/blog/tailwind-is-joining-shopify)
- **Deno 团队全员加入 Cloudflare** - Ryan Dahl 宣布 Deno 团队并入 Cloudflare；Deno 运行时未来一年仅做维护、随后停更，Deno Deploy 六个月后关停，JSR 继续运营并迁移到 Cloudflare，celld 将与 workerd 合并。
  来源: FE News | [链接](https://deno.com/blog/cloudflare)
- **Svelte 十岁生日** - Svelte 首个 commit 于 2016-11-16，JavaScript Weekly 811 期发文祝贺；同期 Solid 2.0 正式发布并上线 npm。
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/811)
- **阮一峰周刊 #420：最分心的一年** - Hugging Face 布道师 Alejandro AO 年度回顾引发共鸣：AI 让人同时推进 4-10 个 Agent、每天消耗数百万 token，结果每个项目都浅尝辄止；「AI 让事情变简单，但不会让时间变多」。
  来源: 阮一峰科技爱好者周刊 | [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html)
- **Next.js 安全公告频繁之谜** - React Status 分析 Next.js 为何频繁发布安全公告：框架庞大、依赖多、RSC 引入的新边界使其成为高价值攻击面。
  来源: React Status | [链接](https://react.statuscode.com/issues/498)

### ⚛️ React/前端框架
- **React 19.3** - 实验性的 `<ViewTransition>` 与 Fragment Refs 转正；新增 `use(browser())` 可在条件中把组件排除在 SSR 之外；`'use client'` 模块的 Context 可直接在 Server Component 中渲染；支持 Trusted Types。Next.js 16.4 同批搭载。
  来源: FE News / JSer.info | [链接](https://react.dev/blog/2026/09/09/react-19-3)
- **shadcn 的下一个东西：UI SDK** - shadcn 联合 Vercel 推出 UI SDK：50+ 无头可访问行为（roving focus、typeahead、popup、拖放等），可组合进 React/Vue/Svelte/Solid 及 Web Components。
  来源: React Status / JavaScript Weekly | [链接](https://ui-sdk.dev/docs/core/changelog/introducing-ui-sdk)
- **TanStack 的浏览器端小 React** - TanStack 推出一个更轻量的浏览器端 React 替代方案（React Status 495 期）；同期 TanStack Start 1.0 正式稳定，Selective SSR、createServerFn、全栈中间件、可选 RSC，Lovable 新应用与 Netlify AI 应用构建器均已采用。
  来源: React Status / FE News | [链接](https://tanstack.com/blog/tanstack-start-1-0)
- **Redux Toolkit 的 3.0 之路** - RTK 3.0 迁移路线与 API 设计（React Status 496 期）。
  来源: React Status | [链接](https://react.statuscode.com/issues/496)
- **Remix 3 正式发布** - Remix 3 在多伦多 Remix Jam 2026 上首个稳定版发布：单包全栈框架（路由、数据库、schema 校验、非打包资产服务器、新 UI 运行时），UI 运行时不依赖 React 而是自己的组件模型；3.1 将 SSR 速度再提约 2 倍。
  来源: FE News | [链接](https://github.com/remix-run/remix/releases/tag/remix@3.0.0)
- **htmx 4.0.0** - 请求底层由 XHR 换成 fetch；属性默认不再向子元素继承（需 `:inherited` 后缀，漏加 `hx-headers` 会丢 CSRF token）；事件名改为 `htmx:phase:action`；内置 idiomorph morph 与 `<hx-partial>`；npm latest 标签 2027 年初前仍是 2.x，4.0 走 next。
  来源: FE News | [链接](https://four.htmx.org/announcements/2026-08-28-htmx-4.0.0-is-released)
- **React Flow 13** - 两年来的首个大版本，大画布场景重渲染显著减少，新增 useNode/useEdge hooks；Vue Flow 并入 xyflow 家族。
  来源: JavaScript Weekly | [链接](https://xyflow.com/blog/react-flow-13-major-release)
- **Solid 2.0 稳定版** - 2.0.0 上线 npm 并更新文档；XState v6 Beta、Excalibur 1.0（2D 游戏引擎 13 年后 1.0）、JSNES 3.0（NES 模拟器通过 134 项精度测试）。
  来源: JavaScript Weekly | [链接](https://github.com/solidjs/solid)

### 📚 JavaScript/TypeScript
- **TypeScript 7 的 Rust 移植潮（tsrs / ts-rust / bun check / tsc-ts）** - Cloudflare+VoidZero 与 Owner.com 在 Oxc 内孵化 tsrs（Rust 版 tsc，WASM 下同 worker 数比 TS 7.0 快至 8 倍、内存省 70%）；ts-rust 是 10 小时内做出的实验性移植且通过全部 13,728 项编译器测试，将与 tsrs 合并；Bun 1.4.3 内置 `bun check` 类型检查器（比 tsc 快 3-6.4 倍）；Vercel Labs 还有把 TS 7.0.2 再移植回 TS 并用 scriptc 编译成二进制的 tsc-ts 实验。
  来源: FE News / JSer.info | [链接](https://blog.cloudflare.com/typescript-rust-port)
- **TypeScript 7.1 Beta / Node.js 26 LTS / 27 Alpha / Safari 27.1** - JSer #782 期速报。
  来源: JSer.info | [链接](https://jser.info/2026/11/09/typescript-7.1-beta-node.js-26-lts27-alpha-safari-27.1/)
- **Node.js 安全更新** - v26.13.1 LTS / v24.22.3 / v22.23.5：修复可让客户端崩溃服务器的 HTTP/2 缺陷，以及可能泄漏其他连接内存的 HTTPS bug。
  来源: JavaScript Weekly | [链接](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases)
- **Bun AOT 编译器内幕** - Bun 团队发布一篇密度很高的技术长文，讲解其开发中 AOT 编译器的工作原理。
  来源: JavaScript Weekly | [链接](https://bun.com/bun-aot-how)
- **Promise 到底如何 resolve？WebKit bug 视角** - 一个构造的 Promise 让 Bun 和 Safari 双双挂起，Alistair 修复 bug 并借此讲清 resolve() 的真实行为、「resolved 不是真实的 Promise 状态」。
  来源: JavaScript Weekly | [链接](https://alistair.sh/thenables)
- **函数内 1.3 万个局部变量导致 V8 栈溢出** - OCaml→JS 转译器的输出引发的真实事故复盘。
  来源: JavaScript Weekly | [链接](https://tarides.com/blog/2026/11/12/fixing-a-stack-overflow-shrank-js-of-ocaml-output-by-16)
- **npkill 1.0** - 经典 node_modules 清废工具两年来的首次大版本：开始扫 `.next`、`.turbo` 等缓存/构建产物，提供 20 种生态「profile」。
  来源: JavaScript Weekly | [链接](https://zaldih.com/en/post/npkill-1-0-0/)
- **type-fest 6.0 / Prettier 3.10 / p5.js 2.4** - type-fest 新增 120 个类型且要求 TS 6；Prettier 3.10 支持最新 JS 提案与 Flow 新语法、可选 Zig 写解析器 Yuku 提速；p5.js 2.4 扩展 SVG 与 3D 模型支持。
  来源: JavaScript Weekly | [链接](https://github.com/sindresorhus/type-fest/releases/tag/v6.0.0)

### 🎨 CSS/样式
- **StyleX 改写 Linear 的未来** - Linear 团队把 styled-components 整体迁到 Meta 的 StyleX：构建期生成样式、杜绝外部覆盖回归，1000+ PR 完成；重渲染组件多的页面主线程 CPU 降 20-35%，并公开了确定性的 codemod。
  来源: FE News | [链接](https://linear.app/now/styling-linear-for-the-future-stylex)
- **纯 CSS 检测元素重叠** - Ahmad Shadeed 演示五段式技巧：锚点定位 + 20px 虚拟元素 + overflow-x:auto + 滚动时间线 + 样式容器查询，无 JS 感知装饰元素与内容的重叠并隐藏。
  来源: FE News | [链接](https://ishadeed.com/article/css-detect-overlap/)
- **Safari 将自动给你的站点「变暗」** - Frontend Focus 765 期：Safari 对未做暗色适配的站点自动反色。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)
- **响应式设计不只是缩窗口** - Frontend Focus 766 期：以容器、用户意图与设备能力重新理解响应式。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/766)
- **JPEG XL vs AVIF（Jake Archibald）** - 有损压缩 AVIF 全面胜出（默认强度下照片文件小 15-25%、快 2-3 倍解码），无损 JPEG XL 反超（AVIF 大 30-120%）；推荐默认 AVIF 4:4:4，异常大的文件试 jixel 的 JPEG XL，无损失场景用 JPEG XL；渐进渲染目前仅 Chrome/Firefox 可见。
  来源: FE News | [链接](https://jakearchibald.com/2026/jpeg-xl-vs-avif/)

### 🛠 工具/构建
- **Next.js 16.4 + next-bundle-optimizer** - 新版 Cache Components 模型（`'use cache'` 指示器 + `ensureStatic` + `await navigation()`）开始向所有应用推广；Turbopack 磁盘缓存缩 20-25%、lazy server HMR；配套 agent skill `next-bundle-optimizer` 借 Turbopack 模块图与 Bundle Analyzer JSON 找最小割，v0 与 vercel.com 累计压掉约 2MB 无谓 JS。
  来源: FE News | [链接](https://nextjs.org/blog/next-16-4)
- **Chrome 154 自适应 iframe** - 嵌入页给 iframe 设 `frame-sizing: content-height`，被嵌文档加 `responsive-embedded-sizing` 元标签，加载完自动报告尺寸、内容变化调 `window.requestResize()`，告别 postMessage 同步高度脚本；Firefox/Safari 未跟进，需保留旧方案。
  来源: FE News | [链接](https://www.bram.us/2026/09/23/responsive-iframes/)
- **Firefox 159 开发者版说明** - 滚动驱动动画默认开启（三大浏览器全线可用）；新增范围化 CustomElementRegistry（每棵 Shadow 树独立注册表）、HTML Sanitizer API（`Element.setHTML` 解析期即清洗）、移除旧版 masonry 语法。
  来源: FE News | [链接](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/159)
- **Chrome 155 Tabs Split View API** - 扩展可创建/解除 Split View（`splitWithTabId`、`tabs.createSplit`、`tabs.unsplit`，Tab 上带 `splitViewId`），无需 manifest 权限；与 Mozilla 等厂商在 WICG 共同设计。
  来源: FE News | [链接](https://developer.chrome.com/blog/split-view-api-extensions)
- **Chrome 团队提出 Cross-Origin Storage API** - 站点间共享 AI 模型、WASM 等大资产，用户只需下载一次。
  来源: JavaScript Weekly | [链接](https://developer.chrome.com/blog/introducing-cross-origin-storage)
- **Kitesurf：Cloudflare 的 Agent 浏览器开源** - 实验性 agent 浏览器：TypeScript 为主、V8 isolate 跑 JS、Rust→WASM 做布局绘制，无 Chromium，Puppeteer 可驱动。
  来源: JavaScript Weekly | [链接](https://blog.cloudflare.com/kitesurf-open-source/)
- **Flashwright：更快的 Playwright fork** - 保持 Playwright API 与测试运行器，per-worker 复用浏览器上下文、不等动画收敛，基准快 2-4 倍。
  来源: JavaScript Weekly | [链接](https://flashwright.dev/)
- **BrowserPod 4.0：浏览器里的类 Linux 微 VM** - WASM 沙箱跑 Node/npm/git/bash，v4 起免费（非开源、走 CDN）；Nitro 作者 Pooya Parsa 还把真 Linux 内核编成 WASM（unkernel，1 秒内进 shell）。
  来源: JavaScript Weekly | [链接](https://browserpod.io/blog/browserpod-40/)
- **Val Town 停止服务** - 云端 JS 托管 Val Town 于 1 月 10 日关停，代码 2 月开源。
  来源: JavaScript Weekly | [链接](https://blog.val.town/winding-down)
- **AWS Emulator 官方本地仿真器** - 官方 SDK/CLI 可指向的本地模拟器，覆盖数百个服务接口，主要面向 agent（而且本身就是 agent 协作建成的）。
  来源: JavaScript Weekly | [链接](https://github.com/aws/aws-emulator)
- **SlickGrid 6.0 / XState v6 Beta / Excalibur 1.0 / JSNES 3.0 / Fontkit 3.0 / dts-bundle-generator 10.0** - 数据网格零依赖 + 四边冻结；状态机库下一个大版本 beta；2D 游戏引擎 1.0；NES 模拟器 3.0；字体引擎 ESM-only；TS 声明打包器 10.0。
  来源: JavaScript Weekly | [链接](https://github.com/6pac/SlickGrid)

### ⚡ 性能
- **JS 框架的「AI 成本」基准** - Nolan Lawson 让 Claude Opus 5.5 用 12 种框架组合各跑 5 次做宝可梦 App：成本 Hono+htmx 最低（$2.67）、Angular 最高（$4.97）；token 量 Nuxt 最少（385 万）、Angular 最多（976 万）；首屏 JS Astro 0KB vs Next.js 142KB；Lighthouse 差异不大。仓库开源可复跑。
  来源: FE News | [链接](https://nolanlawson.com/2026/10/28/the-ai-cost-of-javascript-frameworks/)
- **React Context 变便宜：React Compiler** - 5000 个 Radio 的例子表明：与其消灭重渲染（useSyncExternalStore vs memo 拆分 p95 都 18-19ms）不如让单次渲染更便宜；React Compiler 18.4ms，并给出无 Compiler 场景的 `withContextSelector` 辅助。
  来源: FE News | [链接](https://jjenzz.com/making-react-context-cheap/)
- **e18e 元框架持续基准** - 跟踪 Nuxt/Astro/SvelteKit/SolidStart 等的安装体积、构建时长、渲染速度，仪表盘上线。
  来源: JavaScript Weekly | [链接](https://e18e.dev/blog/launching-the-framework-performance-project/)
- **MDN：图片格式——编解码器与压缩工具** - 新文补全图片格式系列：常见编解码器与压缩工具选型。
  来源: MDN Blog | [链接](https://developer.mozilla.org/en-US/blog/image-formats-codecs-compression-tools/)

### 🧪 测试/质量
- **三周迁移 10,144 个测试：Jest → Vitest** - Subito 的 AI 辅助大规模迁移实录，含诚实的踩坑总结。
  来源: JavaScript Weekly | [链接](https://dev.to/subito/we-migrated-10144-tests-from-jest-to-vitest-in-3-weeks-the-honest-ai-assisted-truth-527)
- **Oxlint 规则守护 StyleX 迁移** - 在 Linear 迁移中用 Oxlint 拦截样式书写错误与设计令牌误用（并入工具章节，此处提及）。
  来源: FE News | [链接](https://linear.app/now/styling-linear-for-the-future-stylex)
- **Prettier 3.10 可选 Yuku 解析器** - Zig 写的 JS/TS 解析器替换 Prettier 默认解析器提速（并入工具章节）。
  来源: JavaScript Weekly | [链接](https://prettier.io/blog/2026/11/11/3.10.0)

### 🤖 AI/机器学习
- **Chrome 团队：AI 写前端代码最常见的 10 个错误** - 编码 agent 爱用过期套路：手写 focus trap 而非 `inert`、JS overlay 而非 `popover`、Passkey 实现缺口、XSS 防御漏洞；同时是给人用的检查清单。
  来源: JavaScript Weekly / Chrome Blog | [链接](https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev)
- **How to be more ambitious: A tutorial for humans with models** - Anthropic Claude.ai/Co-Work 负责人 Felix Rieseberg（兼 Electron 协维）谈「对模型更大胆」：把野心拆成速度/高度/深度/范围四向，给出让模型先回答「顶级专家还会做什么」的提示词模板，500 万浏览。
  来源: FE News | [链接](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
- **LukeW 的 AI 设计专栏** - 99 篇 ai design 文章索引；要点：多 Agent 场景要「多视图」而非纯聊天，为 Agent 建立设计系统（设计令牌 + AGENTS.md）。
  来源: FE News | [链接](https://www.lukew.com/ff?tag=ai%20design)
- **AI JS Day 2026（JetBrains，11-13 直播）** - Danny Thompson、Kent C. Dodds、Marina Wyss 三场演讲 + 七家前端工具团队（Chrome DevTools、Storybook、MUI、Callstack、Figma、WebStorm）谈 AI 原生前端工作流，YouTube 有录播。
  来源: FE News | [链接](https://lp.jetbrains.com/ai-js-day-2026/)
- **Harvard 研究：AI 编码把瓶颈移到了代码评审** - Agent 几分钟写完 PR，审查吃掉整个下午（JavaScript Weekly 811 期赞助位与周刊 #420 言论区均呼应此主题）。
  来源: 阮一峰周刊 #420 | [链接](https://complexdiscovery.com/harvard-researchers-find-ai-coding-agents-shifted-the-bottleneck-to-code-review/)
- **Notion 的 CRDT 并发编辑** - Notion 2025-07 上线 CRDT 系统：文本用 RGA 系序列 CRDT + Lamport 时钟，格式走 Peritext，块分拆靠带 L/R 检索标签的切片；现在每分钟处理数百万 CRDT 操作。
  来源: FE News | [链接](https://www.notion.com/blog/how-notion-handles-concurrent-editing-with-crdts)
- **多智能体系统的三种模式** - 管道式 / 编排式 / 白板式（周刊 #420 文章区推荐）。
  来源: 阮一峰周刊 #420 | [链接](https://kadhar.dev/blog/multi-agent-systems-from-scratch)

### 🔐 安全
- **为什么 Next.js 安全公告这么多** - 框架面大 + RSC 新边界 + 生态组件，Next.js 成为高频发安全公告的框架之一（React Status 498 期）。
  来源: React Status | [链接](https://react.statuscode.com/issues/498)
- **Optimizely 供应链攻击** - 攻击者利用 Optimizely A/B 测试平台缺陷向终端用户注入恶意脚本，波及 Zoom、BBC、GitLab 等（已移除）；CSP 在事故中确实起了拦截作用。第三方脚本 + Polymarket 260 万美金被盗案都指向 CSP/Integrity 复习。
  来源: JavaScript Weekly | [链接](https://blog.report-uri.com/worlds-largest-brands-infected-with-malware-via-optimizely/)
- **uBlock Origin 元素选择器 0day（已修）** - 有趣的 postMessage + iframe 利用链。
  来源: JavaScript Weekly | [链接](https://iter.ca/post/ubo-uxss/)
- **旧 script 标签里的间谍软件** - Frontend Focus 764 期：藏在老脚本标签里的恶意代码考古。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/764)
- **隐藏 JS 错误：JSON.stringify(err) 为什么是 {}** - Error 对象的 stack/cause 在 worker 边界与 Pino/Winston 日志里的真实存活情况。
  来源: JavaScript Weekly | [链接](https://blog.gaborkoos.com/posts/2026-11-12-Your-JS-Error-Is-Lying-to-You/)

### 🐙 GitHub/开源
- **backnotprop/plannotator** - 与 coding agent 保持同步的工作台：塑形、决策、计划、批注、代码评审、一键把反馈发回给 agent。
  来源: GitHub Trending | [链接](https://github.com/backnotprop/plannotator)
- **google-labs-code/stitch-skills** - 配合 Stitch MCP server 的 Agent Skills 库，遵循开放标准，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。
  来源: GitHub Trending | [链接](https://github.com/google-labs-code/stitch-skills)
- **GoogleChrome/modern-web-guidance-src** - 让 coding agent 跟上最新 Web 最佳实践的指导源码。
  来源: GitHub Trending | [链接](https://github.com/GoogleChrome/modern-web-guidance-src)
- **alibaba/open-code-review** - 阿里规模验证的混合架构代码评审工具：确定性管线 + LLM Agent，行级精确评论，内置多语言规则集（NPE、线程安全、XSS、SQL 注入），支持 OpenAI/Anthropic 兼容接口。
  来源: GitHub Trending | [链接](https://github.com/alibaba/open-code-review)
- **mvanhorn/last30days-skill** - 一个 agent skill：跨 Reddit/X/YouTube/HN/Polymarket/全网调研任意话题并合成有据可查的摘要。
  来源: GitHub Trending | [链接](https://github.com/mvanhorn/last30days-skill)
- **ChromeDevTools/chrome-devtools-mcp** - 官方 Chrome DevTools MCP，给 coding agent 调试前端。
  来源: GitHub Trending | [链接](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- **tradermonty/claude-trading-skills** - 面向股票交易者/投资者的 Claude Code skills：行情分析、K 线、经济日历、筛选器、策略开发。
  来源: GitHub Trending | [链接](https://github.com/tradermonty/claude-trading-skills)
- **ag-ui-protocol/ag-ui** - AG-UI：Agent-User 交互协议，把 agent 带进前端应用。
  来源: GitHub Trending | [链接](https://github.com/ag-ui-protocol/ag-ui)

### 📣 Hacker News 热门（Show HN）
- **zero-csharp（110 分 / 84 评论）** - 用 C# 的零知识/纯函数风格写的……标题党式的 Show HN 项目（onurgumus.github.io）。
  来源: Hacker News | [链接](https://onurgumus.github.io/zero-csharp/index.html)
- **OpenComputer（Show HN）** - 开源团队级云端 coding agent，可跑在你自己的 AWS/GCP/Azure 里：agent harness 与沙箱同驻一个持久 VM。
  来源: Hacker News | [链接](https://github.com/diggerhq/opencomputer)
- **cornholenews.news（237 分 / 121 评论）** - 基于角球新闻的独立新闻站。
  来源: Hacker News | [链接](https://cornholenews.news)
- **HippoMaps（Show HN）** - 基于 OpenStreetMap + 自研 Overpass 引擎的地图导航 App，目标「不再需要 Google Maps」。
  来源: Hacker News | [链接](https://hippomaps.ch/)
- **Foolscap（Show HN）** - 反向思路的 AI 写作工具：增强人的创造力而非替人思考写作。
  来源: Hacker News | [链接](https://foolscap.works/)
- **Mastra 两周年（Show HN 跟进）** - TS 开源 agent 框架 Mastra 团队回访：两年前的 Show HN 之后下载量翻倍的故事。
  来源: Hacker News | [链接](https://news.ycombinator.com/item?id=50548660)
- **Voyager（Show HN）** - 旅行者 1 号距地一个光日的互动站点：实时位置、核电池剖面、数据计算机、金唱片封面。
  来源: Hacker News | [链接](https://rshekhar.com/voyager/)
- **exitpath（251 分 / 94 评论）** - 交互式「退出路径」网页作品。
  来源: Hacker News | [链接](https://exitpath-ruddy.vercel.app/)

### 📖 周刊摘要
#### 阮一峰科技爱好者周刊 #420（2026-11-20）
- **最分心的一年** - Hugging Face 布道师 Alejandro AO 年度回顾：手上常同时有 4-10 个 Agent 推 3-4 个项目，每天数百万 token，但每个都浅尝辄止；「AI 让事情变简单，但不会让时间变多」，要做减法、聚焦最重要的事。
  来源: [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html)
- **《GTA6》的写实主义** - GTA6 本周发售、口碑爆棚，一个玩家亲历「帮困司机讹诈保险公司」的荒诞剧情被广泛传播。
  来源: [链接](https://www.bloomberg.com/news/features/2026-11-18/gta-6-review-rockstar-games-latest-is-a-masterpiece)
- **一句话消息** - 沙发+滑板车上街被拦；西班牙出土欧洲首具梁龙化石（暗示 1.5 亿年前欧亚陆桥）；黑猩猩没进化成人或与 700 万年前一场病毒有关。
  来源: [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html)
**工具推荐**：
- **sgrep** - 语义搜索版 grep [链接](https://github.com/arunsupe/semantic-grep)
- **Netdata** - 一屏看全部服务器/服务状态的开源仪表板 [链接](https://github.com/netdata/netdata)
- **13ft** - 抓付费墙内网页的开源站点（需自建）[链接](https://github.com/wasi-master/13ft)
- **Srcbook** - TS/JS 版 Jupyter 网页笔记本 [链接](https://github.com/srcbookdev/srcbook)
- **Photoshot** - 基于浏览器的开源图片编辑器 [链接](https://github.com/Abraham721/photoshot)
- **Arke** - Windows 资源管理器替代品，读写/排序/缩略图/搜索全离界面线程 [链接](https://github.com/Koimsurai/Arke)

#### FE News 月刊（2026-11）
- **头条：Tailwind Labs 并入 Shopify、Deno 并入 Cloudflare** - 详见本周要点；JS 基础设施的「合并潮」本周集中爆发。
  来源: [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **AI 与框架** - Nolan Lawson 的 12 框架 AI 成本基准；Next.js 16.4 + next-bundle-optimizer；Chrome「AI 写前端 10 大错误」；Felix Rieseberg 的大胆提示词教程；Notion CRDT 内幕。
  来源: [链接](https://fenews.substack.com/p/fe-news-2026-11)
- **浏览器与 CSS** - Chrome 154 自适应 iframe、Chrome 155 Tabs Split View API、Firefox 159 滚动动画默认开、Jake 的 JPEG XL vs AVIF 实测。
  来源: [链接](https://fenews.substack.com/p/fe-news-2026-11)
**代码与工具**：
- **tsrs / ts-rust / bun check / tsc-ts** - TypeScript 7 的四种移植实现（Rust×2、Bun 内置、Vercel 的 TS 再移植）[链接](https://blog.cloudflare.com/typescript-rust-port)
- **Remix 3** - 不依赖 React 的新 UI 运行时，全栈单包框架 [链接](https://github.com/remix-run/remix/releases/tag/remix@3.0.0)
- **TanStack Start 1.0** - Selective SSR + 类型安全 server functions，Inngest/Railway 已从 Next.js 迁来 [链接](https://tanstack.com/blog/tanstack-start-1-0)
- **@lukeed/html** - 3-6 倍更快的 HTML 解析器（带源码位置与选择器），gzip 6.3kB [链接](https://github.com/lukeed/html)
- **PostgreSQL internals** - pgrun 的等轴 3D 交互可视化：WAL、checkpoint、VACUUM、故障恢复动画 [链接](https://pgrun.dev/postgres-internals)
- **pixel** - 用 React API 在终端里画 GUI（kitty 图形协议），内置 WebView/DevTools [链接](https://pixelgui.com/)
- **affectUI** - 面向 AI 产品/SaaS 的 React 组件集（agent 状态、快速决策列表等），shadcn CLI 可装、带 MCP [链接](https://www.affectui.com/)
- **cindy** - 能操作文件/浏览器/应用的开源 AI agent 客户端（Electron + Expo RN 单仓）[链接](https://github.com/makecindy/cindy)
- **pr-lens** - 用 LLM 把 PR diff 画成动画架构图+数据流图的代码评审工具 [链接](https://github.com/coldteadotai/pr-lens)
- **ai-newtab** - 根据浏览记录让 Claude 每天生成新标签页的 Chrome 扩展（WXT + MV3）[链接](https://github.com/ThariqS/ai-newtab)
- **rea** - 让 coding agent 逆向分析二进制/Electron/.NET/网站的 MCP+CLI [链接](https://github.com/morluto/rea)

#### JavaScript Weekly #811（2026-11-17）
- **本周主题：AI 写前端的 10 个常见错误、Svelte 十周年、Solid 2.0、Node 安全更新** - 见 AI/安全/框架/JS 各章节。
  来源: [链接](https://javascriptweekly.com/issues/811)
**代码与工具**：
- **Kitesurf** - Cloudflare 开源的 agent 浏览器（V8 isolate + Rust/WASM）[链接](https://blog.cloudflare.com/kitesurf-open-source/)
- **Flashwright** - 快 2-4 倍的 Playwright fork [链接](https://flashwright.dev/)
- **File Viewer** - 内部应用的多格式只读文件查看器（Office/PDF/CAD/邮件等）[链接](https://github.com/flyfish-dev/file-viewer)
- **BrowserPod 4.0 / unkernel** - 浏览器内微 VM / WASM 编译的真 Linux 内核 [链接](https://browserpod.io/blog/browserpod-40/)

### 🗞 其他
- **Frontend Focus：开发者眼中的 HTML** - 第 767 期调查开发者当前对 HTML 的看法与吐槽。
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/767)
- **Frontender 周报 #492（11-08~11-15）** - 收录要点：Modern Web Guidance 1.0（「你 coding agent 缺的 Web 平台知识」）、WebMCP 用 To-Do 应用讲解、Chrome 157 的 HTML-in-Canvas、Claude 两周让 claude.ai 快 3 倍等。
  来源: Frontender (Medium) | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-492-8-15-november-2026-23705faac2be?source=rss-bba528c37a0c------2)
- **JSer.info #782** - TypeScript 7.1 Beta、Node.js 26 LTS/27 Alpha、Safari 27.1 速报（详见 JS/TS 章节）。
  来源: JSer.info | [链接](https://jser.info/2026/11/09/typescript-7.1-beta-node.js-26-lts27-alpha-safari-27.1/)
- **MDN MCP server 持续更新** - MDN 官方博客系列：MCP server 让 agent 直接查 MDN 文档。
  来源: MDN Blog | [链接](https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/)
- **数据源说明** - FE News (Substack) 本次批量抓取失败（本地与 tavily 兜底均异常），已按流程对 `/archive` 与最新月刊正文单独抓取补齐；其余 9/10 源成功。
  来源: 本鱼 | [feeds](https://github.com/summerscar/my-skills/tree/main/.agents/skills/rss-reporter/references/feeds.json)

---
📅 抓取时间: 2026-11-22 06:30
📡 数据源: 10/10 成功（FE News 经单独兜底补齐）
