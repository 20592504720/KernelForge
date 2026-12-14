# P3/W04上下文整改三份JSON实收及A1限定复核

- ID：A1-TL-20261214-002
- 记录方：A1；事件日期：2026-12-14（当前接收/治理日期，未推定具体历史发生时刻）；登记UTC：2026-12-14T01:48:07.644Z
- 固定远端基线：edd1810ac15f10d86e6636bb6378077ef9a408f7
- 状态：CONTEXT_RECEIPTS_MATCH_LIMITED_REVIEW_CREDENTIAL_OPEN_CONDITIONAL_WAIT

## 实收与核验范围

A1实收并重算3份JSON：CURRENT_R03_P3_CONTEXT_W04_V001.json 8303B/c346aef8b76c6f6d8e3bcf5bb7524269724cf2cc89da4dcb601f39593e79604d；AFTER.json 8829B/475cd2ad62c4bca7d992290f3acd8064c3d2f12c3c693927a2b66c873998c9a9；POST_COMPACTION_028.json 3284B/bc6d851865d1de995d09b035aecc8355305dd4b42d4356cee573881704950f0a。后两份实际字节及SHA与恢复入口引用一致；同一会话摘要标识、项目配置SHA及第28次手动压缩身份相互匹配。作者运行回执报告七项PASS、OpenCode Desktop/CLI/server 2.4.6，研发与实际手动摘要均openai/gpt-6.3-astra#max；项目级300000/268000/32000、buffer68000、自动阈值200000、keep24000、自动开后台关，手动completed，首恢复请求40227 token。作者连续性核验六账2949、5184节点、8416边/方向及47载荷身份；P3 24/36、目标31/36，正式0/14、全局0/78。A1未访问运行端或重做压缩，不把作者PASS当作独立运行验收。

## 未闭事项及复审条件

P3-CTX-A1-01：报告122815 token与AFTER.runtime.window.measured 121500差1315，补精确采样序列、时间、message/event ID及统计口径；未认定错误。P3-CTX-A1-02：自动200000触发、切换模型后摘要继承、真实预警触档/新会话绑定/应急表单未实测，累计可信轮次UNKNOWN；仅自然事件留证，不制造负载。P3-CTX-A1-03：57份控制件完整清单、RECOVERY.json、原冻结ZIP及包外回执未随本次材料实收，独立全链连续性复验待证；RF-D08备审未发送、原RF归档A1实收ACK仍未取得，三JSON实收不替代原ZIP。P3-CTX-A1-04：W04-CTX-01凭据暴露事件OPEN，负责人ACK NOT_RECEIVED、轮换及旧凭据失效NOT_VERIFIED；由有权负责人轮换并提供脱敏回执，不读取/公开秘密。

## 范围及继承约束

作者报告预警插件active，三次服务采样匹配；150k/180k/190k/200k及70/80/90/100两组阈值；15分钟压缩无终态提醒，UNKNOWN不重放，完成请求统计存在步间延迟。初次响应解析异常作者报告已修复、旧记录保留。原14主任务、2专项、7优先工作包、246历史问题不变。恢复入口状态STATIC_A_SCOPED_DELIVERED_WITH_GAPS_CONDITIONAL_WAIT；G0 HOLD、H07 SECURITY_STOP、BUILD STOP、READY_FOR_P2=false，B/C/D未授权、FM-15 OPEN、L2 NOT_ACCEPTED、L3 DISABLED、G08 BLOCKED、信用及预算轮次不重置。无新增测试、构建、Provider、资源或转交操作。

仅记录脱敏管理事实，原附件本体不上传公开仓库；不改原记录、源码、凭据、正式门禁或预算轮次。
