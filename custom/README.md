# 家庭 OpenClash 模板维护

[ClashMainConfig.ini](../cfg/ClashMainConfig.ini) 是家庭订阅转换模板。路由器更新订阅后才会生成配置；不要把 INI 当成运行 YAML 上传。仓库 [README](../README.md) 与 Wiki 的其余方案是上游通用参考。

## 修改与验收

1. 在仓库根目录运行 `python3 -I custom/check.py`。新增或修改节点筛选正则时，用真实格式的正反样例核对。改名、删组后搜索旧引用并确认受影响的候选链。
2. 检查差异，只保留本次需要的模板与自定义规则改动。若检查器不支持新语法，先扩展检查器并验证它能拒绝错误输入。
3. 生产应用会短暂中断代理。按当次授权提交、推送、更新订阅。若已确认设备脚本与当前订阅匹配，可用 `ssh wrt 'sh /root/oc-quick-update.sh'` 刷新源配置并重启 OpenClash。默认哨兵是 `WireGuard`；哨兵通过不能验证规则或链序。若拿到旧模板，分别查转换后端缓存和 CDN 缓存。
4. 从运行控制器核对分组、成员顺序、默认选项与规则。从家庭网络复验关键业务的实际分流与出口。刷机或换机时，先把设备脚本或私有备份与仓库副本对照；两个本地更新脚本均与当前设备版本不同。

## 模板语法

- `ruleset=组名,来源[,间隔秒]` 按顺序匹配。模板检查器限制 64 条。内联来源用 `[]GEOSITE,名` 或 `[]GEOIP,名[,no-resolve]`；唯一的 `[]FINAL` 放最后。规则生成与覆盖开关保持启用。
- 策略组语法为 `` custom_proxy_group=组名`类型`成员...`[测试URL`interval[,timeout][,tolerance]] ``。类型可选 `select`、`url-test`、`fallback`、`load-balance`。`[]组名` 引用另一组，`[]DIRECT` 直连；也可用正则筛选节点。
- `select` 默认首项，`fallback` 取首个健康候选，连通性通过不表示平台可用。常见测试参数为 `url-test: 300,,50` 和 `fallback: 300,5`。变更候选链前，确认该业务是否允许直连或更换出口。

## 自定义规则源

规则放在 [custom/rule](rule/)，文件用 UTF-8、无 BOM 和 LF。现有 `CN_Verified_Direct.list` 是 Surge 语法，每行一条规则，`#` 开头为注释；在模板中直接引用，不加类型前缀。现有 Telegram、容器与社交 IP 文件使用经典格式 YAML，在模板中用 `clash-classic:` 引用。

纯域名或地址集分别用 `clash-domain:` 或 `clash-ipcidr:`，文件须为对应类型的 YAML 或 MRS。IP 规则默认加 `no-resolve`，避免仅为命中规则触发 DNS 查询。远程源的尾部数字是更新间隔秒数。新增引用时按实际转换产物核对，避免把经典格式 YAML 当纯域名集或把 Surge 列表加上 YAML 前缀。
