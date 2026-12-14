# anywhere-rules

Anywhere 分流规则集（`.arrs`）。

| 规则集 | 说明 |
| --- | --- |
| [Lan](rules/Lan.arrs) | 局域网直连 |
| [Direct-1](rules/Direct-1.arrs) / [Direct-2](rules/Direct-2.arrs) | 国内域名直连 |
| [CN-CIDR](rules/CN-CIDR.arrs) | 国内 IP 直连 |
| [AppleDirect](rules/AppleDirect.arrs) | Apple 国内直连 |
| [AppleProxy](rules/AppleProxy.arrs) | Apple 代理 |
| [Instagram-Muse](rules/Instagram-Muse.arrs) | Instagram / Muse / WhatsApp |
| [OpenAI](rules/OpenAI.arrs) | OpenAI |
| [Talkatone](rules/Talkatone.arrs) | Talkatone |
| [Migu](rules/Migu.arrs) | 咪咕 |

Direct 与 CN-CIDR 由 GitHub Actions 每日自动更新，源为 Loyalsoldier Surge 规则，转换配置见 `rules.yml` 与 `convert.py`。
