---
layout: default
title: 前端技术周报 (2026-12-13)
date: 2026-12-13
category: RSS 周报
---

## 📰 前端技术周报 (2026-12-13)

### 📝 本周要点

- **AI 模型破解椭圆曲线加密（P-256 安全性骤降）** - NSA 发布公告要求互联网行业立即向后量子密码过渡，P-256 密钥安全性从 128 位降至约 85 位，比特币等加密货币出现大跌；谷歌与 Firefox 宣布在浏览器中淘汰 P-256，建议升级到 P-384
  来源: 阮一峰周刊 #423 | [链接](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html)

- **React Server Components 无认证 RCE（CVE-2026-126187，CVSS 9.5）** - RSC 相关包 react-server-dom-webpack/parcel/turbopack 已修复；Next.js 16.4.1 / 15.5.28 及后续安全版本修复了 Cache Components 与 Image Optimization 的关联 RCE；FE News 同期提到 Vite `--host` 暴露的 HTTP 服务 RCE（GHSA-p4f5-76q4-ffq7）
  来源: FE News 2026-12 | [链接](https://fenews.substack.com/p/fe-news-2026-12)

- **Chrome 158 移除浏览器内 XSLT 支持** - RSS/Atom 转 HTML 的浏览器方案需迁移到服务端转换或 Wasm polyfill；Chrome 176（2027 年 8 月）后彻底结束，Firefox/WebKit 也在跟进
  来源: FE News 2026-12 / Chrome 158 Release Notes | [链接](https://developer.chrome.com/blog)

- **TypeScript 7.1 RC** - 类型检查比 7.0 快最多 2.2 倍，附带实验性 WASM 编译版本，可在浏览器中运行 tsc
  来源: JavaScript Weekly #814 | [链接](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)

- **OpenAI 宣称证明 abc 猜想** - 预印本登上 HN 396 分热榜，另有一篇 Schanuel 猜想证明（32 分）；数学 + AI 的标志性事件
  来源: Hacker News | [链接](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)

- **OpenRouter 2026 AI 报告** - 今年 Token 单价同比下降 84%（提示词缓存命中 + 开源模型占比上升）；Agent 占 Token 消耗 79%，开源模型占 73% 消耗但仅拿 1/4 收入
  来源: 阮一峰周刊 #423 | [链接](https://openrouter.ai/state-of-ai/2026)

### ⚛️ React/前端框架

- **React Status #501：2026 年度 React 工具与发布盘点** - 年终专题，汇总本年度最重要的 React 工具与生态发布
  来源: React Status | [链接](https://react.statuscode.com/issues/501)
- **Next.js 16.5 & Storybook 11** - Next.js 16.5 带来更快的 Turbopack 冷构建与实验性 route 相关改进；Storybook 11 发布
  来源: React Status #500 / JavaScript Weekly #814 | [链接](https://nextjs.org/blog/next-16-5)
- **Ricky Hanlon 离开 Meta（但不离开 React）** - React 团队关键成员动态
  来源: React Status #499 | [链接](https://react.statuscode.com/issues/499)
- **Hono 5.0 发布** - 轻量多运行时 Web 框架改为 ESM-only，体积约减半，主打 "agent first" 新工具链；有破坏性变更，附迁移指南
  来源: JavaScript Weekly #814 | [链接](https://github.com/honojs/hono/releases/tag/v5.0.0)

### 📚 周刊摘要

#### 阮一峰科技爱好者周刊（第 423 期）：密码学发生了什么事 [全文](http://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html)

- **AI 破解椭圆曲线加密** - 事件核心是 P-256 安全性从 128 位降至 85 位；约翰·D·库克估算破解成本约 1000 万美元至 10 亿美元；谷歌与 Firefox 将淘汰 P-256，NSA 建议升级到 P-384；NSA 同时要求加快向后量子密码过渡。比特币等加密资产大跌。
- **未来的 PPT** - 推荐 3D 动画 PPT《AI 的未来》，文字宣讲向短视频宣讲演进，创作者需要文案 + 导演双重能力 [Claude artifact](https://claude.ai/artifact/Cy2d8Vn63CtonA1LSah)
- **45°C 冷却水** - 英伟达下一代水冷系统进水温度 45°C，可用空气直接给水降温，冷却塔数量减半甚至取消
- **文章精选**：
  - [SQLite 的最后一次人类发布](https://hackernoon.com/the-last-human-release-of-sqlite) - 作者 D. Richard Hipp 宣布 SQLite 3.54.1 是最后一个纯人类版本，后续将由 AI 参与开发
  - [为什么不用 Rust 重写 ESLint](https://github.com/eslint/eslint/discussions/21626) - 作者 nzakas 解释资源与人力限制；另附 [ESLint 现代化计划](https://github.com/eslint/eslint/discussions/21623)（内置 TS、异步核心、跨文件规则）
  - [OpenRouter 2026 年 AI 报告](https://openrouter.ai/state-of-ai/2026)
  - [Zig、C、Rust、Go 怎么选](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/)
  - [HTML 的 en-GB 与 en_GB](https://www.htmhell.dev/adventcalendar/2026/1/)
  - [为什么大型制药公司放弃抗生素](https://www.construction-physics.com/p/why-did-big-pharmaceutical-companies)
- **工具推荐**：
  - [meta](https://github.com/gitkb/meta) - 统一管理多个独立 Git 仓库，替代 monorepo
  - [猫密码](https://www.catpassword.com/) - 基于 Web Crypto API 的离线随机密码生成器，猫踩键盘 UI
  - [SwiftCrossUI](https://github.com/moreSwift/swift-cross-ui) - Swift 跨平台原生 UI 组件库
  - [Weavon](https://github.com/weavon/weavon) - 命令行文档格式互转，支持 Markdown/Word/HTML/LaTeX/PDF 数十种格式
  - [dfdu](https://github.com/jordond/dfdu) - 终端磁盘占用可视化
  - [MoCast](https://github.com/ismoshushi/mocast) - 安卓播客客户端，为英文播客生成中文字幕
  - [ezNTFS](https://github.com/ixiehao/ezNTFS) - 免费让 Mac 读写 NTFS 设备
  - [netwatch](https://github.com/matthart1983/netwatch) - 终端网络诊断工具，实时抓包并显示连接归属进程
  - [SQLiteAnything](https://github.com/topcss/SQLiteAnything) - 基于 SQLite 提供 12 种数据库协议服务（Redis/Kafka/MQTT/ES 等）

#### JavaScript Weekly #814（2026-12-08）[全文](https://javascriptweekly.com/issues/814)

- **Why Not Rewrite ESLint in Rust** - nzakas 解释 ESLint 重写为 Rust 的阻碍；另附 [ESLint 现代化计划](https://github.com/eslint/eslint/discussions/21623)（内置 TypeScript、异步核心、跨文件规则）
- **ChatGPT 可订阅 MCP 服务器事件** - Svix 赞助，MCP Events 让 ChatGPT 通过带签名的 Webhook 回调订阅 MCP 事件
- **TanStack Oracles：面向 Agent 编码时代的测试方法** - 用自然语言规则（"laws"）描述代码行为，在数千生成场景上验证，已在 lru-cache 中抓出 bug
- **IN BRIEF**：
  - TypeScript 7.1 RC（2.2x 更快检查 + 实验性 WASM 编译器）
  - TC39 [Import Text](https://github.com/tc39/proposal-import-text) 提案进入 Stage 4（`with { type: "text" }` 导入文本文件为字符串）
  - Video.js 停止接受外部 PR（AI 提交泛滥，Sindre Sorhus 也做了同样决定）
- **RELEASES**：Hono 5.0（ESM-only、agent first）、Next.js 16.5、Miro 移除 AngularJS、浏览器中可运行的浏览器引擎

#### FE News 2026-12（韩文月刊，正文摘要）[全文](https://fenews.substack.com/p/fe-news-2026-12) | [GitHub 原文](https://github.com/naver/fe-news/blob/master/issues/2026-12.md)

- **critical-script：배달의민족（Delivery）WebView LCP 改善 25~36%** - 把关键脚本内联到 HTML，API 请求与 JS 包下载并行；以 URL 为键缓存 Promise，axios 拦截器命中缓存即跳过网络请求；Vite 插件化，`*.critical.ts?as-critical-script` 用法；内联脚本与主包独立，只能用 Web API（不能用 React/TanStack Query）；80+ 页面已采用；MIT 开源 [critical-script](https://github.com/woowabros/critical-script)
- **Chrome 158 要点**：
  - `<install>` 元素 + `navigator.install()`：Web Install API（PWA 安装跨源请求，仅桌面，Safari 反对）
  - 媒体状态伪类 `:playing` / `:paused` / `:buffering`（与 Safari 15.4、Firefox 150 对齐）
  - `::highlight(*)`：CSS Custom Highlight API 的批量匹配
  - `focus-without-user-activation` 权限策略
  - XSLT 从 Stable 移除，Chrome 176 彻底结束，Firefox/WebKit 跟进
- **React Server Components RCE（CVE-2026-126187，CVSS 9.5）** - RSC 相关包已修复；Next.js 16.0.0~16.4.0 Cache Components 场景受影响，10 月 14 日更新 + 11 月安全版本修复；Vite `--host` 暴露 HTTP 服务 RCE（GHSA-p4f5-76q4-ffq7，Critical）也同期披露
- **Next.js SSR 内存从 ~5GB 降到 ~1GB** - [案例](https://rohitpotato.xyz/thoughts/ssr-requests-still-alive)：react-query v3（TanStack Query）的 `cacheTime` 默认 5 分钟 + `setTimeout` 导致 SSR 请求对象滞留；改 `cacheTime: Infinity` 后 pod 从 4.8GiB 降至 1.2GiB；v4/v5 默认已改为 Infinity
- **Safari 27.3 Beta 要点**：
  - 五大特性将与 Chrome/Firefox 对齐：`Temporal`、`using` 声明、`popover="hint"`、`<dialog>` 的 `closedby` 属性、CSS 其他属性的 `attr()`
  - JS 新增：`Iterator.prototype.includes()` / `.chunks()` / `.zip()`、`import defer`（真正用到时才求值模块）
  - Web API：`fetch()` 支持流式请求体、Navigation API `precommit` 处理器
  - CSS 新特性：`@function`、`if()`、`corner-shape`（Firefox 尚未跟进，需 fallback）
  - Adaptive Dark Mode 会把浅色页面强制变暗；用 `color-scheme: only light` 阻止
- **Node.js Brotli RCE（CVE-2026-111497）** - 2026-10-21 安全版本 v26.12.1 / v24.22.1 / v22.23.4 修复；CISA KEV 收录；Node 内置 `fetch()`、Express 5、body-parser 2 自动解压 Brotli 请求体，SSR/BFF 服务器均受影响（详见 [Broccoli2Shell](https://broccoli2shell.com/)）
- **Cross-Origin Storage API** - Chrome 新提案，按 URL 哈希存储跨源内容，AI 智能体场景（Transformers.js、WebLLM）受益；`navigator.crossOriginStorage.getFileHandle(hash)` 用法
- **HTML-in-Canvas（Chrome 157 试验版）** - `<canvas content="drawable">` 把 DOM 直接嵌入 2D/WebGL/WebGPU 渲染，支持表单、滚动、事件

#### Frontender (Medium) 前端周摘要 #495（2026-12-06）[全文](https://frontender-ua.medium.com/frontend-weekly-digest-495-1-6-december-2026-86626253bab1)

- **Web Dev**：构建跨浏览器测试检查清单；类型错误在 Coding Agent 时间中占比 <1%；AI 正在破坏 Web 比修复更快；Rspack/Webpack/Vite 构建工具选型
- **Performance**：Event Timing 一次 208ms 点击、WebMCP 零条目；DevTools trace 中 agent 应注意的坑；"The f..."（截断）

#### Frontend Focus

- **Chrome 2026 年发布的 33 项 CSS 与 UI 特性** - 年度盘点 [issue #770](https://frontendfoc.us/issues/770)
- **为什么网站长得都一样？AI 是在让情况变糟还是变好？** - [issue #769](https://frontendfoc.us/issues/769)
- **浏览器现在能直接做到的事** - 新 Web 能力综述 [issue #768](https://frontendfoc.us/issues/768)
- **开发者现在怎么看 HTML** - [issue #767](https://frontendfoc.us/issues/767)

#### JSer.info（日文，2026-11-28 期）

- **Solid 2.0「The Long Hold」** - [solidjs 博客](https://www.solidjs.com/blog/solid-2-0-the-long-hold/)；`createResource` / `batch` / `startTransition` 等 API 被移除（破坏性变更），SolidStart 废弃；`createMemo` 支持 Promise 与异步迭代器，`Loading` / `isPending` 管理加载态
  来源: JSer.info #783 | [链接](https://jser.info/2026/11/28/solid-2.0-modern-web-guidance-ladybird/)

### 💻 JavaScript/TypeScript

- **TypeScript 7.1 Beta/RC** - Ambient Modules 的 Import Attributes、`import source` / `import.source()` 支持；`--target es2026` / `--lib es2026` 新增；`Promise.allSettled` 等；RC 版本检查速度比 7.0 提升 2.2x，附 WASM 编译版本可在浏览器跑 tsc
  来源: JSer.info #782 / JavaScript Weekly #814 | [链接](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)
- **TC39 Import Text 提案进入 Stage 4** - `import { x } from "./file.txt" with { type: "text" }` 把文本文件当字符串导入
  来源: JavaScript Weekly #814 | [链接](https://github.com/tc39/proposal-import-text)
- **Video.js 停止接受外部 PR** - 因 AI 写的提交泛滥且缺乏透明度，Sindre Sorhus 已做同样决定；反映前端生态的普遍问题
  来源: JavaScript Weekly #814 | [链接](https://videojs.org/blog/closing-external-pull-requests)
- **Node.js Brotli 解码器 RCE（CVE-2026-111497）** - 10 月 21 日安全更新已修复；Node 内置 fetch、Express 5、body-parser 2 都受影响，SSR/BFF 服务需升级
  来源: FE News 2026-12 / JSer.info | [链接](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)

### 🎨 CSS/样式

- **Chrome 2026 年发布的 33 项 CSS 与 UI 特性** - Frontend Focus 年度盘点，包括 `:playing` / `:paused` 媒体伪类、`::highlight(*)` 批量高亮、`attr()` 在 content 外使用等
  来源: Frontend Focus #770 / FE News | [链接](https://frontendfoc.us/issues/770)
- **Safari 27.3 对齐的 5 大 CSS 特性**：`attr()` 扩展到更多 CSS 属性、`<dialog>` 的 `closedby`、`popover="hint"`、`Temporal`（日期时间 API）、`using` 声明
  来源: FE News 2026-12 | [链接](https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes)
- **CSS 新特性待跟进**：`@function`、`if()`、`corner-shape`（Firefox 尚未支持，需写 fallback）
  来源: FE News 2026-12 | [链接](https://fenews.substack.com/p/fe-news-2026-12)

### 🛠️ 工具/构建

- **Vite `--host` 暴露 RCE（GHSA-p4f5-76q4-ffq7，Critical）** - 开发服务器被暴露为 HTTP 服务时可被远程代码执行；6.4.6 / 7.3.8 / 8.1.7 / 8.2.6 / 8.3.7 已修复，旧大版本跳升到 6.4.6
  来源: FE News 2026-12 | [链接](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- **critical-script（Vite 插件）** - 内联关键脚本优化 LCP，`*.critical.ts?as-critical-script` 用法；压缩结果超 `outputSizeLimit`（默认 8KB）会构建失败；MIT 开源
  来源: FE News 2026-12 | [链接](https://github.com/woowabros/critical-script)
- **Hono 5.0 发布** - ESM-only、体积减半、agent first 新工具链与 skills；有破坏性变更，附迁移指南
  来源: JavaScript Weekly #814 | [链接](https://hono.dev/docs/guides/migrating-to-v5)

### ⚡ 性能优化

- **critical-script LCP 改善案例** - 内联脚本让 API 请求与 JS 包下载并行，LCP 减少 25.2~36.0%，已应用于 80+ 页面
  来源: FE News 2026-12 | [链接](https://techblog.woowahan.com/27864/)
- **Next.js SSR 内存 5GB → 1GB** - react-query v3 `cacheTime` 默认 5 分钟 + setTimeout 导致 SSR 对象滞留；改 `cacheTime: Infinity` 后 pod 内存从 4.8GiB 降到 1.2GiB；v4/v5 已默认 Infinity
  来源: FE News 2026-12 | [链接](https://rohitpotato.xyz/thoughts/ssr-requests-still-alive)
- **Event Timing 一次 208ms 点击** - Frontender 周摘要：WebMCP 零条目、DevTools trace 中 agent 应注意的坑
  来源: Frontender #495 | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-495-1-6-december-2026-86626253bab1)

### 🧪 测试/质量

- **TanStack Oracles：Agent 编码时代的测试方法** - 用自然语言 "laws" 描述代码行为，在数千生成场景上验证；已在 lru-cache 中抓出 bug
  来源: JavaScript Weekly #814 | [链接](https://tanstack.com/blog/introducing-tanstack-oracles)
- **跨浏览器测试检查清单** - Frontender 周摘要：从踩坑经验构建个人检查清单
  来源: Frontender #495 | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-495-1-6-december-2026-86626253bab1)
- **AI 写的 PR 泛滥问题** - Video.js 停止接受外部 PR；Sindre Sorhus 也做了同样决定；生态普遍开始收紧
  来源: JavaScript Weekly #814 | [链接](https://videojs.org/blog/closing-external-pull-requests)

### 🤖 AI/机器学习

- **OpenAI 宣称证明 abc 猜想** - 预印本登上 HN 396 分热榜，另有 Schanuel 猜想证明（32 分）；数学 + AI 的标志性事件
  来源: Hacker News | [链接](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)
- **OpenRouter 2026 AI 报告** - 今年 Token 单价同比下降 84%（提示词缓存 + 开源模型占比上升）；Agent 占 Token 消耗 79%，开源模型占 73% 消耗但仅拿 1/4 收入
  来源: 阮一峰周刊 #423 | [链接](https://openrouter.ai/state-of-ai/2026)
- **类型错误在 Coding Agent 时间中占比 <1%** - Frontender 周摘要：Agent 主要时间花在非类型错误
  来源: Frontender #495 | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-495-1-6-december-2026-86626253bab1)
- **AI 正在破坏 Web 比修复更快** - Frontender 周摘要观点
  来源: Frontender #495 | [链接](https://frontender-ua.medium.com/frontend-weekly-digest-495-1-6-december-2026-86626253bab1)

### 🔒 安全

- **React RSC RCE（CVE-2026-126187，CVSS 9.5）** - 详见本周要点；使用 RSC 的服务需立即检查 react-server-dom-* 版本
  来源: FE News 2026-12 / React Status #498 | [链接](https://github.com/react/react/security/advisories/GHSA-xqc2-xf4c-x3h3)
- **Vite `--host` RCE（Critical）** - 详见工具/构建分类
- **Node.js Brotli RCE（CVE-2026-111497）** - 详见 JavaScript/TypeScript 分类
- **MediaTek AP 驱动 WPA2/WPA3 认证绕过、SAE 密钥恢复、pre-auth DoS** - HN 215 分热榜
  来源: Hacker News / oss-security | [链接](https://www.openwall.com/lists/oss-security/2026/12/12/5)
- **Home Assistant 2026.12.2 关键安全更新** - HN 104 分
  来源: Hacker News | [链接](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)

### 🐙 GitHub/开源（本周 Trending）

- **magnitudedev/magnitude** - 开源推理引擎，把模型分散到 GPU/RAM/SSD 上，在普通 Mac/PC 上跑大模型（Apple Silicon、NVIDIA、AMD、Intel 都支持）
  来源: GitHub Trending Weekly | [链接](https://github.com/magnitudedev/magnitude)
- **jesdga95/basalt** - 为 NVIDIA Blackwell 优化的本地推理引擎
  来源: GitHub Trending Weekly | [链接](https://github.com/jesdga95/basalt)
- **BitterSecurity/Decepticon** - 红队自主 Hacking Agent
  来源: GitHub Trending Weekly | [链接](https://github.com/BitterSecurity/Decepticon)
- **langbot-app/LangBot** - 在聊天里干活的 AI Agent，支持 Discord/Slack/LINE/Telegram/微信/飞书/钉钉/QQ/WhatsApp/Matrix，集成 GPT/DeepSeek/Dify/n8n/Langflow/Coze/Claude/Gemini/GLM/Ollama/SiliconFlow/Kimi
  来源: GitHub Trending Weekly | [链接](https://github.com/langbot-app/LangBot)
- **thesysdev/openui** - 生成式 UI 的开放标准
  来源: GitHub Trending Weekly | [链接](https://github.com/thesysdev/openui)
- **Niko1221/Strata** - 任意消费级硬件跑大模型，Windows/Linux/Mac 一键安装，支持 Intel/AMD/Nvidia/Apple
  来源: GitHub Trending Weekly | [链接](https://github.com/Niko1221/Strata)
- **andrewyng/openworker** - 吴恩达开源的桌面工作 Agent harness SDK
  来源: GitHub Trending Weekly | [链接](https://github.com/andrewyng/openworker)
- **Infisical/infisical** - 开源平台，保护 secrets/证书/访问 + AI Agent
  来源: GitHub Trending Weekly | [链接](https://github.com/Infisical/infisical)

### 🔥 Hacker News 热门

- **[OpenAI 宣称证明 abc 猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)** - 396 分
- **QEMU is wasting your time** - 101 分，[F. Zakaria 博客](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time)
- **MediaTek AP 驱动 WPA2/WPA3 认证绕过** - 215 分
- **Home Assistant 2026.12.2 关键安全更新** - 104 分
- **TableTop-Beamer：桌游的大气投影映射** - 209 分，[链接](https://github.com/McFredward/TableTop-Beamer)
- **Claude Ultra Plan 现在仅 10x Pro 价格** - 39 分
- **OpenAI 宣称证明 Schanuel 猜想** - 32 分
- **AI 破解了俄罗斯末日电台 UVB-76** - 21 分
- **Show HN: 通过 I²C 总线修复被锁定的 IKEA 空气监视器** - 27 分，[链接](https://github.com/tuct/alpstuga-esphome)

### 📖 其他（MDN Blog 近期）

- **Introducing the MDN MCP server** - MDN 官方 MCP 服务器发布，可供 AI Agent 调用 [链接](https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/)
- **Under the hood of MDN's new frontend** - 新前端架构深入解析 [链接](https://developer.mozilla.org/en-US/blog/mdn-front-end-deep-dive/)

### ⚠️ 抓取状态

- 成功源（8/10）：React Status、JavaScript Weekly、Frontender (Medium)、JSer.info、GitHub Trending、阮一峰博客、Frontend Focus、MDN Blog
- **兜底成功**：FE News (Substack) — `fetch_feeds.js` 原始抓取报 `arr.slice is not a function`，用 `fetch_url.js` 走 `fenews.substack.com/feed` RSS 成功拉到最新 2026-12 期并进入正文总结
- **兜底失败**：Hacker News Show（`hnrss.org/show?points=50&comments=25` 报 HTTP 502）— 改用 `hnrss.org/frontpage` 替代，已纳入「Hacker News 热门」分类
- 抓取时间：2026-12-13 06:30 (Asia/Shanghai)

---
📅 抓取时间: 2026-12-13 06:30
📡 数据源: 8/10 成功（FE News 兜底成功、HN Show 502 用 frontpage 替代）
