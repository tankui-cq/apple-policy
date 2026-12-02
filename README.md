# Quantumult X 规则列表

本仓库兼作自己的 QX 规则中心（仓库名仍是 `apple-policy`，改名会破坏已引用的 jsDelivr 地址）。每份清单一个文件，自带策略列。

| 文件 | 内容 | 条数 |
|---|---|---|
| `Apple.list` | 第 1 段 Apple 智能 35 条；第 2 段大流量 29 条直连；第 3 段其余 Apple 域名 1782 条 | 1846 |
| `Custom.list` | 自定义规则：直连例外、指定走节点、ChatGPT/Copilot 兜底、Hijacking 误伤厂商站 32 条、AWAvenue 误伤淘宝功能域名 6 条 | 46 |
| `ClashMi/clashmi-override.yaml` | Clash Mi 自定义覆写：同一套分流的 Clash 版（订阅只管节点，规则钉在覆写里） | 23 组 / 19 规则集 / 1933 条规则 |

## 三段，顺序即优先级

| 段 | 策略 | 放什么 | 为什么 |
|---|---|---|---|
| Apple 智能 | `🍎 Apple 智能`（默认美国） | Siri 后端、ChatGPT 扩展、Private Relay、**地区判定**（`gs-loc*` / `configuration` / `bag.itunes` / `gspe*`） | 只有出口在支持地区，Siri 里才出现 ChatGPT；地区判定放这段是为了与「苹果服务」组的选态解耦——服务组手动切 DIRECT 时地区判定不再跟着掉回 CN |
| 大流量 | `DIRECT` | App Store 下载、系统更新、Xcode、Apple Music、iCloud 云盘/备份、地图瓦片 | 走代理会白烧节点流量，下载还会被节点带宽卡住 |
| Apple 服务 | `🍎 苹果服务`（默认美国） | 其余全部 | 推送、账户、商店 API 流量小；留在同一出口最省事 |

`DIRECT` 写在第三列，不需要额外的策略组。

## 为什么是一份

上游 `Apple.list` 有一条 `HOST-SUFFIX,apple.com`，它覆盖 `Apple-AI.list` 里的所有 `*.apple.com`。如果拆成多份文件，谁先命中谁生效，而 QX 对远程清单的先后顺序并不可靠——服务清单排在前面时，`gspe1-ssl.ls.apple.com` 会被直连（`https://gspe1-ssl.ls.apple.com/pep/gcc` 返回 `CN`）。

合成一份后，规则在文件内的顺序是确定的：Apple 智能 → 直连 → 服务。

## 引用

```ini
[filter_remote]

https://cdn.jsdelivr.net/gh/tankui-cq/apple-policy@main/Apple.list, tag=Apple, update-interval=86400, opt-parser=true, enabled=true
https://cdn.jsdelivr.net/gh/tankui-cq/apple-policy@main/Custom.list, tag=自定义, update-interval=86400, opt-parser=false, enabled=true
```

**不要加 `force-policy`**，策略由文件第三列决定。策略组名需与文件里一致：`🍎 Apple 智能`、`🍎 苹果服务`、`🤖 AI Platforms`、`节点选择`；`DIRECT` 是 QX 内置策略。

## Custom.list

放不进第三方清单的零散规则，按段落分：

| 段 | 例子 | 说明 |
|---|---|---|
| 直连例外 | `3.cn` | 京东推送短链，主站 `jd.com` 已在「国内网站」清单 |
| 指定走节点 | `exitgames.com`、`bnbstatic.com` | 默认会被「国外网站」接走，钉死到 `节点选择` |
| ChatGPT/Copilot 兜底 | `chatgpt.com`、`openai.com`、`copilot.microsoft.com` | 主清单失效时仍有固定出口 |

新增规则只改这个文件，QX 里「更新配置」就能生效，不用重新导入配置、不用换文件名。

策略组、`FINAL`、私网 IP 仍然只能写在配置里——QX 没有 `[policy_remote]`，而且清单拉取失败时私网规则会一起消失。

走 jsDelivr 是因为 `raw.githubusercontent.com` 在国内不稳定，仓库需要保持 public。

## Clash Mi 覆写

`ClashMi/clashmi-override.yaml` 是同一套分流的 Clash Mi 版：**订阅只负责提供节点，策略组和规则全部固定在覆写里**，订阅刷新、换机场都不会冲掉规则。内容由 `QuanX-20261120-6.conf` 完整转换（23 个策略组、19 个远程规则集、1933 条规则、DNS）。

