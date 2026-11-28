# surge-kit 备份包（手机上传版）

结构已拍平，方便在手机浏览器分批上传：
- `modules/` — 275 个 .sgmodule
- `scripts/` — 112 个 JS 脚本（平铺，模块里的 script-path 已对应改好）

基准地址：https://raw.githubusercontent.com/Valiumlove/surge-kit/main
换仓库名时需整体替换模块里的这串地址。

2 个上游已 404 的脚本不在包内（replace-body.js、mobileconfig-gateway.js），相关模块保留原地址。
Loon 内置改包条目在 Surge 无对应，已在模块中注释保留，详见转换报告。
