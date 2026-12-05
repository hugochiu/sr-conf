# sr-conf

面向中国大陆日常使用的 Shadowrocket 分流配置：国内直连，AI、GitHub、Google、社交和流媒体分别分流，其余流量默认使用 Shadowrocket 内置 `PROXY` 策略。

## 导入

在 Shadowrocket → 配置 → 添加配置，粘贴：

```text
https://raw.githubusercontent.com/hugochiu/sr-conf/main/shadowrocket.conf
```

下载并启用配置，将全局路由设为「配置」。配置不提供节点，首次使用时在「默认代理」保持 `PROXY`，并开启首页 → 全局路由 → 启用回退。需要固定出口或排障时，可切换到「手动节点」或地区组；需要配置内故障转移或按延迟自动选路时，再切换到对应策略。

- Apple 默认直连，Apple Private Cloud Compute 的 `apple-relay.cloudflare.com`、`apple-relay.fastly-edge.com`、`cp4.cloudflare.com` 显式走「默认代理」；App Store API 域名 `itunes.apple.com`、`apps.apple.com` 仍优先走「默认代理」，图片等静态资源域名 `mzstatic.com` 直连。Microsoft 默认直连，AI、GitHub 等默认跟随「默认代理」。
- 默认 `PROXY` 使用首页当前节点；「启用回退」负责实际连接失败时切换其他可用节点。「故障转移」每 60 秒按可用性切换，「自动节点」每 300 秒按延迟选择，两者都只在手动切换到对应策略时生效。所有地区组和「手动节点」仍保留为人工覆盖。
- 自动检测使用 `http://www.gstatic.com/generate_204`，只能验证节点到该地址的连通性，不能保证某个 AI、流媒体或其他服务一定具备访问资格。
- AI 服务可单独选择适用地区的节点；分流不保证节点具备服务访问资格。
- 没有某地区节点时，不要选择该空组。已保存的客户端选择可能覆盖配置初始值。

## 规则顺序

个人精确例外 → 小范围广告域名 → 服务专属规则（Apple PCC 与 App Store API 代理、mzstatic 直连，优先于 Apple 大类）→ 国内规则及中国 IP → 默认代理。

广告过滤默认开启，仅列出少量明确的广告平台域名，不加载大型广告库。它不能清除所有广告，也不承诺零误伤；推广链接、奖励广告可能受影响。出现异常时将「广告过滤」切到 `DIRECT` 对比，再按日志添加准确域名例外。此开关只影响本配置中的广告域名。

配置不启用 MITM、脚本或 URL 重写，不修改 STUN 响应，不继承原模板的个人站点和成人内容分组。IPv6 默认开启，`prefer-ipv6 = true` 优先使用 IPv6 地址；网络或目标不支持 IPv6 时仍可使用 IPv4。优先策略在部分 IPv6 质量不佳的网络中可能增加连接延迟。

DNS 主解析与直连解析均使用阿里和腾讯 DNSPod 的 DoH，并通过 `#no-h3` 禁用 HTTP/3 自动升级；当 DoH 失败或超时时，`fallback-dns-server` 尝试阿里、腾讯的普通 UDP DNS（`223.5.5.5`、`119.29.29.29`）。这样可以提供不同传输协议的解析路径，但不能解决成功解析 IP 后的 TCP 连接超时。UDP 回退是明文查询，可能暴露查询域名或受到 DNS 污染；回退时机和空答案行为仍需在 iOS 实测。DoH 加密到解析器的传输，不代表所有应用的 DNS 均经代理，也不能保证无污染或无泄漏。此配置保留 IPv6 支持；是否改善应用加载需在实际网络中验证。中国 IP 兜底需要解析域名，因此没有加 `no-resolve`。未被国内规则或中国 IP 命中的流量会走默认代理。

## 更新与验证

服务规则引用 blackmatrix7 的远程列表，经 jsDelivr 获取；CDN 可能有更新延迟。主文件短不代表展开后的规则少。上游更新可能改变匹配行为，更新后应检查常用服务。

```sh
python3 scripts/check.py
```

GitHub Actions 会在 PR、每周一 10:17（北京时间）及手动触发时执行同一检查，以发现配置或上游规则变化造成的回归。

检查脚本仅使用 Python 标准库和 curl，验证组引用、循环、默认选择、节点过滤、远程列表可下载且内容可识别，以及代表性域名的静态命中。它会下载全部引用列表，网络不可用会失败；它不模拟 Shadowrocket 的 DNS、IP、模块及 SNI 匹配，不替代 iOS 实测。

检查脚本也会确认「自动节点」和「故障转移」存在，并确认「默认代理」默认指向内置 `PROXY`，避免规则请求绕过首页节点和「启用回退」而固定使用配置内策略组。

导入后检查：远程规则加载无错误、国内网站直连、AI/GitHub 使用预期节点、局域网设备可用。遇到异常先看 Shadowrocket 连接日志中的命中规则。

主配置远程更新会覆盖本地修改，长期个人例外应修改仓库中的配置。

## 来源

- 结构参考 [sydneygao/JJ-shadowrocket-config](https://github.com/sydneygao/JJ-shadowrocket-config)，保留 MIT 版权声明。
- 服务与国内规则：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)，通过远程引用使用，规则版权及使用条款以其上游为准。

本仓库不存放节点、机场订阅 URL、密码或证书。
