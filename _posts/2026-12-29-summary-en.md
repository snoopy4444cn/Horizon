---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 35 items, 10 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Released With Security Updates and Post-Quantum Prep](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux man-pages project halts maintenance due to funding shortfalls](#item-tech-news-2) ⭐️ 9.0/10
3. [Major Security Breach Affects Ansible Galaxy Official Registry](#item-tech-news-3) ⭐️ 9.0/10
4. [China Submits First Draft Artificial Intelligence Law to NPC for Review](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti Flaw Allows Unauthenticated Admin Creation Under Specific Nginx Setups](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenAI Introduces Direct iOS App Building and Previewing on iPhone via Codex Cloud](#item-tech-news-6) ⭐️ 8.0/10
7. [Moore Threads Announces KUAE 3.0 100k-Card AI Cluster](#item-tech-news-7) ⭐️ 8.0/10
8. [Unitree Open-Sources Dex5-S Dexterous Hand Skills](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [vime v0.4.0: High-Performance, Reliable RL Training](#item-tech-blog-1) ⭐️ 9.0/10
2. [Serving MAGI-2 on vLLM-Omni](#item-tech-blog-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Released With Security Updates and Post-Quantum Prep](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 has been released, featuring numerous bug fixes, security updates, and the project's initial steps toward addressing post-quantum cryptography. According to the release notes, the version includes more commits in its 2.5-month development cycle than the entirety of 2025.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a widely used suite of secure networking utilities based on the SSH protocol, providing encrypted communication sessions over insecure networks. Maintaining backward compatibility while adapting to emerging quantum-computing threats requires careful updates to its core cryptographic primitives.

**「Community Discussion」** Commenters expressed enthusiasm for moving away from protocol-level compression in OpenSSH due to historical security implications and architectural concerns. Others discussed the practical challenges of migrating toward post-quantum cryptography and minimizing attack surfaces.

**Tags**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#networking`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages project halts maintenance due to funding shortfalls](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

The Linux man-pages project has ceased maintenance as funding and support have dried up, halting updates to the foundational operating system documentation. Maintainer Alejandro Colomar announced the indefinite suspension because financial backing no longer sustains the work.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Alejandro Colomar took over maintenance of the Linux man-pages project following Michael Kerrisk's long tenure, later warning that the unpaid and under-sponsored nature of the work made it economically unsustainable.

**「Community Discussion」** Commenters expressed deep concern over the loss of authoritative technical documentation, with some debating whether AI tools can adequately replace human technical writers and maintainers while others noted the high oversight cost of automated documentation.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/989215/">Man pages maintenance suspended - lwn.net</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Open Source`, `#Documentation`, `#Operating Systems`

---

<a id="item-tech-news-3"></a>
### [Major Security Breach Affects Ansible Galaxy Official Registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible Galaxy experienced a major security compromise impacting collections downloaded since the attack began on December 7. Organizations and developers who have downloaded collections directly from the official registry, or through a mirror or cache, are advised to immediately perform integrity verification.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy serves as the official community-driven repository and registry for sharing and downloading Ansible automation roles and collections. Security researchers uncovered a zero-day exploit compromising the platform, creating a significant software supply-chain risk for infrastructure automation users worldwide.

**「Impact」** Users and organizations utilizing automated infrastructure pipelines must audit their systems to verify the integrity of any Ansible collections downloaded or cached since December 7.

**「Community Discussion」** Commenters noted that package manager repositories are currently facing high security risks, prompting discussions around tightening self-hosted infrastructure security and sharing guidance on how to check installed collection versions and sources.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#ansible`, `#supply-chain`, `#devops`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [China Submits First Draft Artificial Intelligence Law to NPC for Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

The draft of the People's Republic of China Artificial Intelligence Law was submitted to the 26th Session of the Standing Committee of the 14th National People's Congress for its initial deliberation on December 28, 2026. Consisting of 6 chapters and 81 articles, the draft legislation outlines provisions for AI development, governance, and international cooperation, while establishing a hierarchical classification governance mechanism and a lifecycle risk prevention system alongside defined legal liabilities.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** As generative artificial intelligence and large-scale models have rapidly advanced, regulatory frameworks have increasingly focused on security, data privacy, and algorithm governance. Prior regulatory efforts in the region largely addressed specific capabilities like generative AI services through administrative measures rather than comprehensive statutory legislation.

**「Impact」** Organizations and developers operating AI systems within the market will need to prepare for mandatory compliance with lifecycle security risk prevention and tiered classification governance once the legislation is finalized.

**Tags**: `#Artificial Intelligence`, `#AI Regulation`, `#Policy & Law`, `#China Technology`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti Flaw Allows Unauthenticated Admin Creation Under Specific Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability tracked as GHSA-qpc4-4j9q-wc9g affects Cacti versions 1.2.0 through 1.2.31, allowing unauthenticated attackers to create permanent administrator accounts. The issue occurs under specific nginx configurations where requests are passed to PHP-FPM without checking if the file exists. Currently, no official patch or CVE ID is available, but a public proof-of-concept has been released.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a widely used open-source network monitoring and graphing tool built on PHP and MySQL. Misconfigurations in front-end web servers like nginx regarding how they hand off path info to PHP backends have historically introduced security bypasses in web applications.

**「Impact」** Administrators running vulnerable Cacti installations with affected nginx configurations should immediately restrict access, enable file existence checks for PHP routing, set cgi.fix\_pathinfo=0, and audit their systems for unauthorized accounts and modified SNMP strings.

**Tags**: `#security`, `#vulnerabilities`, `#cacti`, `#nginx`, `#web-servers`

---

<a id="item-tech-news-6"></a>
### [OpenAI Introduces Direct iOS App Building and Previewing on iPhone via Codex Cloud](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI announced that users can now build and preview iOS applications directly on an iPhone using Codex Cloud, eliminating the need to configure Xcode. Users can describe their desired application on desktop or mobile devices to generate real-time previews and iterate through conversation. In a demonstration, the model modified a Swift file and added a functional button after a text prompt.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Traditionally, iOS application development requires a Mac running Xcode for building, compiling, and previewing software locally. Cloud-based development environments and AI coding assistants have increasingly shifted parts of this workflow to remote servers and chat interfaces.

**「Impact」** Developers and non-technical users can prototype and test iOS applications on mobile hardware without local access to a Mac or a manual Xcode setup.

**Tags**: `#Artificial Intelligence`, `#Software Engineering`, `#Mobile Development`, `#Developer Tools`

---

<a id="item-tech-news-7"></a>
### [Moore Threads Announces KUAE 3.0 100k-Card AI Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

Moore Threads announced its KUAE 3.0 100k-card supercomputing cluster at the MUSA Developer Conference 2026. The company claims the system supports training for models with over 10 trillion parameters, delivering 240 EFLOPS of AI compute, 25PB of system memory, and 350PB of storage. The liquid-cooled super node cluster operates with a reported stability above 95% and a system power consumption of 185MW, accompanied by newly released training toolkits including KUAE Insight and SimuMax.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads is a Chinese GPU developer known for its MUSA architecture and previous iterations of the KUAE intelligent computing cluster, which scale domestic hardware for large-scale machine learning workloads.

**「Impact」** Organizations deploying domestic AI infrastructure gain access to a 100k-card single-cluster architecture and specialized tooling for reinforcement learning and training diagnostics.

**Tags**: `#artificial intelligence`, `#hardware`, `#compute cluster`, `#machine learning`, `#china tech`

---

<a id="item-tech-news-8"></a>
### [Unitree Open-Sources Dex5-S Dexterous Hand Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

On December 28, Unitree fully open-sourced the pen-spinning and visual teleoperation skills for its Dex5-S dexterous hand on GitHub. The visual teleoperation system uses a camera to capture hand skeletons and maps them in real-time to the 22-degree-of-freedom robotic hand, achieving a feedback latency of 2 to 3 milliseconds alongside calibration, pause, recording, and camera-switching features.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Dexterous robotic hands typically require complex sensor arrays and control algorithms to manipulate everyday objects and mirror human hand movements. Visual teleoperation bridges human operators and hardware by translating camera feeds into precise multi-joint movements.

**「Impact」** Researchers and robotics developers can now access, test, and deploy low-latency 22-DOF vision-based teleoperation and manipulation code for the Dex5-S hardware.

**Tags**: `#robotics`, `#open source`, `#artificial intelligence`, `#hardware`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vime v0.4.0: High-Performance, Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** As reinforcement learning models and rollout clusters scale, synchronous rollouts and heavy weight synchronization create severe bottlenecks in distributed training. Existing frameworks often struggle with efficient cross-node request scheduling, high data transfer overheads during policy updates, and hardware fragmentation.

**「Solution」** vime v0.4.0 addresses these bottlenecks by introducing distributed fully asynchronous rollouts across Ray nodes, overlapping training and inference through vLLM-native weight updates. To minimize synchronization overhead, the author explains that sparse delta updates track bit-for-bit changes against local weight snapshots, drastically cutting transferred payload volumes and update times. Additionally, the release enables online training for speculative decoding draft models like EAGLE3 and DSpark to adapt as the policy evolves, yielding notable rollout and end-to-end speedups. Reliability is further enhanced via diagnostic tools such as Weight Checker and Trace Replay, alongside robust fault recovery mechanisms and native support for Ascend NPUs and AMD ROCm.

**「Takeaway」** The vime v0.4.0 release demonstrates that disaggregating rollout scheduling, leveraging sparse weight synchronization, and incorporating online speculative decoding can dramatically accelerate distributed reinforcement learning training across diverse hardware platforms.

**Tags**: `#reinforcement learning`, `#distributed systems`, `#model training`, `#speculative decoding`, `#hardware acceleration`

---

<a id="item-tech-blog-2"></a>
### [Serving MAGI-2 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Serving Sand.ai's MAGI-2—a massive 482B-parameter mixture-of-experts diffusion transformer that jointly generates video and stereo audio—presents extreme memory and computational hurdles. Standard execution layouts struggle to maintain efficient multi-modal sequence conditioning and multi-head latent mixture-of-experts \(MHL MoE\) routing across distributed hardware accelerators without hitting severe memory walls.

**「Solution」** To achieve day-zero support, the author explains that vLLM-Omni employs a combination of expert sharding, Ulysses parallelism, and custom kernel optimizations. By sharding the 36 MoE layers across eight workers using routing heads, the system executes all-to-all communication exchanges to isolate token activations before and after expert selection. Furthermore, applying FlashInfer-backed low-precision quantization—specifically moving routed experts from BF16 to MXFP8 and NVFP4—drastically cuts peak GPU memory usage by up to 48.4% on B300s while maintaining competitive generation speeds, albeit with a measurable increase in RGB pixel error.

**「Takeaway」** The vLLM-Omni integration demonstrates that massive multi-modal MoE diffusion models can be efficiently served on modern hardware through targeted low-precision expert quantization and distributed routing strategies. This engineering approach provides a blueprint for handling ultra-large generative workloads without prohibitive memory bottlenecks.

**Tags**: `#Diffusion Models`, `#Mixture of Experts`, `#vLLM`, `#Model Quantization`, `#Distributed Systems`

---
{% endraw %}
