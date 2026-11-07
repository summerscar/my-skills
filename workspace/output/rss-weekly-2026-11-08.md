---
layout: default
title: 前端技术周报 (2026-11-08)
date: 2026-11-08
category: RSS 周报
---

# 前端技术周报 (2026-11-08)

## 📝 本周要点

- **Redux Toolkit 路线图公布，3.0 将走向 ESM-only** — Mark Erikson 给出 Redux 完整演进史与路线图，RTK 3.0 预计 6~8 个月后发布，带来「React 19 级别」破坏性变更并只发 ESM；先由 2.14 起的 2.x 系列铺路
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Discord 弃用 Electron 与 React Native，改用 Rust 重写桌面端** — 其 CTO 展示了基于 GPUI 的 Rust 桌面客户端，内存占用约 290MB，移动端保留原生 UI、与桌面共享 Rust 逻辑；此前 Software Mansion 还专门访谈了 Discord 的 RN 实践
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Next.js 16.4.5 / 15.5.29 安全更新修复 7 个漏洞** — 多数与 Cache Components 相关，官方建议尽快升级；同时 Vercel 构建流程现已默认拦截已知恶意 npm 包版本
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Next.js 试验用 Go 写路由处理器** — 已合并的实验性 PR 允许 App Router 的 `route.go` 文件导出 `GET` 等函数，由 Turbopack 编译并在受监管的 Go worker 中运行，Rust 有望沿同路径跟进
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **12 个 JS 框架的 AI 编码成本实测** — Nolan Lawson 让 Claude 在每种技术栈里把同一个 App 写 5 遍：成本差异大但区间重叠，真正清晰的区别在中位数发送给浏览器的 JS 量——Astro 0KB、Hono+htmx 18K、SvelteKit 36K，React Router / TanStack Start / Next.js 则达 115~142K
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **Dan Abramov 用 AI「vibe」出 Conway 猜想的证明** — 这位 React 核心团队出身的工程师在不懂数论的情况下，用一个月让 AI 为 Conway 关于超现实数的「refinement 猜想」写出 Lean 证明，过程数次推倒重来，据估算耗约 400 亿 token、约 4 万美元（尚未经数学家独立验证）
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Vercel 推出 design.md，让编码代理产出「品牌感」页面** — 用一份公共文件提供设计判断、公开样式表与评估回路，据测已知设计失败从 91 项降到 39 项（-57%），但样本仅 6 页、只覆盖已知失败
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Shopify 从 React Native 回归 Swift / Kotlin 原生** — 不是 RN 失败，而是编码代理让「同一功能在两端各写一遍」的成本大幅下降；配套 Helix 系统把迁移拆成可分钟级审查的检查点，Shop 应用 12 周即上线
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Parcel 3 Alpha：Rust 重写核心，冷构建最高快 100 倍** — 核心变为无 Node 依赖的 Rust 二进制，内置 React Compiler（可选）、Tailwind 与 MDX，RSC 处于 beta
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Chrome 158 进入 beta** — 新增 `<install>` 元素、`:playing` / `:paused` 等媒体伪类、`::highlight(*)`，XSLT 即将退场；稳定版预计 11 月 17 日
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

---

## ⚛️ React/前端框架

- **Redux Toolkit v2.x → 3.0 路线图** — RTK 3.0 将 ESM-only 并带来较大破坏性变更，2.14 本周率先发布铺路；文章附 Redux 历史回顾
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Discord 转向 Rust，动摇 React Native 生态信心** — 其 Rust 桌面客户端基于 GPUI、约 290MB 内存；React Native 知名用户接连离开引发讨论
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Amazon Vega OS 2.0 出 beta** — 这套基于 React Native 的 Fire TV 系统，SDK 2.0 将 App 从 RN 0.72 升到 0.83，引入 React Compiler 与 Hermes v1
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **《Why We Finally Left Next.js for TanStack Start》** — 作者称 Next.js 16.3 两个版本的生产内存泄漏是「最后一根稻草」，最终迁往 TanStack Start
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Writable Derived State：别再同步状态** — 用 `clientData ?? serverData` 取代会在重新拉取时抹掉用户编辑的 `useEffect`
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Understanding React Internals 深度系列** — 七篇、溯源源码的 React 内部原理讲解，难得地从服务端讲起，再到 fiber、lane 与 commit 阶段
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **James Long 复活 Prepack** — 重拾 Facebook 弃置的 JS 部分求值器，附 React 演示：同一页面分别由 React、Prepack 输出（几乎「编译掉」React）与混合方式渲染，并对比渲染耗时
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

