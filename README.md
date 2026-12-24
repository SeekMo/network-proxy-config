# network-proxy-config

> 网络代理客户端的完整配置文件，覆盖 Shadowrocket、QuantumultX、Loon、Stash。四份配置按规则分流，并针对 DNS 泄露、WebRTC（STUN）泄露、IPv6 泄露做了防护；每个客户端附一份安全防护测试指南，用于逐项验证防护是否生效。

## 支持的客户端

点击「测试指南」可查看该客户端与其它客户端的差异、已知问题，以及分步测试方法。

| 客户端 | 配置文件 | 配置格式 | 测试指南 |
| --- | --- | --- | --- |
| Shadowrocket | [config.conf](./Shadowrocket/config.conf) | `.conf`，分 `[段名]` | [测试指南](./Shadowrocket/README.md)（6 步） |
| QuantumultX | [config.conf](./QuantumultX/config.conf) | `.conf`，分 `[段名]` | [测试指南](./QuantumultX/README.md)（7 步） |
| Loon | [config.lcf](./Loon/config.lcf) | `.lcf`，分 `[段名]` | [测试指南](./Loon/README.md)（7 步） |
| Stash | [config.yaml](./Stash/config.yaml) | `.yaml`（Clash 系语法），缩进敏感 | [测试指南](./Stash/README.md)（7 步） |

## 配置导入地址

复制对应客户端的地址，在客户端中通过 URL 导入配置：

**Shadowrocket**

```
https://raw.githubusercontent.com/SeekMo/network-proxy-config/main/Shadowrocket/config.conf
```

**QuantumultX**

```
https://raw.githubusercontent.com/SeekMo/network-proxy-config/main/QuantumultX/config.conf
```

**Loon**

```
https://raw.githubusercontent.com/SeekMo/network-proxy-config/main/Loon/config.lcf
```

**Stash**

```
https://raw.githubusercontent.com/SeekMo/network-proxy-config/main/Stash/config.yaml
```

> [!IMPORTANT]
> 请使用上面 `raw.githubusercontent.com` 开头的地址。浏览器地址栏中带 `/blob/` 的 `github.com` 链接是网页，不是配置文件，导入时会提示配置无效。

无法访问 GitHub Raw 时，可改用 jsDelivr CDN：`https://cdn.jsdelivr.net/gh/SeekMo/network-proxy-config@main/<路径>`。CDN 有缓存，配置更新后可能需要一段时间才会同步。

## 防护设计

四份配置目标一致，但各客户端的能力不同，实现方式也不同：

| 项目 | Shadowrocket | QuantumultX | Loon | Stash |
| --- | --- | --- | --- | --- |
| 加密 DNS | doh.pub、AliDNS（DoH），备用 DNS 同为加密 | doh.pub、AliDNS（DoH），没有加密备用 DNS | DoH + DoQ 并发查询，失败时回落明文 DNS | doh.pub、AliDNS（DoH）并发，不回落明文 |
| 防止 IP 规则触发解析 | IP 类规则加 `no-resolve` | 不支持 `no-resolve`，改用 `host-keyword, .` 兜底 | IP 类规则加 `no-resolve` | IP 类规则加 `no-resolve` |
| WebRTC / STUN | `stun-response-ip` 返回假 IP | `udp_drop_list` 丢弃 STUN | `disable-stun` 丢弃 STUN | `PROTOCOL,STUN,REJECT` 规则拦截 |
| QUIC | `block-quic = all-proxy` | `udp_drop_list` 丢弃 QUIC | `disable-udp-ports = 443,80` | `PROTOCOL,QUIC,REJECT` 规则拦截 |
| IPv6 | `ipv6 = false` | `no-ipv6` | `ip-mode = ipv4-only` | App 内开关，配置文件无对应项 |
| 规则优先级 | 从上到下 | 先按类型分档，同档内再看本地 / 远程 | 域名类先于 IP 类；本地 > 插件 > 订阅 | 严格从上到下，覆写规则插在最前 |

> [!TIP]
> 各客户端测试指南的「关键差异」一节有更完整的对照，附录还推演了分流规则匹配与 DNS 解析的过程。

## 使用方法

按「[配置导入地址](#配置导入地址)」通过 URL 导入配置，或下载后导入本地文件。导入后需自行添加节点订阅，并按配置文件顶部的注释完成 HTTPS 解密证书、GeoIP 数据库等设置。

## 通话模式

默认模式会拦截或伪装 STUN，部分音视频通话（Google Meet、网页版 Discord、FaceTime、Telegram / WhatsApp 等）可能无法建立 UDP 直连。需要通话时，按配置中「通话模式」的注释切换，通话结束后改回：

| 客户端 | 切换方式 |
| --- | --- |
| Shadowrocket | 注释 `[General]` 中的 `stun-response-ip` 两行，放开 `[Rule]` 中「通话模式配套」规则 |
| QuantumultX | 改 `[general]` 中的 `udp_drop_list`，放开 `[filter_local]` 中「通话模式配套」规则 |
| Loon | 切换 `[General]` 中的 `disable-udp-ports`、`disable-stun`，放开 `[Rule]` 中「通话模式配套」规则 |
| Stash | 只放开 `rules:` 中的 `PROTOCOL,STUN,兜底线路` 一行 |

## 目录结构

```
Shadowrocket/      config.conf + 测试指南 README.md
QuantumultX/       config.conf + 测试指南 README.md
Loon/              config.lcf  + 测试指南 README.md
Stash/             config.yaml + 测试指南 README.md
```

## 说明

- 四份配置的策略组名称保持一致（`AI服务`、`谷歌服务`、`调控线路`、`兜底线路` 等），修改时通常需要同步其它客户端。
- 未被规则集收录的国内小站会走代理，这是 `no-resolve` 防 DNS 泄露的代价，遇到时为其单独添加直连规则即可。
- 分流模式下，网站可以嵌入一个走直连的资源，把真实 IP 与你的访问关联起来，这是分流代理的固有特性，只有全局代理能规避。
- 配套的分流规则、模块、插件、重写、覆写等资源见 [network-proxy-resource](https://github.com/SeekMo/network-proxy-resource)。
- 问题反馈与建议请提交 [Issue](https://github.com/SeekMo/network-proxy-config/issues)。
