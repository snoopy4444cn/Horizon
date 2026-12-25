---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 31 items, 2 important content pieces were selected

---

**Technology News**
1. [A full zero-click AirDrop exploit chain leveraging TLS and PDF bugs](#item-tech-news-1) ⭐️ 9.0/10
2. [ZeroTier Reports Unauthorized System Access, Advises Network Reconstruction](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [A full zero-click AirDrop exploit chain leveraging TLS and PDF bugs](https://calif.io/research/airdrop) ⭐️ 9.0/10

Researchers published technical details on a full zero-click AirDrop exploit chain that combines a TLS vulnerability with a PDF viewer bug. The attack allows file delivery and execution without user interaction, though enabling Lockdown Mode prevents automatic file acceptance by requiring manual prompting.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop is Apple's proprietary protocol designed for wireless peer-to-peer file sharing between nearby devices using Wi-Fi and Bluetooth. Parsing untrusted network streams and complex file formats such as PDFs has historically presented significant security challenges for operating system parsers.

**「Impact」** Users face potential zero-click remote compromise when devices are within range, as files can be processed automatically. Enabling Lockdown Mode mitigates the zero-click aspect by forcing manual authorization, even though forged identity requests can still appear to originate from known contacts or the device itself.

**「Community Discussion」** Commenters noted the prominent security researchers involved in the disclosure and highlighted the severe risk posed by combining networking and file-parsing flaws. Participants also questioned why iOS PDF rendering libraries are not more strictly sandboxed, while discussing whether Lockdown Mode successfully stops the automatic acceptance behavior.

**Tags**: `#security`, `#exploit`, `#ios`, `#networking`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [ZeroTier Reports Unauthorized System Access, Advises Network Reconstruction](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier announced that its systems experienced unauthorized access between December 18 and 22, 2026, which was discovered on December 21. The incident affected internal networks, databases, limited billing data, and potentially code repositories. Because attackers may have accessed hosted controller keys, the company recommends that users create new networks, migrate their devices, reset multi-factor authentication, and monitor accounts for anomalies, although there is currently no evidence of configuration tampering.

telegram · zaihuapd · Dec 25, 04:13

**「Background」** ZeroTier is a widely used virtual networking software that allows devices to connect across different locations as if they were on the same local area network through centralized or self-hosted controllers.

**「Impact」** Administrators managing ZeroTier virtual networks should promptly create new networks, migrate their connected devices, and rotate credentials to mitigate the risk of potential controller key exposure and unauthorized network configuration changes.

**Tags**: `#Security`, `#ZeroTier`, `#Networking`, `#Vulnerability`, `#Cloud Infrastructure`

---
{% endraw %}