```ini
设置 → 核心设置 → 覆写 → ➕ → 添加配置链接
https://cdn.jsdelivr.net/gh/tankui-cq/apple-policy@main/ClashMi/clashmi-override.yaml
```

然后 `我的配置 → 编辑配置 → 核心覆写` 选中它；**「编辑配置 → 规则 / 代理组」保持为空**（内置模板覆写会把规则整段顶掉）。

Apple / Unbreak / Custom 三段在覆写里是内联的，上游更新后刷新（在仓库根目录执行）：

```bash
python ClashMi/qx2clash.py https://cdn.jsdelivr.net/gh/tankui-cq/apple-policy@main/Apple.list  --inject ClashMi/clashmi-override.yaml --marker APPLE
python ClashMi/qx2clash.py https://cdn.jsdelivr.net/gh/ddgksf2013/Filter@master/Unbreak.list  --inject ClashMi/clashmi-override.yaml --marker UNBREAK
python ClashMi/qx2clash.py https://cdn.jsdelivr.net/gh/tankui-cq/apple-policy@main/Custom.list --inject ClashMi/clashmi-override.yaml --marker CUSTOM
```

改自定义规则就直接改 `# >>> GENERATED:CUSTOM` 段，或在 `Custom.list` 里改完跑上面第三条。原理、QX 对照表、与 QX 配置的逐条差异、排错，见 `ClashMi/README.md`。

## 维护

**直接编辑 `Apple.list`**（2026-12 起不再用生成脚本，`tools/build.py` 已删除）。新域名按归属插入对应段，段落顺序即优先级：

- **段 1 Apple 智能**（`🍎 Apple 智能`）：Siri 后端、Apple 中继、地区判定三件套（`gs-loc*` / `configuration` / `bag.itunes`）——必须走美国，绝不能挪到别的段。
- **段 2 大流量**（`DIRECT`）：只放**在中国有 CDN 节点**的大流量下载域名。判定依据 [felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list) 的 `apple.china.conf`；新增前可用国内 DoH（`dns.alidns.com/resolve`）实测解析 IP 归属确认。注意 `guzzoni` / `seed*` / `probe` / `gspe*` 在 china-list 里也有国内节点，但**必须走美国**，不能进直连段。
- **段 3 Apple 服务**（`🍎 苹果服务`）：其余全部，默认美国。

历史规则（原 build.py 的约束，手工编辑时同样成立）：

- 上游 AI ← [RocM301/Apple-Rule](https://github.com/RocM301/Apple-Rule) 的 `Apple-AI.list`，2026-12 已合并其新版 `Apple AI-New` 4 条（`apple-carry-relay.cloudflare.com`、`probe.icloud.com`、`metrics.icloud.com`、`mask-api.fe2.apple-dns.net`）。
- 上游服务 ← [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 的 `Apple/Apple.list`（已归档，内容仍同类最新）。
- **不要加 `HOST-KEYWORD,siri`**：QX 开「分流匹配优化」时会被更具体的 `HOST-SUFFIX,apple.com` 压掉，Siri 后端全部直连。用 `HOST-SUFFIX,siri.apple.com` 加精确域名。
- **`apps.mzstatic.com` 不进段 1**（App Store 图标/截图，大流量，应落段 2 的 `mzstatic.com,DIRECT`）；**裸 `HOST-SUFFIX,akadns.net` 不进清单**（与微软清单同键冲突，留约 44 条精确 `HOST,xxx.akadns.net` 即可）。
- RuleGo 的 `SoftwareUpdate` 11 条（`gg` / `gdmf` / `swdownload` / `osrecovery` 等）经阿里 DoH 实测解析到美国、无中国 CDN，**不进直连段**（2026-12 核对结论）。

`tools/overlap.py` 用于统计清单间的同键重复（QuanX 文档里 Spotify 21 条 / Twitter 25 条那组数字就是它算的）。

更新后若 CDN 仍返回旧内容：

```
https://purge.jsdelivr.net/gh/tankui-cq/apple-policy@main/Apple.list
```

## 注意

- 配置文件里不要写 Apple 域名规则。`[filter_local]` 会盖过远程清单，容易导致清单不生效。
- 分流只影响路由，不改变设备的 Apple 智能资格。
