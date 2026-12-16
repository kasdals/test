# kasdals/test

个人自用的 Mihomo rule-provider 文件。

- `direct.txt` — 直连白名单（classical，RULE-SET,dr）
- `sg.txt` — bot 组规则（classical，RULE-SET,sg）
- `Google.txt` — Google 定制规则（classical，RULE-SET,custom-google）

配置里用 `https://fastly.jsdelivr.net/gh/kasdals/test@main/<file>` 引用（路由器上 raw.githubusercontent.com 无法下载）。
修改后 jsDelivr 可能缓存旧版本，可等待缓存过期，或在 URL 后加上 `?v=YYYYMMDD` 强制刷新。
