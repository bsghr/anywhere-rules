# anywhere-rules

为 Anywhere 客户端维护的精简分流规则集（`.arrs`）。目标只有四条：

1. 局域网直连
2. Apple 中国区 / 国内 CDN 直连
3. Apple 其余流量走 US
4. 国内直连、国外分流（在 https://ip.net.coffee/ 检测：国内站点显示本地 IP，国外站点显示对应出口）

## 本仓库规则集

| 规则集 | 条数 | 导入后指定动作 | 说明 |
| --- | ---: | --- | --- |
| [Lan](rules/Lan.arrs) | 18 | DIRECT | 局域网 / 私有地址、`.local`、`.home.arpa` |
| [Direct-1](rules/Direct-1.arrs) + [Direct-2](rules/Direct-2.arrs) | 108,562 | DIRECT | 国内域名直连大集（Loyalsoldier 源，每日自动更新，超 10 万条拆两份） |
| [CN-CIDR](rules/CN-CIDR.arrs) | 5,431 | DIRECT | 国内 IP 段直连（IPv4 + IPv6，每日自动更新） |
| [AppleDirect](rules/AppleDirect.arrs) | 176 | DIRECT | App Store 下载、系统更新、地图、Siri、推送、中国区 iCloud 等国内 CDN 域名 + Apple 中国 IP 段 |
| [AppleProxy](rules/AppleProxy.arrs) | 28 | US 节点 | `apple.com`、`icloud.com`、`mzstatic.com` 等宽后缀兜底 + Apple IP 段 |
| [Instagram-Muse](rules/Instagram-Muse.arrs) | 58 | SJC 节点 | Instagram + Muse + WhatsApp（Anywhere 自带规则没有这三家） |
| [OpenAI](rules/OpenAI.arrs) | 13 | US 节点 | 可选。只用网页版 ChatGPT 时自带规则已够；用 OpenAI API / Sora / Codex 再加 |
| [Talkatone](rules/Talkatone.arrs) | 8 | SJC 节点 | 核心域名 + 通话 IP 段，已剔除夹带的广告/统计域名 |
| [Migu](rules/Migu.arrs) | 1 | JP 节点 | 咪咕调度域名，与 Egern 配置一致 |

订阅地址（raw 直链）：

```text
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/Lan.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/Direct-1.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/Direct-2.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/CN-CIDR.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/AppleDirect.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/AppleProxy.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/Instagram-Muse.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/OpenAI.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/Talkatone.arrs
https://raw.githubusercontent.com/bsghr/anywhere-rules/main/rules/Migu.arrs
```

注意：

- `routing = 1` 只在首次导入时把 Lan / AppleDirect 设为 DIRECT；订阅刷新不会改本地动作。
- AppleProxy / Instagram-Muse / OpenAI 导入后**必须手动指定具体节点**。留 Default 会降到最低层被其它规则压过；选通用 PROXY 会走默认节点（FRA），不是 US。
- AppleDirect 与 AppleProxy 同为自定义层时，更具体的直连域名（如 `a1.mzstatic.com`、`itunes.apple.com`）优先于 AppleProxy 的宽后缀（`mzstatic.com`、`apple.com`），顺序不用调。
- AppleDirect 里 `itunes.apple.com`、`music.apple.com`、`store.apple.com` 直连是有意的：App Store 地区由 Apple ID 账号区域决定，不受出口 IP 影响，直连还能走国内 CDN。

## 完整配置（自定义规则集就这些，不要再叠）

| 规则集 | 动作 |
| --- | --- |
| Lan（本仓库） | DIRECT |
| AppleDirect（本仓库） | DIRECT |
| AppleProxy（本仓库） | US 节点 |
| Direct-1 / Direct-2（本仓库） | DIRECT |
| CN-CIDR（本仓库） | DIRECT |
| Instagram-Muse（本仓库） | SJC 节点 |
| EMBY（个人） | 按原样 |
| OpenAI（本仓库，可选） | US 节点 |
| Talkatone（本仓库） | SJC 节点 |
| Migu（本仓库） | JP 节点 |

自带服务规则保持原样指定出口（Telegram / X / TikTok / ChatGPT → US，YouTube → SG，Spotify → TW，Google / Netflix / Claude → 默认），自带国家分流选中国，默认节点 FRA。

迁移时把旧的 rule-26r.pages.dev 版 AppleDirect / AppleProxy 删掉，换成本仓库订阅，避免同名规则集重复、来源混乱。

## 来源

- AppleDirect / AppleProxy：由 Repcz/Tool 的 Egern AppleCN / AppleProxy 转换并精简（精确域名转后缀；AppleProxy 移除中国区域名与过宽的 `akadns.net`、`crashlytics.com`；Apple 中国 IP 段归入 AppleDirect）。
- Instagram-Muse / OpenAI：由 bsghr/egern-rules 自建规则转换（ASN 规则 Anywhere 不支持，已省略）。
- Talkatone：由 Repcz/Tool 的 Egern Talkatone 精简转换。Migu：单条后缀，与 Egern 配置一致。
- Direct / CN-CIDR：Loyalsoldier Surge 规则由 `convert.py` 每日北京时间 07:00 自动转换（GitHub Actions），配置在 `rules.yml`。
- Lan：私有地址段与本地后缀，手写。
