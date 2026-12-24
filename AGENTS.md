# AGENTS.md

本项目存放 iOS / macOS 网络代理客户端的**完整配置文件**及配套的安全防护测试指南，覆盖 Shadowrocket、QuantumultX、Loon、Stash 四个客户端。没有构建、依赖或自动化测试，所有改动都是手工编辑配置文本。

- 仓库：`github.com/SeekMo/network-proxy-config`
- 同级目录 `../network-proxy-resource` 是配套的资源仓库（规则、模块、插件、覆写），有自己的 AGENTS.md；本项目只负责客户端主配置。
- 回复与文档均使用中文。

## 目录结构

```
Shadowrocket/config.conf   [段名] 格式
QuantumultX/config.conf    [段名] 格式（段名小写，如 [filter_local]）
Loon/config.lcf            [段名] 格式
Stash/config.yaml          Clash 系 YAML，缩进敏感
<客户端>/README.md         该配置的「安全防护测试指南」
```

## 四份配置的共同设计

四份配置目标一致：按规则分流，同时防止 DNS 泄露、WebRTC（STUN）泄露、IPv6 泄露。修改一份配置时，通常要判断其它三份是否需要同步修改，并核对各 README 中的差异对照表。

- **策略组名称四端一致**：`PROXY`、`AI服务`、`谷歌服务`、`苹果服务`、`微软服务`、`Telegram`、`Twitter`、`Facebook`、`TikTok`、`哔哩哔哩`、`YouTube`、`其它流媒体`、`PayPal`、`调控线路`、`兜底线路`、`静态住宅或ISP`、`个人VPS_01/02`、各地区节点组等。改名需四端同步（加密货币组在 Shadowrocket 叫 `CryptoCurrency`，Stash 叫 `数字加密`）。
- **防 DNS 泄露**：IP 类规则（`GEOIP`、`IP-CIDR`、IP 规则集）一律加 `no-resolve`，避免域名请求触发本地解析；QuantumultX 不支持 `no-resolve`，改用 `host-keyword, ., 兜底线路` 在域名阶段接住未收录域名。代价是未收录的国内小站会走代理，需要时单独加 `DOMAIN-SUFFIX,域名,DIRECT`。
- **不使用 Fake-IP 的域名列表**四端内容保持同步：Shadowrocket `always-real-ip`、QuantumultX `dns_exclusion_list`、Loon `real-ip`、Stash `dns.fake-ip-filter`。
- **WebRTC 防护的默认模式与「通话模式」**：默认拦截或伪装 STUN；需要通话时按注释切换到通话模式（配置中搜索「通话模式」，`[General]` 与规则段各有一处配套说明）。各端实现不同：
  - Shadowrocket：`stun-response-ip` 返回假 IP
  - QuantumultX：`udp_drop_list` 丢弃 STUN / QUIC
  - Loon：`disable-stun = true` + `disable-udp-ports`
  - Stash：规则顶部 `PROTOCOL,STUN,REJECT` / `PROTOCOL,QUIC,REJECT`，通话模式只需放开一行 `PROTOCOL,STUN,兜底线路`
- **检测站规则**：`browserleaks.com`、`ipleak.net`、`ip.sb` 等 20 条检测站规则（按泄漏、指纹环境、IP 纯净度、归属地、IPv6 分五组）四端一致，显式指向 `兜底线路`，且必须放在会把它们分到直连的规则集（如 China 域名集）之前，否则测试结果失真。更全的 IPGeo 规则集四端都放在「其它流媒体」（Porn）之后、China 之前（须在 Talkatone 之后，两者都含 `ip-api.com`），默认不启用（Shadowrocket、Stash 注释屏蔽，Loon、QuantumultX 为 `enabled = false`），需要时再开启。IPGeo 收录了 `httpbin.org`，启用后会命中它，检验「未收录域名」走向时用 `httpbingo.org`。
- **HTTPDNS 拦截**四端统一使用 `network-proxy-resource` 的 BlockHttpDNS：Shadowrocket 模块、Stash 覆写需在 App 中手动添加，Loon 插件写在配置中，QuantumultX 重写写在配置中。四端规则段都有 BlockHttpDNS 规则：前三者的模块 / 插件 / 覆写已含其全部条目，规则保持屏蔽备用；QuantumultX 重写不能包含分流规则，规则须保持启用，并保留 `inserted-resource=true`，否则国内 IP 会先命中本地 `geoip, cn`。引用的外部资源中 IP 规则若缺 `no-resolve` 会造成 DNS 泄露。
- 配置文件头部的注释列出参考来源、可选的外部模块 / 插件 / 覆写链接（按「会员解锁 / 广告净化 / 网页优化 / 功能增强」分组）。新增或删除外部资源时更新这部分注释。

## 规则顺序（修改规则前必读）

各客户端的匹配优先级不同，同样的规则顺序在不同客户端结果不同：

| 客户端       | 优先级                                                                                         |
| ------------ | ---------------------------------------------------------------------------------------------- |
| Shadowrocket | 从上到下                                                                                       |
| QuantumultX  | 「分流匹配优化」开启时先按规则**类型**分档，同档内才看本地 / 远程；配置依赖该开关保持开启       |
| Loon         | 域名类先于 IP 类；来源优先级 本地 > 插件 > 订阅，同来源内从上到下                              |
| Stash        | 严格从上到下；覆写（`.stoverride`）的 `rules` 插入到本配置所有规则之前                          |

AI 规则中 Google AI（`AI/Google`）走「谷歌服务」、xAI（`AI/xAI`）走「Twitter」，其余走「AI服务」；AI 总规则包含两者的域名，故四端都必须把这两个规则排在 AI 总规则之前。

Global 规则（`Global_Domain`、`Global_IP`）四端统一屏蔽：条目多（约 3 万条），且未命中的请求本就由末尾的兜底规则走「兜底线路」，结果相同。

四端的子品牌规则集都必须排在公司级规则集之前（如 `youtube` 在 `google` 前、`github` 在 `microsoft` 前），否则会被公司规则集截走。各 README 附录「分流规则匹配与 DNS 解析过程」有详细推演。

## 测试指南（README.md）

每个客户端的 README.md 是手写的「安全防护测试指南」，不是脚本生成。结构基本一致：与其它客户端的关键差异表 → 已知问题与限制 → 测试前准备 → 分步测试（规则、DNS 泄露、WebRTC、IPv6、通话、日常回归）→ 注意事项 → 测试进度与结果 → 待办清单 → 附录。

- 修改配置中与防护相关的行为（DNS、STUN、IPv6、规则顺序、检测站规则）时，同步更新对应 README 的差异表、已知问题、预期结果；如果改动影响到差异对照，其它客户端 README 中的对照表也要更新。
- README 中引用的配置行号、条目数（如 `real-ip` 条数、HTTPDNS 规则数）要与实际一致。

## 校验

没有自动化测试，最终效果需在客户端内按 README 的步骤验证。本地能做的只有语法层面的检查，例如 Stash YAML 是否可解析：

```bash
python3 -c "import yaml; d=yaml.safe_load(open('Stash/config.yaml')); print(len(d['rules']), len(d['proxy-groups']))"
```
