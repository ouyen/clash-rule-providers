# 手机 Mihomo 分流

`routing.yaml` 是配置片段，包含完整、有顺序的 `rules`、对应 `rule-providers`、进程查找设置和 AI DNS 策略。将这些字段合并到已有完整配置；`dns.nameserver-policy` 只追加这里的两项，其他 DNS 设置保留。这个文件不是节点订阅，不能作为完整配置单独导入。

需要已有策略组 `PROXY`、`AI`、`Claude`、`Telegram`、`Apple`、`Spotify`、`巴哈姆特`，以及原有 `ZeroTier` 出站。完整私密配置另行提供，不包含在这个目录。

## 顺序与匹配

1. Claude 进程的 UDP 拒绝规则，以及 Claude、AI、巴哈姆特、Telegram 的进程规则。
2. Claude 域名的 UDP 拒绝规则，以及 Claude、AI 域名规则。
3. ZeroTier、局域网、专用应用、个人分流规则和国内直连规则。
4. 其他连接交给 `PROXY`。

进程使用 `PROCESS-NAME-WILDCARD,*关键词*`，删除已被通配覆盖的精确名称和 `.exe` 变体；保留不含 Gemini 关键词的 Android 包名 `com.google.android.apps.bard`。Mihomo 没有 `PROCESS-NAME-KEYWORD`；这里不用 `PROCESS-NAME-REGEX`，对常见大小写分别列出规则。域名使用 `DOMAIN-KEYWORD` 和必要的 `DOMAIN-SUFFIX`。进程匹配需要客户端提供进程名或 Android 包名；无法识别时继续用域名分流。进程规则优先意味着已命中的 AI 进程不会再按 Claude 域名改分组。没有做性能基准，不承诺通配匹配一定快于正则。

`ai-process.yaml`、`claude-process.yaml`、`ai-domains.yaml`、`claude-domains.yaml` 提供 `behavior: classical` 的 HTTP rule-provider payload。主配置通过 RULE-SET 引用它们；DNS 复用同一份域名规则集，不重复列出 AI 域名。完整顺序以 `routing.yaml` 为准，尤其不要遗漏 Claude UDP 规则。

## 完整配置的组约定

- PROXY 默认 `wallesspku`，另可选 `vps`、`vpsh3`、`walesspku2`、`WARP`。
- AI 默认 `vps`，也可手动选择 `WARP`。
- Claude 每项均为“所选前置 → 固定家宽 SOCKS5 落地”。家宽连接通过节点的 `dialer-proxy` 指定前置，不提供绕过家宽的选项。链路仅启用 TCP，匹配 Claude 的 UDP 被拒绝。
- VPS / VPS H3 保留原 CF IP 节点；H3 组额外提供明确标注的 TCP/TLS 直连备用。
- 独立 `WARP` 组复用归档的 8 个 MASQUE 入口：日本入口及备用、Zero Trust 官方入口、新加坡入口、个人 WARP 官方 IPv4/IPv6 入口；默认 `JP-A-QUIC`。名称中的地区代表历史测试结果，不保证当前落点。设备私钥和完整节点配置仅保存在私密配置中。
- Claude 新增 `家宽 via WARP`：WARP 仅作前置，最终出口仍为固定家宽。
- Telegram、Apple、Spotify 均可选择这五种入口；Spotify 默认直连。
- 巴哈姆特仅使用第二份订阅 `walesspku2` 的香港、台湾节点，通过节点名称筛选，不包含 PROXY、VPS、WARP 或 DIRECT。两份订阅属于同一机场，第一份继续供 PROXY 日常选择；巴哈姆特不重复展示第一份订阅节点。无匹配节点时拒绝连接。
- `bahamut-group.yaml` 提供这个组的配置片段，按名称合并到 `proxy-groups`，不要替换其他组。筛选仅依据节点标注，不保证实际地区或解锁能力。

原有 `direct.yaml`、`proxy.yaml`、`spotify.yaml`、`bahamut.yaml` 继续通过 HTTP rule-provider 更新。`routing.yaml` 是配置片段，不是 HTTP rule-provider 的 payload；修改其规则顺序后，需要重新合并完整配置并在手机更新配置。

文档：[Mihomo 路由规则](https://wiki.metacubex.one/config/rules/)。

## 私有节点 provider

完整主配置通过私有分享服务拉取四份 `proxy-providers`：`vps-nodes`（39 项）、`vpsh3-nodes`（34 项）、`warp-nodes`（8 项）、`residential-nodes`（5 条家宽链路）。对应策略组用 `use` 引用，原来的节点参数和顺序保留。两份机场订阅仍由各自订阅源更新。

私有 provider 使用 `proxy: ZeroTier` 拉取；主配置内仅保留原 ZeroTier 出站，用于首次引导，避免循环依赖。手机需要能通过该 ZeroTier 身份访问分享主机。没有本地缓存且分享主机不可达时，这些组不会提供可用节点；更新节点列表无需再修改主配置。私有节点文件和 ZeroTier 身份不上传 GitHub。

AI 的四份规则 payload 每小时自动更新；如果修改主配置的规则顺序或组结构，仍需在手机更新主配置。
