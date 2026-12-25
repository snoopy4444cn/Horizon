---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [利用 TLS 漏洞的完整零点击 AirDrop 利用链](#item-tech-news-1) ⭐️ 9.0/10
2. [ZeroTier 称系统遭未授权访问，建议用户重建网络](#item-tech-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [利用 TLS 漏洞的完整零点击 AirDrop 利用链](https://calif.io/research/airdrop) ⭐️ 9.0/10

安全研究人员披露了一项完整的零点击 AirDrop 攻击链，该攻击链利用了 TLS 漏洞以及 PDF 阅读器漏洞。研究表明，在开启“锁定模式”时设备不会自动接收文件，但伪造的身份请求依然能够正常工作。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备之间用于无线传输文件的内置功能，而零点击漏洞允许攻击者在无需用户交互的情况下执行恶意代码或获取设备访问权限。

**「社区讨论」** 评论者对该团队豪华的成员阵容表示惊叹，并指出 AirDrop 漏洞与 PDF 解析漏洞的结合极为致命。此外，有用户对 iOS 系统中 PDF 查看器的沙箱机制及其安全性表示担忧。

**标签**: `#security`, `#exploit`, `#ios`, `#networking`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [ZeroTier 称系统遭未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier 于 2026 年 12 月 21 日发现系统遭到未授权访问，初步认定访问发生于 12 月 18 日至 22 日之间。此次事件涉及内部网络、数据库及部分账单数据，代码仓库亦可能受到影响。攻击者可能接触过托管控制器密钥以篡改网络配置，但目前尚无证据显示密钥遭实际访问或配置被篡改。官方建议用户新建网络并迁移设备、重置多因素认证并密切关注账户异常。

telegram · zaihuapd · 12月25日 04:13

**「背景」** ZeroTier 是一种广泛使用的虚拟局域网与软件定义网络（SD-N）工具，允许用户通过加密的虚拟网络连接跨地域的设备和服务器。

**「影响」** 受此安全事件影响的用户需要按照官方建议，采取新建网络、迁移设备及重置多因素认证等安全防范措施，以规避潜在的配置篡改风险。

**标签**: `#Security`, `#ZeroTier`, `#Networking`, `#Vulnerability`, `#Cloud Infrastructure`

---
{% endraw %}
