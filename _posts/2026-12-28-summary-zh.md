---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 发布 7.4 版本进展报告](#item-tech-news-1) ⭐️ 8.0/10
2. [SK 海力士提前量产 HBM4E 八层 32GB 版本](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-3) ⭐️ 8.0/10
4. [特朗普不签署但也不否决，2026 年出口管制现代化法案将于 1 月 1 日成法](#item-tech-news-4) ⭐️ 8.0/10
5. [JSON Huang：在 GPU 上解析 JSON 的算法](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 发布 7.4 版本进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 版本进展报告，详细介绍了在 Apple Silicon 硬件上运行 Linux 的最新技术突破与硬件逆向工程成果。报告深入探讨了触觉引擎（Taptic Engine）的运作原理以及音频采样率等底层硬件集成细节。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景介绍」** Asahi Linux 是一个致力于将 Linux 操作系统完整移植到搭载 Apple Silicon 芯片的 Mac 计算机上的开源项目。由于苹果硬件缺乏公开文档，该项目长期依赖于大量的底层硬件逆向工程来逐步实现各个硬件组件的驱动支持。

**「影响与兼容性」** 对于希望在 Apple Silicon 设备上使用 Linux 的开发者和系统工程师而言，该进展报告提供了宝贵的技术细节和硬件适配状态。部分用户表示，尽管项目取得了巨大进展，但仍有特定硬件功能（如 Touch ID）等待完善，这会影响他们日常主力机的升级选择。

**「社区讨论」** 评论区用户普遍赞赏该项目更新中详尽的逆向工程技术解析，尤其是关于触觉引擎和音频采样率的深入探讨。同时也有用户指出，尽管技术令人印象深刻，但仍会等待 Touch ID 等功能完全支持后再考虑作为日常主力系统使用。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Operating Systems`, `#Reverse Engineering`, `#Hardware`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E 八层 32GB 版本](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产由 8 颗 32 Gb 裸片垂直堆叠的八层 32 GB 版本。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。此前该公司已于 6 月开始提供 12 层 48 GB 版本的送样。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）是面向人工智能高并发、大吞吐计算需求的高性能垂直堆叠 DRAM 技术。随着各大半导体厂商在 AI 硬件领域的竞争加剧，HBM 的迭代速度和量产进度直接影响下一代 AI 算力芯片的性能与功耗表现。

**「影响」** 提前量产 HBM4E 的八层 32 GB 版本为高性能 AI 系统提供了更高带宽与更低能耗的内存硬件选择，同时加剧了与三星等竞争对手在下一代存储市场上的竞争。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Memory`, `#Semiconductors`

---

<a id="item-tech-news-3"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 宣布其内部 AI 系统已证明千禧年大奖难题之一——伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式。相关结果已发布在 GitHub 上，距离其 12 月 19 日提出较弱形式的证明仅隔 6 天。该模型在此过程中生成了两个新数学理论，其中一个独自横跨 4 篇配套长文，但这两份证明目前仍需独立同行审查和验证。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想是数学界的七大千禧年大奖难题之一，主要涉及椭圆曲线与有理数解的关系。此前，该 AI 模型于 12 月 19 日曾被报道提出了该猜想较弱形式的证明。

**「影响」** 如果该证明经独立同行审议确认无误，将宣告这一数学界数十年的重大难题被攻克，并可能大幅推动 AI 在高阶数学自主研究和复杂理论创新方面的应用。

**标签**: `#artificial intelligence`, `#mathematics`, `#openai`, `#research`

---

<a id="item-tech-news-4"></a>
### [特朗普不签署但也不否决，2026 年出口管制现代化法案将于 1 月 1 日成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示将拒绝签署《2026 年出口管制现代化法案》，但决定不予否决，该法案将于 2027 年 1 月 1 日自动生效并成法。新法案将此前主要依赖商务部行政规则的对华芯片限制升级为联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并压缩了未来行政部门放松管制的空间。法案推行全链条封锁，涵盖强制要求受管制芯片配备位置验证的安全机制、在 60 天内对远程访问美制 AI 算力实施许可证管理、以及限制晶圆代工厂产能挪用等措施。此外，该法案还将管制延伸至荷兰 ASML 和日本东京威力科创等盟友的半导体制造设备及维护服务，首次将防范“模型蒸馏”等 AI 软件算法攻击纳入国家安全打击范围，并将单次违规民事罚款上限大幅提升至 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华半导体及相关技术的出口限制主要依靠商务部制定的行政规章进行管理，总统和行政部门在设定芯片性能门槛及调整许可规则时拥有较大的自由裁量权。

**「影响」** 相关企业必须遵守自 2027 年 1 月 1 日起正式生效的联邦法律级限制，在硬件出口、海外代工产能分配、远程算力租赁、设备维护服务以及盟友政策协同上面临更严格的合规审计与大幅提高的违规罚款风险。

**标签**: `#semiconductors`, `#artificial intelligence`, `#export controls`, `#hardware`, `#geopolitics`

---

<a id="item-tech-news-5"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者发布了一篇关于名为“JSON Huang”的 GPU JSON 解析算法的技术深度解析与实现。该项目结合了并行计算中的前缀和（prefix sum）以及状态机的单子（monads）应用，旨在通过图形分析工具优化吞吐量与能效。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统的 JSON 解析主要依赖 CPU 端的 SIMD 向量化指令（如 simdjson 等库），而 GPU 并行解析则需要解决大规模并行扫描和数据传输开销等复杂挑战。

**「社区讨论」** 社区讨论指出，GPU 解析方法在处理小文件时由于开销问题可能无法获益，其性能优势更多取决于大文件和批量数据的阈值。同时，有评论者将其与现有的 cuJSON 等 GPU 解析研究进行了对比。

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance optimization`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

中国国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月中国规模以上工业企业利润同比增长 14.8%，利润总额达到 7.45 万亿元人民币。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局表示，人工智能相关设备的持续需求带动了电子设备制造商等行业的利润增长，其中电子设备制造业利润同比激增 103.1%。

**标签**: `#Industrial Profits`, `#Macroeconomics`, `#Electronic Equipment`, `#Artificial Intelligence`, `#National Bureau of Statistics`

---
{% endraw %}
