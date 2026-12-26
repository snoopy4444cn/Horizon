---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 30 items, 3 important content pieces were selected

---

**Technology News**
1. [Google Discovers Root-Level Backdoor in Debian's Anacron Package](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 Released with Extended Hardware and Model Support](#item-tech-news-2) ⭐️ 8.0/10

**Financial News**
1. [Dreame Sales Surge Following JD.com Investment](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Discovers Root-Level Backdoor in Debian's Anacron Package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google's security team discovered a critical root-level backdoor embedded in Debian's anacron package, affecting versions 2.3-46 through 2.3-53. The vulnerability, hidden inside a bug-fix code commit since December 2025, allows attackers to execute a specific 4 KB payload with root privileges. The security team verified the backdoor locally and reported the issue to Debian on December 23.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a periodic command scheduler commonly used on Unix-like operating systems to run jobs that would otherwise be missed if the system was powered off when the tasks were scheduled. Software packaging systems in distributions like Debian rely on maintainer scripts and patches to adapt upstream source code for system integration.

**「Impact」** Systems running affected versions of Debian's anacron package are exposed to potential arbitrary root code execution through the undiscovered payload. Administrators should monitor Debian security advisories and apply official patches immediately upon release.

**Tags**: `#security`, `#debian`, `#vulnerability`, `#linux`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 Released with Extended Hardware and Model Support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 introduces extensive new model and multimodal support, hardware-specific optimizations, and advanced attention and KV cache capabilities across 1,055 commits from 427 contributors. The release adds support for models such as Qwen4 MoE, Amazon-FMR Ergo, and Molmo3 multimodal, alongside new backends and features like native FP8-KV attention on Hopper SM90 via FlashAttention 4, NVFP4 KV cache support, and the \`--attention-backend CAKE\` backend. Additionally, it delivers major performance gains for NVIDIA and AMD ROCm hardware, rust frontend additions, and updated packaging targets including CUDA 13.2 wheels and ROCm 10.1 builds.

github · khluu · Dec 25, 10:21

**「Context」** vLLM is an open-source high-throughput and memory-efficient LLM serving engine designed to optimize memory management during inference through techniques like PagedAttention.

**「Deployment Impact」** Users upgrading to v0.36.0 can leverage improved end-to-end throughput on newer architectures like NVIDIA Hopper and AMD MI350X/MI355X, alongside expanded compatibility for mixed-precision KV caching schemes and new model architectures.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#hardware`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Dreame Sales Surge Following JD.com Investment](https://m.sohu.com/a/1119797527_120988576?scm=10001.325_13-325_13.0.0-0-0-0-0.5_1334) ⭐️ 7.0/10

Following JD.com's capital injection, Dreame reported that its total product sales grew nearly 7 times from December 23 to the evening of December 24, with the S50 Pro robot vacuum's transaction volume increasing 10 times compared to the previous period according to company statistics.

telegram · zaihuapd · Dec 25, 11:04

**「Background」** JD.com announced an un-disclosed financial investment in Dreame on December 22, with media reports estimating the total bailout funds at 3 billion yuan provided in batches, leading to partial production resumption and promotional discounts reaching nearly 50%.

**「Impact」** The sudden surge in demand and partial factory reopening directly affect consumers purchasing smart home appliances and retail competitors participating in year-end promotional campaigns.

**Tags**: `#Corporate Financing`, `#E-commerce`, `#Consumer Electronics`, `#Mergers and Acquisitions`

---
{% endraw %}
