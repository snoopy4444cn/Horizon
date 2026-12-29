---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布，引入抗量子密码学初始支持并修复大量漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux man-pages 项目因资金匮乏停止维护](#item-tech-news-2) ⭐️ 9.0/10
3. [Ansible 官方注册表 Ansible Galaxy 遭遇严重安全漏洞](#item-tech-news-3) ⭐️ 9.0/10
4. [中国首部人工智能法草案提请全国人大常委会审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 存在严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenAI 宣布可在 iPhone 上直接构建并预览 iOS 应用](#item-tech-news-6) ⭐️ 8.0/10
7. [摩尔线程发布夸娥 3.0 十万卡智算集群支持超大规模 AI 训练](#item-tech-news-7) ⭐️ 8.0/10
8. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vime v0.4.0 提升跨硬件强化学习训练性能与可靠性](#item-tech-blog-1) ⭐️ 9.0/10
2. [vLLM-Omni 对开源最大 MoE 扩散模型 MAGI-2 的首日支持](#item-tech-blog-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布，引入抗量子密码学初始支持并修复大量漏洞](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已正式发布，在版本 10.6 发布后的短短 2.5 个月内包含了大量漏洞修复与安全更新，提交的代码量甚至超过了 2025 年全年的总和。此外，该版本标志着 OpenSSH 项目针对经典密码学（特别是有限域密码学以及 256 位素数字段上的椭圆曲线密码学）日益增长的不确定性，迈出了应对抗量子密码学威胁的第一步。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是一款广泛使用的安全外壳协议实现，长期以来负责提供安全的远程登录、命令执行以及网络流量加密传输功能。随着量子计算技术的潜在发展，传统基于有限域和椭圆曲线的经典密码学方案正面临来自未来量子计算机的破解威胁，促使密码学界和各大项目开始向抗量子密码学转型。

**「社区讨论」** 社区讨论主要集中在 OpenSSH 应对量子威胁的转型上，部分用户对该版本集成抗量子密码学表示欢迎，并探讨了弃用传输层压缩、减少传统密码学兼容带来的攻击面等架构优化问题。

**标签**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#networking`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages 项目因资金匮乏停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

由于缺乏可持续的资金支持，Linux man-pages 项目已宣布停止维护。维护者亚历杭德罗·科洛马（Alejandro Colomar）表示，由于赞助资金中断且无法继续维持经济开销，这项基础文档工作已被迫暂时且无限期搁置。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目长期依赖于个人在业余时间或有限的赞助下进行维护。维护者此前曾多次因缺乏企业资助而面临不可持续的经济压力，最终导致维护工作难以为继。

**「影响」** 随着该核心项目的停摆，广大开发者和系统管理员将失去官方权威的系统调用与核心工具文档更新来源，未来排查内核及底层接口行为的难度可能增加。

**「社区讨论」** 社区成员对这一消息表示痛惜，并回顾了迈克尔·克里斯克（Michael Kerrisk）及后续维护者长期以来的卓越贡献。同时，部分评论者讨论了文档工程在当前行业环境下面临的挑战，并对大模型在技术文档编写中的实际效用展开了争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/989215/">Man pages maintenance suspended - lwn.net</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Open Source`, `#Documentation`, `#Operating Systems`

---

<a id="item-tech-news-3"></a>
### [Ansible 官方注册表 Ansible Galaxy 遭遇严重安全漏洞](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible 官方注册表 Ansible Galaxy 遭遇重大安全入侵，自 12 月 7 日起下载过集合的用户受到影响。该事件构成了供应链安全风险，促使相关组织和系统管理员必须立即对下载的集合和角色进行完整性验证。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是一个用于分享 Ansible 自动化内容和集合的官方社区免费平台。Lava 最近披露了针对该注册表的零日漏洞利用事件，导致 Ansible 社区领导层启动了事故响应程序并对该安全事件展开调查。

**「社区讨论」** 评论者指出了软件包管理器仓库当前面临的高安全风险，并建议用户在假期期间审查系统上安装的集合路径与来源，同时在 Ansible 论坛上交流了相关排查方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#ansible`, `#supply-chain`, `#devops`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请全国人大常委会审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。该草案共 6 章 81 条，从发展、治理、国际合作等方面作出规定，并要求建立覆盖全生命周期的安全风险防治体系、分级分类治理机制与动态适应的监管体系，同时明确了违反安全义务的法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 随着人工智能技术的快速演进和广泛应用，相关安全风险、治理挑战及行业规范需求日益凸显，各主要国家和地区正加速推进针对人工智能领域的专门立法与监管框架建设。

**「影响」** 相关企业和开发者在从事人工智能研发与行业应用时，将面临更加系统化、分级分类的合规要求及全生命周期的安全风险防治约束。

**标签**: `#Artificial Intelligence`, `#AI Regulation`, `#Policy & Law`, `#China Technology`

---

<a id="item-tech-news-5"></a>
### [Cacti 存在严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

网络监控工具 Cacti 被披露存在一个 CVSS 评分高达 9.8 的严重漏洞（跟踪编号为 GHSA-qpc4-4j9q-wc9g），影响 1.2.0 至 1.2.31 版本。在 nginx 未先检查文件是否存在即直接将请求交由 PHP-FPM 处理的特定配置下，攻击者无需登录即可创建永久管理员账户。目前官方尚未发布修复版本，但公开的概念验证代码已出现，研究人员已验证可通过限制访问、增加文件检查或设置 cgi.fix\_pathinfo=0 来阻止该攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款广泛使用的开源网络监控和图形化管理工具，通常与 Web 服务器（如 nginx）和 PHP-FPM 配合运行。当 Web 服务器的路由配置未能正确拦截不存在的静态文件并直接转发给 PHP 解释器时，常会导致路径解析或访问控制绕过漏洞。

**「影响」** 使用受影响 Cacti 版本且 nginx 配置存在缺陷的组织面临遭受未授权提权攻击的风险，攻击者可借此完全控制监控系统。管理员应立即审查现有账户和 SNMP 字符串，并采取修改 nginx 路由规则或调整 PHP 配置等临时缓解措施。

**标签**: `#security`, `#vulnerabilities`, `#cacti`, `#nginx`, `#web-servers`

---

<a id="item-tech-news-6"></a>
### [OpenAI 宣布可在 iPhone 上直接构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI Developers 于 12 月 28 日宣布，用户现可在 iPhone 上通过 Codex Cloud 直接构建并预览 iOS 应用，全程无需配置 Xcode。用户只需在端侧描述应用需求，即可在对话旁查看实时预览并进行迭代，演示显示模型可直接修改代码并新增应用功能。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 长期以来，开发和预览 iOS 应用通常高度依赖苹果官方的 Xcode 开发环境以及 macOS 桌面设备。Codex Cloud 则是 OpenAI 推出的云端开发辅助或代码生成相关能力，旨在简化软件开发流程。

**「影响」** 该功能允许开发者直接在移动端进行 iOS 应用的构思、修改与实时预览，降低了移动端应用开发的初始配置门槛和设备限制。

**标签**: `#Artificial Intelligence`, `#Software Engineering`, `#Mobile Development`, `#Developer Tools`

---

<a id="item-tech-news-7"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群支持超大规模 AI 训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

12 月 29 日，摩尔线程在 Musa 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群。官方称该集群支持 10 万亿参数以上 AI 训练，具备 240 EFLOPS 的 AI 算力、25PB 系统内存及 350PB 存储，采用单体液冷超节点设计，运行稳定性在 95% 以上，系统功率达 185MW。同时，该公司还发布了包含 KUAE Insight 训练诊断工具与 SimuMax 性能仿真工具在内的 AI 训练套件。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 随着大语言模型及多模态 AI 向万亿甚至更高参数规模发展，单机算力已无法满足需求，构建超大规模智算集群成为主流技术路线。此前，国内硬件厂商正逐步推进更大规模的国产算力集群建设与软硬件协同优化。

**「影响」** 该十万卡集群的发布为国内超大规模 AI 模型训练提供了新的硬件基础设施选择，其配套的训练套件有助于开发者在国产算力平台上进行模型性能调优与强化学习开发。

**标签**: `#artificial intelligence`, `#hardware`, `#compute cluster`, `#machine learning`, `#china tech`

---

<a id="item-tech-news-8"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树于 12 月 28 日在 X 宣布，已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，相关代码已托管至 GitHub。其中视觉遥操作功能通过摄像头捕捉手部骨架，可实时映射到 22 自由度的机器手上，官方称设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头等操作。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 机器人灵巧手通常具有较高的自由度，传统控制依赖复杂的传感器或特定设备，而基于视觉的遥操作旨在降低硬件门槛并提升交互的实时性。

**「影响」** 研究人员和开发者可以直接获取相关开源代码，利用普通摄像头实现低延迟的 22 自由度机器手远程控制与灵巧操作训练。

**标签**: `#robotics`, `#open source`, `#artificial intelligence`, `#hardware`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vime v0.4.0 提升跨硬件强化学习训练性能与可靠性](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大规模强化学习（RL）训练中，随着模型和集群规模的扩展， rollout 调度瓶颈、频繁的全量权重同步开销以及训练与推理阶段的策略漂移，常常严重制约端到端的训练效率与稳定性。

**「方案」** vime v0.4.0 引入了分布式全异步 rollout，通过全局调度器与 vLLM 的 PipelineRL 机制在权重更新期间保持 KV 缓存复用，显著降低了 rollout 时间并提升了吞吐量。为了消除 disaggregated 部署中的权重同步瓶颈，该版本利用稀疏增量同步（Sparse Delta Weight Synchronization），在保存初始快照后仅传输发生变化的权重及其索引，大幅缩减了有效数据传输量与同步时间。此外，vime 支持在 NVIDIA CUDA 和 Ascend NPU 上对 EAGLE3 与 DSpark 等外部草稿模型进行在线训练，使其能够随 RL 策略演进而自适应更新，从而在维持较高接受率的同时带来显著的 rollout 加速。在可靠性方面，vime 推出了 Weight Checker、Trace Replay 等诊断工具来解决训练与 rollout 的一致性问题，并原生扩展了对 Ascend NPU 的支持以及 AMD ROCm 增强。

**「启示」** vime v0.4.0 通过全异步流水线、稀疏权重同步与在线草稿模型训练的有机结合，展示了如何通过软硬件协同优化突破大规模强化学习训练的性能瓶颈。

**标签**: `#reinforcement learning`, `#distributed systems`, `#model training`, `#speculative decoding`, `#hardware acceleration`

---

<a id="item-tech-blog-2"></a>
### [vLLM-Omni 对开源最大 MoE 扩散模型 MAGI-2 的首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 推出了对 Sand.ai 482B 参数的 MAGI-2 视频-音频联合扩散模型的首日支持。由于该模型包含海量的混合专家（MoE）参数和长序列注意力开销，在现代硬件上高效部署面临着严峻的显存占用与通信挑战。

**「方案」** 为了实现高效推理，作者介绍了一系列底层优化与并行策略。模型采用多头潜在混合专家（MHL MoE）架构，通过 8 路 Ulysses 并行切分路由头，并利用 All-to-All 通信在激活前后的专家选择中保持极小的传输有效载荷。在显存优化方面，通过 FlashInfer 将 routed 专家从 BF16 切换至低精度的 MXFP8 和 NVFP4，在 B300 硬件上将峰值 GPU 显存大幅削减（NVFP4 下降至 89.41 GiB），同时生成时间基本保持不变。此外，针对庞大的注意力计算，文章探讨了 Sol-Attn 与 MindIE-SD 等稀疏注意力机制，通过对视频 token 进行分块估算来加速计算，并配合分布式层级卸载（DLO）和融合算子来平衡显存占用与吞吐性能。

**「启示」** 该文章表明，通过结合专家量化、高效通信和稀疏注意力等组合策略，可以在资源受限的硬件集群上成功运行超大规模的多模态扩散模型。这为未来高性能分布式 AI 系统的工程落地提供了切实可行的参考架构。

**标签**: `#Diffusion Models`, `#Mixture of Experts`, `#vLLM`, `#Model Quantization`, `#Distributed Systems`

---
{% endraw %}
