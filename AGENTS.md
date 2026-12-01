# OpenClashConfig 维护约定

从[定制模板维护](custom/README.md)进入。家庭唯一现用的订阅转换模板是 [ClashMainConfig.ini](cfg/ClashMainConfig.ini)，现网策略见[家庭网络拓扑](../网络拓扑.md)，设备验收与恢复见 [RUNBOOK](../RUNBOOK.md)。

- 保持 Aethersailor 上游 Custom_Direct/Proxy、Steam_CDN、Port_Direct 来源。新增家庭规则用 `custom/rule/`；通用 Wiki、归档资源与发布流程按上游边界维护。
- 美国固定业务保持 DIA 同一出口；Lite20 是 Google 的独立备用。完整优先级见家庭拓扑。不要把退役线路或旧 MagicPanel 配置恢复为当前策略。
- 文档维护不触发模板发布或设备更新。模板生产应用按用户当次授权执行；不顺带改 cron、内核锁、Dropbear、防火墙或网络。已发布的订阅转换模板、源 YAML、运行 YAML 分别验收。
- 交付说明列出实际变更、已验证的范围与剩余影响。订阅、控制器密钥和完整生产输出留在私有环境。
