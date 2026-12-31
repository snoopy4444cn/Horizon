---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [美国五机构呼吁加速后量子密码迁移，NIST 公布具体禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [独立浏览器引擎 Ladybird 现已推出 Windows 阿尔法版本](#item-tech-news-2) ⭐️ 8.0/10
3. [汽车 L2 辅助驾驶首个强制性国标 2027 年起实施](#item-tech-news-3) ⭐️ 8.0/10
4. [USB-C 的标准混乱、兼容性问题与排查工具](#item-tech-news-4) ⭐️ 7.0/10
5. [大语言模型工作原理的直观可视化指南](#item-tech-news-5) ⭐️ 7.0/10
6. [终端模拟器指纹识别与转义序列安全分析](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-7) ⭐️ 7.0/10
8. [小米发布 Xiaomi-Robotics-2 具身模型并实现工厂连续作业](#item-tech-news-8) ⭐️ 7.0/10
9. [GitHub 开源工具 nv-uefi-unlocker 实现 RTX 40 系显卡免费开核](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示未来或将进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [淘宝闪购与美团因违规各被罚款 200 万元](#item-finance-news-3) ⭐️ 7.0/10
4. [工信部与市场监管总局赴车企督导优化账期](#item-finance-news-4) ⭐️ 7.0/10
5. [三星据报向苹果提出移动内存涨价](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国五机构呼吁加速后量子密码迁移，NIST 公布具体禁用期限](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国五家政府机构于 12 月 30 日发布联合声明，敦促加速向后量子密码过渡。同日，美国国家标准与技术研究院（NIST）更新了密码算法转换指南：小于 384 位的椭圆曲线算法现已被弃用，并将于 2027 年 12 月 31 日之后正式禁用。此外，指南指出 DSA、部分 Diffie-Hellman 组及配对密码等属于最脆弱算法需立即缓解，而 RSA 及 P-384 等较大曲线的椭圆曲线算法计划于 2028 年底弃用，并在 2032 年底前全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 随着量子计算技术的潜在发展，传统公钥密码算法（如 RSA 和传统椭圆曲线密码）面临着被量子算法破解的风险，因此迁移至抗量子攻击的后量子密码体制已成为全球网络安全基础设施演进的重点方向。

**「社区讨论」** 评论区讨论了此次更新中更具进取心的时间表与具体算法分类。部分网友认为针对中短期（如 2027/2028 年）的禁用期限设定较为激进而引人关注，也有人对如何选择日常使用的 SSH 密钥和 JWT 算法表示困惑。

**标签**: `#cryptography`, `#security`, `#post-quantum`, `#nist`, `#compliance`

---

<a id="item-tech-news-2"></a>
### [独立浏览器引擎 Ladybird 现已推出 Windows 阿尔法版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立浏览器引擎 Ladybird 现已推出适用于 Windows 的阿尔法（Alpha）版本。该项目采用从零开始构建的独立浏览器引擎，并在开源许可下由非营利组织推进开发。此次发布标志着该独立引擎进一步拓展了对主流桌面操作系统的支持。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个开源的独立网页浏览器项目，采用 BSD 2-Clause 许可证，由专注于该浏览器开发的非营利组织 Ladybird 浏览器倡议组织（Ladybird Browser Initiative）负责维护。

**「影响」** Windows 用户的可用平台增加了一个全新的非 Chromium 内核选择，为开发者和测试人员提供了在 Windows 环境下评估该独立引擎性能与兼容性的机会。

**「社区讨论」** 社区讨论主要集中在内存占用、资源释放速度以及运行时的隐私表现上。部分用户测试了其在打开多个复杂网站后的内存回落表现，并对其未在启动时立即发送出站请求的隐私设计表示赞赏，同时也指出部分高性能渲染场景与主流商业浏览器相比仍有优化空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#browsers`, `#software engineering`, `#open source`, `#windows`

---

<a id="item-tech-news-3"></a>
### [汽车 L2 辅助驾驶首个强制性国标 2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

市场监管总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将于 2027 年 1 月 1 日起正式实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，标准将系统按功能划分为基础单车道、基础多车道、领航驾驶辅助三类。同时，该标准对驾驶员状态检测与人机交互作出了明确规定，并将施工区域识别、环岛通行等国内典型道路场景纳入试验场景，并对数据记录提出了具体要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 此前，我国汽车 L2 级辅助驾驶系统多遵循推荐性标准或企业自律标准，在责任边界、功能分类及特定复杂场景的测试规范上缺乏统一的强制性约束。随着智能网联汽车的快速普及，出台统一的强制性国家标准成为规范行业安全、明确人机责任的关键举措。

**「影响」** 相关汽车制造商和智驾系统供应商必须在 2027 年 1 月 1 日新标准实施前完成产品合规改造，以满足三类功能划分、驾驶员状态监测及典型国内道路场景的测试要求。

**标签**: `#autonomous driving`, `#regulation`, `#automotive`, `#artificial intelligence`, `#safety standards`

---

<a id="item-tech-news-4"></a>
### [USB-C 的标准混乱、兼容性问题与排查工具](https://chuck.is/usb-c/) ⭐️ 7.0/10

技术文章探讨了 USB-C 线缆及功率传输（PD）标准在实际使用中的复杂性与隐藏故障模式。虽然它实现了硬件接口的统一，但非标线缆、缺失的下拉电阻以及静默失败常常导致充电或连接异常。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 整合了数据传输、视频输出和高功率供电，但其复杂的规范和多样化的线缆协议使得硬件兼容性和电气特性极难仅从外观上进行判断。

**「社区讨论」** 评论者指出，USB-C 将物理接口不兼容的问题转化为了难以排查的静默故障，许多廉价设备因缺少符合规范的电阻而无法使用标准 PD 充电器。同时，社区成员分享了如用于 macOS 的 whatcable 和用于 Linux 的 usbeehive 等开源工具，以帮助用户检测 USB 线缆的具体性能与能力。

**标签**: `#hardware`, `#computer systems`, `#usb-c`, `#hardware standards`

---

<a id="item-tech-news-5"></a>
### [大语言模型工作原理的直观可视化指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang 发布了一份名为《大语言模型如何工作：直观与可视化指南》的教程，通过图文并茂的方式向读者解释大语言模型的内部运作机制。该指南因其独特的教学编排获得了读者的广泛关注与积极讨论。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 长期以来，解释大语言模型（LLM）底层原理的资料多以纯文本、学术论文或复杂的数学公式为主，对于非技术背景的读者而言理解门槛较高。

**「社区讨论」**  Hacker News 社区读者对该教程的形式给予了高度评价，称赞其排版精美；但也有评论认为其解释偏向基础，并探讨了关于重复指令在现代推理模型中的有效性以及工具调用的相关话题。

**标签**: `#artificial intelligence`, `#machine learning`, `#llms`, `#education`

---

<a id="item-tech-news-6"></a>
### [终端模拟器指纹识别与转义序列安全分析](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

该视频演讲与技术讨论探讨了如何通过精心构造的 ANSI 转义序列对终端模拟器进行指纹识别。讨论分析了终端在接收数千字节特制转义序列时所泄露的软件特征和状态信息。这种指纹识别向量展示了命令行环境中的潜在隐私风险。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过响应特定的控制序列（如光标位置报告或颜色查询）来与宿主程序交互。这些自动化响应和兼容性实现往往带有独特的软件行为特征，从而为客户端状态的远程探测提供了技术基础。

**「社区讨论」** 评论者指出，除了转义序列之外，终端的 Unicode 字符宽度测量和光标位置报告（CPR）的响应延迟也是识别终端软件的有效指标。部分用户认为自动检测机制可能构成隐私入侵，而另一些开发者则分享了通过了解终端字体来精确渲染 ASCII 艺术等实际应用场景。

**标签**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#command-line`

---

<a id="item-tech-news-7"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

阿里巴巴 Qwen 团队于 12 月 30 日发布了 Qwen-Image-3.5 图像生成与编辑模型，支持文生图、图生图及多轮编辑。官方宣称该模型在经历 100 轮以上编辑后仍可维持像素级一致性，支持最多 10 张图片参考、原生输出 RGBA 透明图像并渲染数十种语言。其定价方面，输入无论 1K 还是 2K 均为每张 0.008 美元，1K 输出每张 0.012 美元，2K 输出每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 是阿里巴巴开源的大模型系列，此前已在语言和多模态领域推出过多款模型。图像生成与多轮编辑模型的发布进一步扩展了其在计算机视觉和生成式 AI 领域的布局。

**「影响」** 开发者和设计人员可以利用 Qwen-Image-3.5 进行长达多轮的精细图像修改并保持视觉一致性，同时利用原生 RGBA 输出和多图参考能力简化工作流。

**标签**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-8"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型并实现工厂连续作业](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米正式发布 Xiaomi-Robotics-2 具身智能模型。该模型在 48 项开放任务评测中取得了 78.1% 的平均任务进度与 54.2% 的成功率，并在小米汽车工厂的拆料箱工位驱动两台机器人实现了连续 20 小时自主作业，累计折叠 3,294 个料箱。此外，官方称该模型仅需上一代五分之一的微调数据即可达到同等表现，并计划向业界开源该模型并提供相应的 API 服务。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身智能（Embodied AI）是人工智能领域的重要发展方向，旨在让算法模型与机器人硬件深度结合，以实现对物理世界复杂环境的自主感知、决策和持续操作。

**「影响」** 随着小米计划开源 Xiaomi-Robotics-2 并提供 API 服务，开发者和相关企业能够以更低的数据成本获取该模型的能力，从而推动具身智能技术在工业制造等真实场景中的进一步落地与应用。

**标签**: `#artificial intelligence`, `#embodied AI`, `#robotics`, `#open source`, `#hardware`

---

<a id="item-tech-news-9"></a>
### [GitHub 开源工具 nv-uefi-unlocker 实现 RTX 40 系显卡免费开核](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 允许用户通过 UEFI 修改解锁部分 RTX 40 系列显卡被软屏蔽的计算单元。社区实测表明，修改后的 RTX 4050 移动版核心数增至 3072 个且跑分提升 13%，RTX 4080 与 RTX 4090 的核心规格也有所增加。该工具无需硬件改卡或刷写 VBIOS 且断电即恢复，但无法绕过物理熔断，显存规格无变化，并需要调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 显卡厂商通常通过硬件熔断或软件屏蔽来禁用部分芯片核心，以此进行产品分级和降级销售。在显卡历史上，通过修改底层数据或驱动来解锁被屏蔽核心的“开核”玩法曾广受硬件爱好者的关注。

**「影响」** 硬件玩家能够以零成本提升部分移动及桌面端 RTX 40 系列显卡的理论性能，但由于涉及安全启动设置的调整且存在潜在稳定性风险，该工具仅适合硬核玩家进行尝鲜测试。

**标签**: `#hardware`, `#gpu`, `#open source`, `#nvidia`, `#reverse engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示未来或将进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

根据美联储发布的会议纪要，官员们认为有必要进一步提高利率，部分官员甚至对采取更大幅度的加息持开放态度，以应对持续存在的通货膨胀压力。此次会议将基准隔夜借款利率上调至 4%-4.25%的区间。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 由于通货膨胀率已连续近六年保持在美联储 2%的目标之上，联邦公开市场委员会（FOMC）的官员们认为通胀下降进展已经陷入停滞。

**「影响」** 借贷成本的上升与对更紧缩货币政策的预期，促使股票市场出现波动，并推动国库券收益率上下浮动。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

中国国家市场监督管理总局于 12 月 30 日发布《外卖平台补贴行为规范十条》，明确禁止外卖平台强制或变相强制商家和骑手承担补贴成本，并要求开展补贴须至少提前 7 日公开交易规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前市场监管部门认为，外卖平台通过拼补贴、拼价格和控流量等手段开展非理性竞争，损害了经营者、骑手和消费者的利益，并可能利用资本优势排除或限制市场竞争。

**「影响」** 该规范将直接影响国内各大外卖平台及平台内的商家和骑手，促使其规范补贴行为并减轻经营成本转嫁的压力。

**标签**: `#Market Regulation`, `#Food Delivery Industry`, `#Antitrust`, `#Policy`

---

<a id="item-finance-news-3"></a>
### [淘宝闪购与美团因违规各被罚款 200 万元](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

近日，上海市和北京市市场监督管理局分别对淘宝闪购和美团作出行政处罚，两家公司因“爆品团”和“拼好饭”业务违规各被罚款 200 万元人民币。

telegram · zaihuapd · 12月30日 09:01

**「背景」** 此次处罚源于相关平台在经营中出现损害商户自主经营权以及未按规定处理商家投诉等违规行为，其中淘宝闪购涉及未经商户协商擅自获取商品管理权限，美团则涉及未对商家被强制参与低价拼单活动的投诉进行核查处置。

**标签**: `#Regulation`, `#E-commerce`, `#Meituan`, `#Alibaba`, `#Fines`

---

<a id="item-finance-news-4"></a>
### [工信部与市场监管总局赴车企督导优化账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工业和信息化部与国家市场监督管理总局近期组织专家，赴比亚迪、赛力斯等企业现场开展优化账期管理督导调研，督促企业落实法规及时支付中小企业供应商账款。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 账期管理是指企业与供应商约定的货款支付周期与结算方式。此次行动旨在落实《保障中小企业款项支付条例》，以缓解中小企业资金周转压力。

**「影响」** 汽车及动力电池行业的整车制造企业和上下游中小供应商将面临更严格的货款支付审查与常态化监督，有助于改善供应链资金链状况。

**标签**: `#Regulation`, `#Supply Chain`, `#Automotive Industry`, `#China Economy`

---

<a id="item-finance-news-5"></a>
### [三星据报向苹果提出移动内存涨价](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

三星据报已向苹果提出将移动内存（DRAM）价格提高 30%，且苹果据悉已接受该要求。同时，业界预计 2027 年第一季度移动内存合约价环比最高将上涨 21%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 由于制造商将生产能力转向高带宽内存（HBM，一种用于加速人工智能处理的高性能内存）与服务器专用内存（DRAM），导致移动端内存供应趋于紧张。

**「影响」** 内存价格上涨增加了智能手机制造商的采购成本，并可能最终影响消费电子产品的定价。

**标签**: `#Samsung`, `#Apple`, `#Semiconductors`, `#DRAM`, `#Supply Chain`

---
{% endraw %}