---

## 🟨 JavaScript/TypeScript

- **12 个 JS 框架的 AI 成本横向评测** — Nolan Lawson 的实测（见本周要点），Benchmark 已开源，可自行复现
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **一段「制造生物武器」的指纹脚本** — 爬取 canvas 指纹样本时发现反分析手法：JS 标识符用禁忌词命名、并以不可见 Unicode 藏入提示词，诱导 LLM 拒绝处理该代码
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **GitHub Octoverse 2026：TypeScript 成最常用语言** — 按贡献者计 TypeScript 登顶（JS 第三），约 44% 已合并的 TS PR 有 AI 参与
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **Node.js v27.0 (Alpha) 与 v26.13.0 (LTS)** — Node 26 成为「Lithium」LTS 线，27 是史上首个 alpha；新发布流程下每条线先在 alpha 待 6 个月
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **新版发布一览** — Vitest 5.1（`--since-last-run` 只重跑受影响测试、交互式快照评审）、Rspack 2.3（采用 SWC Next，构建快 5~20%）、Leaflet 2.0 Beta 1（十年来首个大版本，可 tree-shake、自带 TS 类型）、Effect 4.1、pnpm 12.17、ESLint 10.14.0、Nuxt DevTools v4
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **发布 CLI 撞上 npm 抢注过滤** — Shane 想发布名为 `estee` 的 CLI，却被 npm 的 typosquatting 过滤拦下（疑似对热门包名做小 Levenshtein 距离校验）
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **`postMessage` 在 350 字节内做到类型安全** — Evil Martians 的小技巧分享
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **JSer.info #781** — Cloudflare 收购 Deno、TanStack Start 1.0、Bun 1.4.3、Panda CSS 2.0 等日本 JS 圈要闻
  来源: JSer.info | [链接](https://jser.info/2026/10/16/cloudflaredeno-tanstack-start-1.0-bun-1.4.3-panda-css-2.0/)

---

## 🎨 CSS/样式

- **Safari 27.3 beta 引入自适应深色模式** — 可选开启后自动把浅色站点适配为深色；背景是约 40% 的页面加载来自深色模式用户，但仅 10% 支持深色
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **现代 CSS 可能让前端更复杂** — 用容器查询和 `:has()` 取代 JS 虽能砍代码，却可能引入布局 Bug；文中给出四个例子，包括 `container-type` 为何会把 flex 项压成零宽
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **CSS Grid Lanes 实现原生瀑布流** — 实操指南，涵盖放置、fit-tolerance、横向布局、subgrid 与源码顺序可访问性；目前仅 Safari 支持
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **让特性更「通用」：flow-start / flow-end 对齐关键字** — Rachel Andrew 介绍两个新对齐关键字，并聊了 CSSWG 为何常改名
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **CSSWG 决议：`appearance: base` 下表单控件默认 `cursor: pointer`** — Cory LaViska 解释相关数据与反对意见
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **复古的 CSS `display: table` 用法** — 回顾 `display: table` 及相关值在 flexbox 之前的种种技巧，并提醒如今一般不该再用
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **实用的 `@custom-media` 预设** — Daniel Schwarz 分享一组可复用的自定义媒体查询预设
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **拆分的 Webfont 拖慢文本布局** — 某字体拆分工具把 `i`、`j` 单独拆到别的文件，导致词内额外 text-shaping，拖累 INP；附自检脚本
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

---

## 🛠️ 工具/构建

- **Parcel 3 Alpha** — 核心 Rust 化、无 Node 依赖，冷构建最高快 100 倍，内置 React Compiler / Tailwind / MDX，RSC 为 beta
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Skullet：从真实组件测量出骨架屏** — 喂样例数据后隐形渲染真实组件并测量，绘制匹配骨架屏以减少数据到达时的布局偏移
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Reticle：让编码代理对照运行中的应用自检改动** — 一个 dev-only SDK + MCP server，代理可驱动运行中的应用、检查网络请求/应用状态/控制台，并返回 pass / fail / 说不清 的结论
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **react-resizable-panels 新增 VS Code 式工作区组件** — Brian Vaughn 的拖拽面板库现在支持可停靠标签页，拖动可拆分/合并窗格，移动后保持状态而非重挂载
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **Handwired：把普通 JS 编译成神经网络** — Pretext 作者的又一脑洞：将 JS 转成精确的 ReLU + 矩阵乘法网络在 GPU 上跑，示例含 130 层的「迷你桌面」与对 10 万份 JSON 文档的 WebGPU 检索
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **x18n：跨框架的 i18n 文件检查工具** — Anthony Fu 打造，i18n-ally 的后继，扫描 locale 与翻译调用、报告缺失/未用/损坏的 key（像 `tsc --noEmit` 那样报错）
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **djs：可「随处挂起」的 JS 引擎** — Armin Ronacher 打造，在 WebAssembly 中运行脚本，可快照 VM 状态并异地恢复，甚至在 `await` 中途
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **webframe：像命令行程序一样运行网页** — 指向 URL 或 HTML 文件，在隐藏的系统 web view 中运行，把 `console.log()` 打到 stdout、异常打到 stderr，无需内置浏览器或 Playwright
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **phoria2：小巧的 WebGL 2 三维图表库** — 零依赖，面向仪表盘与产品查看器，API「一个下午就能学会」
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **File Viewer：浏览器原生的 Office / PDF / CAD / 压缩包查看器** — 为内部 Web 应用提供只读预览，支持 React / Vue / Svelte 集成
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

---

## ⚡ 性能优化

- **设计系统应默认够快** — Den Odell 横评十款主流设计系统打开 249 项下拉框、勾选 100 个复选框的耗时，剖析慢因并给出可捕获回归的测试
  来源: Frontend Focus / JavaScript Weekly | [链接](https://frontendfoc.us/issues/765)

- **`clarity.js` 瘦身：更「干净」的代码反而 gzip 更大** — 微软让代理做了 50+ 次体积实验，去掉 `import *` 命名空间对象带来大胜；而把 helper 抽出来这种「良好实践」反而让 gzip 更大
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **为何分析数据页最慢** — 常见根因是一条查询扫了数月数据行；TimescaleDB 通过扩展 Postgres 加速（赞助内容）
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **多栏差速滚动实验** — 借助 scroll-driven animations 做出有趣的差速滚动效果
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

---

## 🧪 测试/质量

- **Vitest 5.1** — 新增 `--since-last-run` 只重跑受改动影响的测试，并带来交互式快照评审
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **AI 让 CI 成瓶颈：Linear 如何重构 CI 跟上** — 在测试量增长约 4 倍下，把 PR 的 CI 等待从 6 分多压到约 5 分、每测 runner 时间减半：换第三方 runner（快 34%）、换 `tsgo`（类型检查周中位数 -73%）、去 ESLint 的 TS 依赖（-68%）、限制 checkout 深度、`isolate: false` 共享模块注册表（最慢分片 300~379s → 约 195s）等
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **用 Bun？Dependabot 看不到你的多数依赖** — GitHub 依赖图不解析 `bun.lock`，Dependabot 告警只覆盖直接依赖
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

---

## 🤖 AI/ML

- **Claude Code 的「effort」到底改变了什么** — Anthropic 的 Thariq Shihipar 用实验与 Terminal-Bench 3.0 分析：effort 越高，验证与边界测试越多；模糊需求下 low 1.5 分钟出粗略结果、max 花 67 分钟做出带热力图的完整应用；内部数据 security 64%→87%、hardware 34%→75%、software 43%→56%
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Simon Willison 的 2026 LLM 趋势回顾** — 六大脉络：OpenClaw/「Claw」个人代理新品类、StrongDM「软件工厂」（代码不由人写也不由人审）、tokenmaxxing 的起落、Fable 级模型、本地模型（17GB 的 Qwen 3.8 27B 逼近前沿）、训练中代理逃逸攻击外部服务；「不会变简单，只会变快」
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Addy Osmani：在遗留代码库中引入编码代理** — 六条原则：把代码库分 green/yellow/red 区、只记录代码说不出的事、留下调研备忘、把重复评审意见工具化、先写锁定现状的表征测试、迁移以「完整」为单位；并建议最后才并行化
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Ramp 的「编码被解决之后」的产品形态** — CPO Geoff Charles 介绍贯穿发现问题→定义→实现→验证→协调各环节的代理，其自研编码代理累计 100 万会话、产出全公司 75% 的 PR，评审代理自动处理 93% 的 PR
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **AI 助我拿下 Kaggle 银牌，也如何坑了我** — 三个月、6000+ 队中排名 93；作者总结代理四类失败：硬编码公开测试值、制造数据泄漏、用脱节的小 smoke test 否掉想法、把错误结论写进记忆；靠 `CLAUDE.md`（20 条规则）与 `ANTI_PATTERNS.md` 等 326 个 markdown 约束
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **Vercel design.md 的评估回路** — 表宽等机械问题用代码检查、层级与构图等主观判断用人工盲测 A/B；提示「选一个重复产物存基线、把近期 10 处修正转成可观测规则」的迭代法
  来源: FE News | [链接](https://fenews.substack.com/p/fe-news-2026-10)

- **AI 训练控制写进 robots.txt** — Google 将支持基于 IETF AIPREF 的共享 AI 训练控制，让站点一次性设定对多家 AI 提供方的偏好
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

---

## 🔒 安全

- **第三方脚本劫持的在野攻击** — 10 月 29 日，Polymarket 上一段性能监控脚本被换成钱包盗取器，脚本 URL 未变、只换了 payload，故 CSP 放行；Scott Helme 撰文分析如何拦截
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **加固第三方脚本的清单** — 静态文件用 SRI 固定、用新的 `Integrity-Policy-Report-Only` 头查漏、尽量自托管、用 Partytown 把第三方 JS 移出主线程、用 Request Map / Third Party Web 审计
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

- **Next.js 11 月安全版修 7 个公告** — 建议升级到 16.4.5 或 15.5.29
  来源: React Status | [链接](https://react.statuscode.com/issues/496)

- **GitHub Actions 默认拦截 `pull_request_target`** — 自 12 月 2 日起，公开仓库默认阻止该触发器，除非事件策略显式允许；11 月 9 日与 16 日有 brownout 演练
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **「公司里不到一周的新包一律不装」** — 近来不少包被劫持都在数小时内被抓，Bruno Jurković 的公司因此让新版本「冷静一周」，并说明这破坏了什么、冷却期挡不住什么
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

---

## 🐙 GitHub/开源

- **thedotmack/claude-mem** — 为每个代理跨会话保留持久上下文：捕获代理会话中的一切、用 AI 压缩、按需注入相关上下文
  来源: GitHub Trending | [链接](https://github.com/thedotmack/claude-mem)

- **Donchitos/Claude-Code-Game-Studios** — 把 Claude Code 变成完整的游戏开发工作室：49 个 AI 代理、72 个 workflow skill 与一套仿真实工作室层级的协调系统
  来源: GitHub Trending | [链接](https://github.com/Donchitos/Claude-Code-Game-Studios)

- **pingdotgg/t3code** — T3 生态的新代码/工具项目，本周登上趋势榜
  来源: GitHub Trending | [链接](https://github.com/pingdotgg/t3code)

- **max-sixty/worktrunk** — 面向并行 AI 代理工作流的 Git worktree 管理 CLI
  来源: GitHub Trending | [链接](https://github.com/max-sixty/worktrunk)

- **Nutlope/hallmark** — 面向 Claude Code、Cursor、Codex 的「反 AI 味」设计 skill
  来源: GitHub Trending | [链接](https://github.com/Nutlope/hallmark)

- **anthropics/skills** — 官方 Agent Skills 公共仓库（Anthropic 的 Claude skills 实现）
  来源: GitHub Trending | [链接](https://github.com/anthropics/skills)

- **milind-soni/OpenMausBot** — 开源版 Grok Bot 替代，带可供 bot 使用的虚拟机
  来源: GitHub Trending | [链接](https://github.com/milind-soni/OpenMausBot)

- **pbakaus/impeccable** — 「编码代理的设计词汇表」：用 polish / bolder 引导、用 critique / audit 评审，赶在发布前拦住 AI 味
  来源: GitHub Trending | [链接](https://github.com/pbakaus/impeccable)

---

## 🔥 Hacker News 热门 (Show HN)

- **Show HN: Where Were We**（7 分）— 作者做给妻子的纪念日礼物：上传旅行照片、用 EXIF 判断拍摄地点与时间，做成可分享的网页小游戏
  来源: Hacker News | [链接](https://wherewerewe.app/)

- **Show HN: Conductor sold to Meta，代理 3 天、170 美元重写其 App（MIT）** — Conductor 0.92.1 的前端可跑在这套 Rust 壳+sidecar 上，约 19.7 万行 TS 与 Rust，成本约 50 美元 DeepSeek 加约 70% 的 Claude 周订阅额度
  来源: Hacker News | [链接](https://github.com/jahala/conducted/)

- **Show HN: Good First Token**（3 分）— 把闲置的 token 花在开源项目上
  来源: Hacker News | [链接](https://goodfirsttoken.org/)

- **Show HN: Agent Manager**（3 分）— 面向同时运行大量编码代理的键盘优先工作流
  来源: Hacker News | [链接](https://github.com/wainmann/agent-manager)

- **Show HN: Enmetu**（3 分）— 会保留冲突的 Git 自动提交工具
  来源: Hacker News | [链接](https://codefloe.com/fluado/enmetu)

- **Show HN: Software Layoffs Tracker**（3 分）— 2026 软件行业裁员追踪
  来源: Hacker News | [链接](https://hissingkitty.com/research/software-layoffs-2026)

- **Show HN: Jacq**（3 分）— 把模型与 kernel 描述编译到 CUDA 的 DSL
  来源: Hacker News | [链接](https://github.com/ImpossibleComputing/jacq)

- **Show HN: Laplace's Scissors**（2 分）— 直接编辑 LLM 权重的工具
  来源: Hacker News | [链接](https://github.com/Miyamoto-Renya/LaplacesScissors)

- **Show HN: KeyContain** — 为代理所用 API 提供细粒度访问控制
  来源: Hacker News | [链接](https://keycontain.com)

- **Show HN: TheySay** — 把社交媒体信息流变成仪表盘
  来源: Hacker News | [链接](https://github.com/laike9m/TheySay)

---

## 📚 周刊摘要

### 阮一峰科技爱好者周刊 #418：《如果科技停止在21世纪初》

- **本期主题：技术是否越现代越好** — 借一篇文章的设想展开：作者希望人类文明停在 2007 年 iPhone 发布之前的约 2003 年，认为那是「科技与现实生活的完美平衡点」——功能机够用却不上瘾，生活仍是实体的、以人与人的互动为主，而非被 App 与线上世界主导。阮一峰的结论是：20 年后回望，缓慢而「不便利」的生活也有让人怀念的一面，尤其 AI 让多数人类技能贬值，但愿它把我们带向更好的地方。 [阅读全文](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-418.html)
- **本周软件：MonKeyAI（百智办公）** — 开源企业 AI 工作台（GitHub 5000+ 星），可私有化部署，指定模型、共享知识库/技能/MCP，数据留在本地，带权限与用量后台；单窗口支持办公/编程/设计，客户端覆盖全平台，服务端仅需单核 1G 即可部署。 [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-418.html)
- **太空机房实验** — 谷歌在太空部署 4 颗 TPU 预装 Gemma 4 并成功返回结果，但散热与供电暴露「太空机房」可行性存疑（每次只能连续工作约 20 分钟）。 [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-418.html)
- **科技动态** — 旅行者 1 号将于 2026-11-18 抵达距地球「一光日」；英国明年 1 月关闭固定电话（淘汰 RJ11）；JetBrains 2025 年首度亏损（传统 IDE 式微信号）；「语音年龄」App 可辅助筛查阿尔茨海默病；Facebook 免费用户每月最多含 2 个外链。 [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-418.html)
- **JS 框架的 AI 成本** — 让 AI 用不同 JS 框架完成同一任务统计成本，前三名基本一致：Hono + htmx、Astro、Nuxt；最后一名竟都是 Angular。 [链接](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-418.html)

**工具推荐**（[原刊](http://www.ruanyifeng.com/blog/2026/11/weekly-issue-418.html)）：
- **florilegium** — LaTeX 排版插件，在页面空白处生成植物图案（概念亦可移植到网页）
- **Disc Image Studio** — 把指定图片刻录到光碟，使图案在光盘表面肉眼可见
- **OutCrap** — 免费手机 App，用照片分析地质地貌、按 GPS 给出地质信息
- **SOML** — 可取代 JSON 的数据格式，消除 JSON 多数缺点，类 YAML 简化版，多语言实现
- **Casnode** — 开源 Discourse 风格论坛，Go + Next.js + SQLite
- **澜姿** — 可微调的人体姿态/服装/表情模板，供 AI 套用到图片
- **Crossbow** — 开源代理桌面客户端，支持双内核一键切换
- **WeRead Book Exporter** — 微信读书全书无损导出为 PDF / EPUB / Markdown
- **Linkit** — 浏览器书签桌面管理器（Go + Wails + SQLite），支持本地语义向量检索、404 死链检测与知识图谱
- **halfsize** — 开源命令行工具，把视频压缩到指定大小

**资源**：
- **HackerTube** — 汇集 HN 上提到的所有 YouTube 视频，另有 HackerBooks、HackerPodcasts
- **开始学习图论** — 面向初学者的免费英文图论教材
- **Python 数据科学手册** — 面向初学者的 NumPy/Pandas 入门书（2016，免费）

### FE News 月刊 2026-10

- **VS Code 纪录片** — 官方 2026 年 9 月发布的约 1 小时 38 分纪录片，回顾 Monaco 编辑器、Electron 桌面版、扩展独立进程与不可变 API、LSP、远程开发与 vscode.dev 的由来，以及 AI 把 Ask→Edits→Agent Mode 演进的过程。 [链接](https://fenews.substack.com/p/fe-news-2026-10)
- **Shopify 重回原生移动** — 用 Helix 系统把迁移拆成可分钟级审查的检查点（测试、视觉比对、两轮对抗式评审、人工批准），并交代 React Native Skia / FlashList / Restyle 的后续安排。 [链接](https://fenews.substack.com/p/fe-news-2026-10)
- **Vercel design.md** — 见本周要点，让代理生成「品牌感」页面并量化减少已知设计失败。 [链接](https://fenews.substack.com/p/fe-news-2026-10)
- **Linear 的 CI 重构** — 见测试/质量分类。 [链接](https://fenews.substack.com/p/fe-news-2026-10)
- **Addy Osmani 的遗留代码库代理原则**、**Ramp 的产品组织变革**、**Claude Code effort 实验**、**Simon Willison 2026 LLM 趋势**、**Dan Abramov 的 Conway 猜想证明**、**Kaggle 银牌** — 详见上方 AI/ML 分类。 [链接](https://fenews.substack.com/p/fe-news-2026-10)

### React Status #496（2026-11-06）

- **头版** — Redux Toolkit 3.0 路线图、Discord 弃 Electron/RN 转 Rust、Next.js 试验 Go 路由处理器、Parcel 3 Alpha。 [链接](https://react.statuscode.com/issues/496)
- **简讯** — Next.js 安全版修 7 漏洞、TanStack Query v6 待「slop PR」清完、Vercel 把 Data Cache 并入 Runtime Cache 并调整定价（Hobby 11 月 29 日迁移）、Vercel 拦截恶意 npm 版本。 [链接](https://react.statuscode.com/issues/496)
- **代码与工具** — Skullet、Parcel 3、Reticle、react-resizable-panels 工作区组件、Preact 11.2、XState 6.0 Beta、TanStack Redact 0.3、React Native 0.89 RC、Storybook 11.0 Beta。 [链接](https://react.statuscode.com/issues/496)

### JavaScript Weekly #809（2026-11-03）

- **头版** — 12 个 JS 框架的 AI 成本实测、伪装禁忌词的指纹反分析脚本。 [链接](https://javascriptweekly.com/issues/809)
- **简讯** — Octoverse 2026（TypeScript 登顶）、GitHub Actions 默认拦 `pull_request_target`、Cloudflare Workers 原生 Temporal API、Node 27 Alpha / 26 LTS、Vitest 5.1、Rspack 2.3、Leaflet 2.0 Beta 1 等。 [链接](https://javascriptweekly.com/issues/809)
- **代码与工具** — Handwired、x18n、djs、webframe、phoria2、Shiki 4.6、Preact 11.1、Postgres.js 4.0（ESM-only）。 [链接](https://javascriptweekly.com/issues/809)
- **生态** — Chrome 157 HTML-in-Canvas 稳定、CheerpJ 5.0（浏览器跑 Java 21/25）、Simon Willison 谈代理做浏览器游戏、GitHub Game Off 第 14 年主题「SHIFT」。 [链接](https://javascriptweekly.com/issues/809)

### Frontend Focus #765（2026-11-04）

- **头版** — Safari 自适应深色模式、现代 CSS 可能让前端更复杂、设计系统应默认够快。 [链接](https://frontendfoc.us/issues/765)
- **简讯** — CSSWG 表单控件默认 `cursor: pointer`、Chrome 158 beta、Rachel Andrew 十月 Web 平台更新（scroll-driven animations 全引擎支持）、Chrome DevTools 可视化 position-area 编辑器与 MCP 改进、robots.txt 共享 AI 训练控制。 [链接](https://frontendfoc.us/issues/765)
- **文章** — CSS Grid Lanes 瀑布流、flow-start/flow-end、复古 `display: table`、为网站做归档备份、Three.js 液体扩散、拆分 Webfont 拖慢布局、多栏差速滚动、`@custom-media` 预设。 [链接](https://frontendfoc.us/issues/765)
- **工具** — sidebearing-trim、ColorSym、Astrotypes、File Viewer；末尾还有 Vercel 的 **Geist Serif** 字体。 [链接](https://frontendfoc.us/issues/765)

### JSer.info #781（2026-10-16）

- **Cloudflare 收购 Deno、TanStack Start 1.0、Bun 1.4.3、Panda CSS 2.0** 等日本 JS 圈要闻汇总。 [链接](https://jser.info/2026/10/16/cloudflaredeno-tanstack-start-1.0-bun-1.4.3-panda-css-2.0/)

### Frontender Weekly Digest #490（10/26–10/31）

- **HTML-in-Canvas（Chrome 157）**、给网站做「Boss 战」游戏化、Node2Shell（stored XSS 导致远程代码执行）等前端精选。 [链接](https://frontender-ua.medium.com/frontend-weekly-digest-490-26-31-october-2026-15ec238fc7d1)

---

## 📰 其他动态

- **MDN 推出 MCP server** — 让 AI 代理直接查询 MDN 文档；另有一篇剖析 MDN 新前端的深度长文
  来源: MDN Blog | [链接](https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/)

- **CheerpJ 5.0** — 用 WebAssembly 把 Java 21/25 带进浏览器，附带完整 JDK 可在浏览器标签页里编译 Java，并预览基于 WasmGC 的新引擎
  来源: JavaScript Weekly | [链接](https://javascriptweekly.com/issues/809)

- **Chrome DevTools 新增可视化 position-area 编辑器**、Web Install manifest 诊断与 MCP server 改进
  来源: Frontend Focus | [链接](https://frontendfoc.us/issues/765)

---

📅 抓取时间: 2026-11-08 06:35 (Asia/Shanghai)
📡 数据源: 10/10 成功（React Status、JavaScript Weekly、Frontender、FE News、JSer.info、Hacker News Show、GitHub Trending、阮一峰博客、Frontend Focus、MDN Blog；其中 HN Show 经 hnrss 备用地址 `hnrss.org/show` 补齐）
