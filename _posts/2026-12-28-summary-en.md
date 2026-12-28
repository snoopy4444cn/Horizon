---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 30 items, 6 important content pieces were selected

---

**Technology News**
1. [Asahi Linux Progress Report Details Apple Silicon Reverse Engineering and Hardware Integration](#item-tech-news-1) ⭐️ 8.0/10
2. [SK Hynix Starts Early Mass Production of 8-Layer 32GB HBM4E](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Reports AI Proof for Stronger Version of BSD Conjecture](#item-tech-news-3) ⭐️ 8.0/10
4. [Trump Declines to Sign Export Control Modernization Act, Allowing Law to Take Effect Jan 1](#item-tech-news-4) ⭐️ 8.0/10
5. [JSON Huang: A GPU-Based JSON Parsing Algorithm](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [China's 11-Month Industrial Profits Rise](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux Progress Report Details Apple Silicon Reverse Engineering and Hardware Integration](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

The Asahi Linux project has released its progress report detailing recent technical achievements and hardware reverse engineering efforts for running Linux on Apple Silicon. The update covers complex low-level integration work, including deep dives into hardware components such as the Taptic Engine and audio sample rate handling. These findings provide advanced insights into the reverse engineering required to support Apple's proprietary hardware architecture.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an ongoing project aimed at porting Linux to Apple Silicon Macs, requiring extensive independent reverse engineering of undocumented Apple hardware subsystems. Because Apple designs custom controllers for input, audio, and power management, developers must build custom drivers from scratch to achieve native hardware compatibility.

**「Community Discussion」** Commenters praised the exceptional technical depth of the progress report, particularly highlighting the detailed breakdown of the trackpad's Taptic Engine physics and the reverse engineering of audio sample rates. Some users noted that while they admire the project's steady technical progress, they are waiting for features like Touch ID support before adopting it daily.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Operating Systems`, `#Reverse Engineering`, `#Hardware`

---

<a id="item-tech-news-2"></a>
### [SK Hynix Starts Early Mass Production of 8-Layer 32GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix has completed development and initiated early mass production of its next-generation HBM4E memory for artificial intelligence applications, beginning with an 8-layer 32 GB version. The memory stacks eight 32 Gb DRAM dies using a sixth-generation 10-nanometer-class process, a 12-nanometer base die, and Advanced MR-MUF packaging. It achieves a per-pin speed exceeding 16 Gbps and a more than 20 percent improvement in energy efficiency compared to the previous HBM4 generation.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** High Bandwidth Memory \(HBM\) is a high-performance RAM standard used heavily in AI accelerators and high-performance computing, where vertically stacked DRAM dies connect via through-silicon vias to deliver massive memory bandwidth.

**「Impact」** AI hardware designers and system manufacturers can utilize the faster 16 Gbps speeds and improved energy efficiency of HBM4E to build higher-performance accelerators as competition intensifies among memory suppliers.

**Tags**: `#Hardware`, `#Artificial Intelligence`, `#Memory`, `#Semiconductors`

---

<a id="item-tech-news-3"></a>
### [OpenAI Reports AI Proof for Stronger Version of BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI announced that its internal AI system has proven a stronger version of the Birch and Swinnerton-Dyer conjecture, just six days after demonstrating a weaker version on December 19. The proofs have been published on GitHub but still require independent peer review and verification. During the process, the model generated two new mathematical theories, including one spanning four accompanying long-form papers, which a London mathematics professor noted exhibits signs of recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is one of the seven Millennium Prize Problems in mathematics, focusing on the arithmetic of elliptic curves over rational numbers.

**「Impact」** Mathematicians and researchers must independently review and verify the GitHub publications to determine whether the generated proofs and accompanying theories are logically sound.

**Tags**: `#artificial intelligence`, `#mathematics`, `#openai`, `#research`

---

<a id="item-tech-news-4"></a>
### [Trump Declines to Sign Export Control Modernization Act, Allowing Law to Take Effect Jan 1](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

U.S. President Donald Trump declined to sign the 2026 Export Control Modernization Act while letting it become law without a veto, setting an effective date of January 1, 2027. The legislation codifies specific AI chip performance thresholds—banning exports of top-tier hardware like Nvidia's Blackwell chips to China—and restricts remote cloud access, third-country transshipments, and software-level model distillation. It also extends long-arm jurisdiction to allied semiconductor equipment and maintenance services while increasing civil penalties for violations to $1.2 million or four times the transaction amount.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** U.S. restrictions on semiconductor exports to China previously relied primarily on administrative rules and Commerce Department regulations, granting the executive branch substantial discretion over licensing thresholds and enforcement.

**「Impact」** Chipmakers, cloud service providers, and semiconductor equipment manufacturers face stricter compliance burdens, mandatory shipment tracking, and the removal of executive discretion, as relaxing future restrictions will now require congressional lawmaking.

**Tags**: `#semiconductors`, `#artificial intelligence`, `#export controls`, `#hardware`, `#geopolitics`

---

<a id="item-tech-news-5"></a>
### [JSON Huang: A GPU-Based JSON Parsing Algorithm](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

An author has introduced 'JSON Huang', a technical deep-dive and implementation for parsing JSON data on GPUs using parallel scan and state machine monads. The work is paired with an open-source repository named \`pleasant\` as the author targets performance surpassing CPU-based SIMD approaches in raw throughput and energy efficiency.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing is traditionally performed on CPUs using scalar or SIMD-accelerated algorithms like simdjson, which optimize sequential or vector-register operations. Adapting this task to GPUs requires rethinking workloads around massively parallel architectures, such as prefix sum algorithms, to handle tokenization and structural validation concurrently.

**「Impact」** Developers working on high-throughput data pipelines can explore GPU-based JSON parsing strategies via the \`pleasant\` repository, though practical adoption depends on dataset size thresholds and overcoming data transfer overheads relative to CPU alternatives.

**「Community Discussion」** Commenters debated the practical performance thresholds of GPU parsing compared to CPU SIMD libraries like simdjson and existing GPU prior art like cuJSON, noting that overhead costs for small documents may negate parallel gains unless data remains GPU-resident for analytics.

**Tags**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance optimization`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China's 11-Month Industrial Profits Rise](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

China's National Bureau of Statistics reported that industrial enterprise profits grew by an actual 14.8% year-on-year to 7.45 trillion yuan \(about 1.12 trillion dollars\) in the first 11 months of 2026.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The National Bureau of Statistics stated that the growth in industrial profits was driven by continuous demand for artificial intelligence-related equipment, leading to a 103.1% surge in electronic equipment manufacturing profits.

**「Impact」** Electronic equipment manufacturers experienced doubled profits compared to the prior year, directly benefiting from the surge in artificial intelligence hardware demand.

**Tags**: `#Industrial Profits`, `#Macroeconomics`, `#Electronic Equipment`, `#Artificial Intelligence`, `#National Bureau of Statistics`

---
{% endraw %}
