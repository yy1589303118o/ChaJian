# Mesl 自定义规则备份

`custom_rules.json` 是 Mesl（mihomo 内核）「自定义规则」的导出备份，只包含分流规则，不含任何节点、订阅或账号信息。

## 内容

- **番茄小说拦截**：来自 Shadowrocket 模块 `[Rule]` 段的 22 条域名 / IP 规则（目标 REJECT）；
- **OKX + Cloudflare 直连**：OKX 主站、API、WebSocket 及 CloudFront / Cloudflare 相关域名走 DIRECT。

## 怎么恢复

1. 完全退出 Mesl（任务栏托盘右键退出）；
2. 先备份现有的 `custom_rules.json`；
3. 把本目录的 `custom_rules.json` 复制到：

```text
%APPDATA%\cloud.mesl\mesl_lite\custom_rules.json
```

4. 重新打开 Mesl，在「分流规则」里确认自定义规则已出现在最上面。

> 路径里的 `%APPDATA%` 就是 `C:\Users\你的用户名\AppData\Roaming`。
