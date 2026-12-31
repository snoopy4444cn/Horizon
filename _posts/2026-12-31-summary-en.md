---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 35 items, 14 important content pieces were selected

---

**Technology News**
1. [NIST Updates Cryptographic Algorithm Transition Guidance and Post-Quantum Timelines](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird Browser Releases Windows Alpha Build](#item-tech-news-2) ⭐️ 8.0/10
3. [China Announces First Mandatory L2 Driver Assistance National Standard for 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Navigating USB-C Complexities, Failures, and Standardization Challenges](#item-tech-news-4) ⭐️ 7.0/10
5. [An Intuitive and Visual Guide to Large Language Models](#item-tech-news-5) ⭐️ 7.0/10
6. [Fingerprinting Terminal Emulators via ANSI Escape Sequences](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](#item-tech-news-7) ⭐️ 7.0/10
8. [Xiaomi Releases Xiaomi-Robotics-2 Embodied AI Model With 20-Hour Continuous Operation](#item-tech-news-8) ⭐️ 7.0/10
9. [Open-Source Tool Enables Core Unlocking on RTX 40-Series GPUs](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Federal Reserve minutes signal further interest rate hikes](#item-finance-news-1) ⭐️ 9.0/10
2. [China Issues Ten Guidelines to Regulate Food Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [Taobao Flash Sale and Meituan Fined for Violations](#item-finance-news-3) ⭐️ 7.0/10
4. [China Regulates Automotive Payment Terms](#item-finance-news-4) ⭐️ 7.0/10
5. [Samsung Proposes Mobile DRAM Price Increase to Apple](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Updates Cryptographic Algorithm Transition Guidance and Post-Quantum Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

Five US government agencies issued a joint statement urging an accelerated transition to post-quantum cryptography, accompanied by updated NIST guidance. Elliptic curve algorithms under 384 bits are now deprecated and will be prohibited after December 31, 2027. Additionally, algorithms such as RSA are scheduled for deprecation after the end of 2028, with a planned full prohibition following the end of 2032.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** NIST maintains cryptographic standard transition guidelines to help federal agencies and software developers migrate away from vulnerable legacy encryption algorithms toward quantum-resistant alternatives.

**「Impact」** Organizations and developers relying on traditional algorithms like DSA, smaller elliptic curves, and RSA must audit their cryptographic implementations and accelerate migration plans to meet the 2027 and 2032 prohibition deadlines.

**「Community Discussion」** Commenters debated whether the updated guidance represents a genuinely aggressive acceleration or a rehash of previous announcements, with some questioning the feasibility of meeting the tight deadlines while others sought practical advice for securing SSH keys and JWTs.

**Tags**: `#cryptography`, `#security`, `#post-quantum`, `#nist`, `#compliance`

---

<a id="item-tech-news-2"></a>
### [Ladybird Browser Releases Windows Alpha Build](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The independent Ladybird browser project has released an alpha build for Windows, bringing its scratch-built browser engine to the platform. Developed by the Ladybird Browser Initiative, the open-source browser is available for testing without default search monetization or tracking features.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent, open-source web browser licensed under the BSD 2-Clause License and developed by a nonprofit organization. It features a new browser engine built from scratch rather than forking existing engines like WebKit or Blink.

**「Impact」** Windows users and developers can now test the independent engine natively, evaluating its memory usage, performance, and compatibility against existing major browsers.

**「Community Discussion」** Commenters expressed enthusiasm for an independent engine and reported testing initial memory usage, with one user noting consumption scaling from 112MB on an empty start to roughly 1.5GB across multiple heavy sites. Users also discussed embedding possibilities, early performance on canvas and WebAssembly workloads compared to Chrome, and the ability to run extensions like uBlock Origin.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>

</ul>
</details>

**Tags**: `#browsers`, `#software engineering`, `#open source`, `#windows`

---

<a id="item-tech-news-3"></a>
### [China Announces First Mandatory L2 Driver Assistance National Standard for 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

China's State Administration for Market Regulation announced the mandatory national standard GB 47955—2026 for intelligent connected vehicle combined driving assistance systems, taking effect on January 1, 2027. This first mandatory national standard for L2 systems categorizes them into basic single-lane, basic multi-lane, and navigation driving assistance types. It establishes clear guidelines for driver state detection, human-machine interaction, responsibility boundaries, and data recording, while incorporating domestic road scenarios such as construction zones and roundabouts into testing requirements.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** As advanced driver assistance systems have become widespread in consumer vehicles, regulatory frameworks have increasingly shifted from voluntary industry guidelines to mandatory safety standards to address growing ambiguity surrounding driver responsibility and system limitations.

**「Impact」** Automotive manufacturers selling L2 systems in China must update their system classifications, human-machine interfaces, driver monitoring features, and data recording capabilities to achieve compliance before the standard becomes mandatory in 2027.

**Tags**: `#autonomous driving`, `#regulation`, `#automotive`, `#artificial intelligence`, `#safety standards`

---

<a id="item-tech-news-4"></a>
### [Navigating USB-C Complexities, Failures, and Standardization Challenges](https://chuck.is/usb-c/) ⭐️ 7.0/10

An analysis into USB-C cables and power delivery highlights ongoing complexities, hidden failure modes, and compatibility challenges. Users face a landscape where physical uniformity masks severe functional fragmentation, leading to silent hardware failures and confusion over cable capabilities.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** USB-C aims to provide a universal physical connector and power delivery standard for data and charging across devices. However, the standard's extensive backwards compatibility and myriad optional protocol features have made full compliance difficult for manufacturers and opaque to consumers.

**「Community Discussion」** Commenters expressed frustration that USB-C has merely replaced visible physical incompatibility with silent failures and hidden protocol complexity, while others praised the genuine convenience of standardizing chargers and cables across devices. Participants also noted that cheap devices frequently fail to support USB-C Power Delivery due to missing or improper configuration resistors, and shared open-source diagnostic utilities like whatcable and usbeehive to help identify cable capabilities.

**Tags**: `#hardware`, `#computer systems`, `#usb-c`, `#hardware standards`

---

<a id="item-tech-news-5"></a>
### [An Intuitive and Visual Guide to Large Language Models](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang has published an intuitive and visually-driven guide explaining the inner workings of large language models. The resource uses visual diagrams and accessible explanations to help readers understand the core mechanics behind modern language models.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Background」** Explaining the foundational mechanics of large language models to non-specialists has been the subject of various pedagogical essays and guides, such as Stephen Wolfram's 2023 overview of ChatGPT.

**「Community Discussion」** Readers praised the guide's visual format, with some wishing textbooks adopted a similar approach. Other commenters debated the depth of the explanation, suggesting that follow-up topics like tool calls and reasoning tokens would be valuable additions, while pointing to alternative curated learning resources.

**Tags**: `#artificial intelligence`, `#machine learning`, `#llms`, `#education`

---

<a id="item-tech-news-6"></a>
### [Fingerprinting Terminal Emulators via ANSI Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A conference talk explores how terminal emulators can be tracked and uniquely identified by sending several kilobytes of carefully crafted ANSI escape sequences. The presentation analyzes the specific data and side-channels exposed by different terminal applications in response to these queries.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators traditionally support a range of escape sequences for querying device attributes, cursor positions, and capabilities. These query mechanisms allow command-line programs to adapt to different terminal features, but they also expose underlying software behaviors.

**「Community Discussion」** Commenters noted that terminal identification can also rely on Unicode width measurements or the latency of Cursor Position Report responses. While some participants appreciated the technical depth of escape code deep dives, others raised privacy concerns regarding heuristic auto-detection methods.

**Tags**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#command-line`

---

<a id="item-tech-news-7"></a>
### [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

On December 30, Qwen released the Qwen-Image-3.5 model for image generation, image-to-image tasks, and multi-turn editing. The model supports referencing up to 10 images, maintains pixel-level consistency across more than 100 editing rounds, renders dozens of languages, and outputs native RGBA transparent images. Pricing is set at $0.008 per input image for both 1K and 2K resolutions, with output pricing at $0.012 per 1K image and $0.024 per 2K image.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Qwen is Alibaba's open-source artificial intelligence model family, which has expanded from large language models into multimodal vision and generation capabilities.

**「Impact」** Developers and designers working with complex, multi-step image workflows can utilize Qwen-Image-3.5 for consistent multi-turn editing and transparent asset generation at predictable API rates.

**Tags**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Xiaomi Releases Xiaomi-Robotics-2 Embodied AI Model With 20-Hour Continuous Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi has released the Xiaomi-Robotics-2 embodied AI model, described as an out-of-the-box model for real-world scenarios. In evaluations across 48 open tasks, the model achieved a 78.1% average task progress and a 54.2% success rate. Operating in an automotive factory's parts-unpacking station, the model drove two robots to complete 20 hours of continuous autonomous operation, folding 3,294 bins. Xiaomi stated that the model can match the previous generation's full-data performance using only one-fifth of the fine-tuning data, and plans to open-source the model while providing API services.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied AI models integrate perception, reasoning, and physical manipulation capabilities to enable robots to operate autonomously in unstructured real-world environments. Training these models typically requires extensive task-specific fine-tuning data to achieve reliable performance in complex industrial settings.

**「Impact」** Developers and robotics organizations will gain access to Xiaomi-Robotics-2 through its planned open-source release and API services, potentially lowering the data requirements needed to deploy capable industrial robotics applications.

**Tags**: `#artificial intelligence`, `#embodied AI`, `#robotics`, `#open source`, `#hardware`

---

<a id="item-tech-news-9"></a>
### [Open-Source Tool Enables Core Unlocking on RTX 40-Series GPUs](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source GitHub tool named nv-uefi-unlocker allows users to unlock disabled computing cores on select NVIDIA RTX 40-series graphics cards via UEFI modification. Community testing shows that the RTX 4050 mobile variant can increase its core count to 3,072—yielding a 13% benchmark performance increase—while RTX 4080 and RTX 4090 cards can also unlock additional cores. The tool operates at the UEFI stage by modifying temporary registers without hardware modification or VBIOS flashing, returning to stock settings upon power loss, though it requires disabling security boot settings and cannot bypass physical fuses.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** GPU manufacturers frequently segment product tiers by disabling a portion of the physical computing cores on a single silicon die through software or hardware gating, selling the lower-tier parts at a reduced price. Historically, enthusiasts have sought ways to re-enable these locked units to capture performance otherwise restricted to more expensive hardware models.

**「Impact」** Affected users can temporarily boost the performance of lower-tier mobile or desktop RTX 40-series GPUs without physical hardware alterations, but they must accept the risks of modifying UEFI security settings and the lack of manufacturer support.

**Tags**: `#hardware`, `#gpu`, `#open source`, `#nvidia`, `#reverse engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Federal Reserve minutes signal further interest rate hikes](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials indicated in meeting minutes that further interest rate hikes will likely be needed to combat persistent inflation, with some policymakers open to larger moves than the usual quarter-point increase. Officials recently raised the key overnight borrowing rate to a range of 4% to 4.25%.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The Federal Open Market Committee sets the federal funds rate, which is the interest rate commercial banks charge one another for overnight loans, to influence broader borrowing costs and manage inflation.

**「Impact」** Expectations of tighter monetary policy have caused stock prices to trade mixed and Treasury yields to fluctuate as investors weigh the impact of higher borrowing costs.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China Issues Ten Guidelines to Regulate Food Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

On December 30, China's State Administration for Market Regulation released ten guidelines prohibiting food delivery platforms from forcing merchants or riders to absorb subsidy costs, and requiring them to publish trading rules at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The market regulator stated that aggressive platform subsidies and price wars have harmed the interests of merchants, delivery riders, and consumers while fueling irrational market competition.

**「Impact」** Food delivery platforms must alter their promotional strategies to comply with restrictions against forcing costs onto workers and merchants or using long-term, large-scale subsidies to limit market competition.

**Tags**: `#Market Regulation`, `#Food Delivery Industry`, `#Antitrust`, `#Policy`

---

<a id="item-finance-news-3"></a>
### [Taobao Flash Sale and Meituan Fined for Violations](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

Taobao Flash Sale and Meituan were each fined 2 million yuan by local market regulators for unauthorized business operations involving discount features.

telegram · zaihuapd · Dec 30, 09:01

**「Background」** The penalties follow regulatory findings that Taobao Flash Sale took over core merchant operating permissions without consent, while Meituan failed to address complaints about merchants being forcibly enrolled in its low-cost meal program.

**「Impact」** E-commerce platform operators face heightened compliance pressures regarding merchant rights and the unauthorized use of features like group-buying and discount programs.

**Tags**: `#Regulation`, `#E-commerce`, `#Meituan`, `#Alibaba`, `#Fines`

---

<a id="item-finance-news-4"></a>
### [China Regulates Automotive Payment Terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's Ministry of Industry and Information Technology and the State Administration for Market Regulation conducted on-site supervision at major automotive and battery companies, including BYD and Seres, to enforce timely payments to small and medium-sized suppliers.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** Authorities are enforcing the Regulations on Payment for Small and Medium-Sized Enterprises to investigate how large firms manage payment terms and cargo settlements.

**「Impact」** Automotive and battery suppliers stand to receive faster payments as regulators establish permanent oversight mechanisms to evaluate company payment practices.

**Tags**: `#Regulation`, `#Supply Chain`, `#Automotive Industry`, `#China Economy`

---

<a id="item-finance-news-5"></a>
### [Samsung Proposes Mobile DRAM Price Increase to Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

Samsung has reportedly proposed a 30% price increase for mobile DRAM \(dynamic random-access memory, a type of short-term computer memory used in phones\) to Apple, while overall first-quarter mobile DRAM contract prices are forecasted to rise by up to 21% quarter-over-quarter according to a Seoul Economic Daily report.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** This tight supply and subsequent price increase are driven by memory manufacturers shifting their production capacity toward high-bandwidth memory \(HBM\) and server DDR5 chips.

**「Impact」** Consumer electronics manufacturers face higher production costs for mobile devices as smartphone memory prices increase while older storage components decline in price.

**Tags**: `#Samsung`, `#Apple`, `#Semiconductors`, `#DRAM`, `#Supply Chain`

---
{% endraw %}
