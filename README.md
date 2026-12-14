# 3x-ui · Mihomo 自动分流

适用于同一出口提供多种协议、其中部分线路偶尔无法连接的场景。**日常使用先选精简版**。需要单独调整某个应用，或希望拦截广告时，选全功能版。

| 版本 | 复制链接地址填入 3x-ui | 默认行为 |
| --- | --- | --- |
| 精简版 | [lite.yaml](https://raw.githubusercontent.com/Tinsiag/3x-ui-mihomo/main/lite.yaml) | 仅一个自动测速组。局域网、国内域名和已知国内 IP 直连，其他流量自动优选。 |
| 全功能版 | [full.yaml](https://raw.githubusercontent.com/Tinsiag/3x-ui-mihomo/main/full.yaml) | 共用一个测速组，按应用分流，支持指定协议、直连和广告过滤。 |

## 接入 3x-ui

1. 确认三个协议都在**同一条 Mihomo 订阅**里，节点名互不相同，且不与策略组重名。规则会纳入订阅中的所有实际节点，不按地区名称过滤。
2. 在 3x-ui 的订阅设置中启用 Clash / Mihomo 和全局路由规则，选择远程 URL，填入上表中的**一个**链接并保存。无需开启远程 DNS 覆盖。全局设置可能影响其他订阅用户，切换前请保留原配置。
3. 在 Mihomo 客户端中更新原来的面板订阅，选择**规则模式**。上表链接只包含路由，节点由面板提供。旧版 Clash 兼容订阅可能忽略自定义规则。
4. 展开「自动优选」，检查三个协议是否齐全，手动触发一次测速。保留自动状态。若客户端记住旧选择，请把应用组切回「自动优选」，并取消测速组内的手动固定。

## 自动切换如何工作

两版使用相同的 `url-test`。每 60 秒通过各协议请求 `https://www.gstatic.com/generate_204`，预期 HTTP 204，超时 5 秒。空闲时也测速。延迟容差为 0 毫秒，让新连接优先使用最近一次探测成功且延迟最低的协议。短时间内多次拨号失败也可触发重新检查。

例如，A、B、C 分别为 180 ms、超时、220 ms 时选 A。下次 A 超时且 B 恢复至 160 ms 时，若 C 仍为 220 ms，则选 B。已建立的连接可能需要重连。

- **所有协议都超时**时，检查服务器、网络和探测网址。同一台服务器整体故障时，需要另一个可用出口。自动组没有配置直连备用。
- **只有个别网站打不开**时，测速成功仅代表该探测地址可达，不能保证特定网站、UDP 或流媒体可用。可用全功能版为该应用单独指定协议。
- **看不到自动组**时，确认面板能访问 Raw 链接，且客户端更新的是完整 Mihomo 订阅。如果面板保留了默认 `PROXY` 组，规则模式下无需操作它。
- **提示找不到 GEOSITE 分类**时，更新 Mihomo 内核和 MetaCubeX 的完整 GeoSite、GeoIP 数据。两版均依赖客户端地理数据，不更改 DNS、TUN 或监听端口。

## 全功能版的分组

| 用途 | 可单独调整的策略 |
| --- | --- |
| AI 与开发 | ChatGPT、Claude、Gemini、其他 AI、GitHub、开发工具、学术资源 |
| 通讯与社交 | Telegram、Discord、WhatsApp、Instagram、Facebook、X、Reddit |
| 视频与音乐 | YouTube、TikTok、Netflix、Disney+、其他影视、Twitch、Spotify |
| 游戏与平台 | Steam、其他游戏、PayPal、OneDrive、微软、苹果、谷歌、网络测速 |
| 其他 | 广告过滤、其余流量 |

广告过滤默认选 `REJECT`，遇到误拦时改为 `PASS` 即可继续匹配后续规则。哔哩哔哩及已识别的 Steam、微软、苹果国内服务优先直连。其他应用组默认选「自动优选」，手动指定节点后该组将固定使用所选节点。

[3x-ui 订阅说明](https://github.com/MHSanaei/3x-ui/blob/main/docs/content/docs/en/config/subscription.mdx) · [Mihomo 自动测速](https://wiki.metacubex.one/config/proxy-groups/url-test/) · [MetaCubeX 地理数据](https://github.com/MetaCubeX/meta-rules-dat)
