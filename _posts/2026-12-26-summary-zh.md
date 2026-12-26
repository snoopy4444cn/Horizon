---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [谷歌发现 Debian anacron 软件包含 root 权限后门](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM 发布 v0.36.0 版本](#item-tech-news-2) ⭐️ 8.0/10

**财经新闻**
1. [京东注资后追觅全系列产品销量大增](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发现 Debian anacron 软件包含 root 权限后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在审计 Debian 软件包时，发现 anacron 的 2.3-46 至 2.3-53 版本中被植入后门，攻击者可借此以 root 权限运行特定的 4 KB 载荷。该后门自 2025 年 12 月起存在于错误修复代码中，具体载荷内容未知且推测用于加载更多代码。谷歌团队已在本地验证了该后门的可行性，并于 12 月 23 日向 Debian 进行了通报。

telegram · zaihuapd · 12月25日 04:40

**「背景」** Anacron 是类 Unix 系统中用于运行定期命令的工具，通常用于没有持续开机的机器以弥补错过的 cron 任务。

**「影响」** 使用受影响版本 Debian anacron 软件包的系统面临高危 root 权限执行漏洞风险，相关用户和管理员需关注 Debian 官方后续发布的修复更新。

**标签**: `#security`, `#debian`, `#vulnerability`, `#linux`

---

<a id="item-tech-news-2"></a>
### [vLLM 发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

开源大语言模型推理引擎 vLLM 发布 v0.36.0 版本，包含来自 427 位贡献者的 1,055 次提交。该版本引入了对 Qwen4 MoE、Molmo3 和 Amazon-FMR Ergo 等多款新模型与多模态架构的原生支持，并在 Hopper 等架构上实现了原生 FP8-KV 注意力和 NVFP4 KV 缓存。同时，新版本增强了 Rust 前端接口，并针对 NVIDIA 硬件与 AMD ROCm 提供了显著的吞吐量及解码性能优化。

github · khluu · 12月25日 10:21

**「背景说明」** vLLM 是一个用于大语言模型的高吞吐量、低内存开销的推理和服务引擎，广泛应用于生产环境中加速各类开源模型。它通过 PagedAttention 等核心技术有效管理 KV 缓存，并持续集成对各种硬件加速器及新型量化算法的支持。

**「影响与升级」** 使用 NVIDIA、AMD ROCm 或 Intel XPU 硬件的开发者和组织可以通过升级到 v0.36.0 获取显著的端到端吞吐量提升和更广泛的模型兼容性。升级时需注意配套的 Python 3.14 及 CUDA 13.2 运行环境要求。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#hardware`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [京东注资后追觅全系列产品销量大增](https://m.sohu.com/a/1119797527_120988576?scm=10001.325_13-325_13.0.0-0-0-0-0.5_1334) ⭐️ 7.0/10

在京东注资与促销活动上线后，据追觅统计，12 月 23 日至 24 日晚间其全系产品销量实际增长近 7 倍，其中 S50 Pro 扫地机器人成交额环比提升 10 倍。

telegram · zaihuapd · 12月25日 11:04

**「背景」** 京东于 12 月 22 日宣布向遭遇经营困难的追觅提供纾困资金，据媒体报道总额达 30 亿元人民币并分批提供，目前追觅部分产线已恢复开工。

**「影响」** 此次资金注入与大幅降价促销直接带动了智能清洁家电消费者的购买热度，促使追觅部分停滞的产品线实现局部复工。

**标签**: `#Corporate Financing`, `#E-commerce`, `#Consumer Electronics`, `#Mergers and Acquisitions`

---
{% endraw %}
