# A2 P2历史研发及复审补录

记录来源 A2；整理时间 2026-12-07T11:02:52Z。仅管理记忆，不授予执行或验收。日期为原事件日期/恢复区间；原始时间不可得不补造。REPORT_FACT是作者报告；EXTERNAL_BYTE_REVIEW为既有A2字节审查；EXTERNAL_BYTE_CHECK为本次恢复的字节/CRC；HISTORY/USER_REPORT区分摘要和实测；RECOMMENDATION未实际下发。证据名称用于原资料恢复，不表示GitHub已上传原件。公开仓库只保留脱敏工程记录。

## A2-H-028 · 2026-12-01—2026-12-02 · AgentBridge本地候选发展

- 类型：REPORT_FACT；状态：`PARTIAL_BLOCKED`；取代：NONE
- 事实/处理：初始853成员归档，后完整18332成员追加R01–10。79冻结控制仅78匹配，STATE漂移BLOCKED；213活动源码脚本，204 Python确定性字节码及TS检查；一次适用341通过；CNG/DPAPI/ACL/SQLite只合成身份及独立目录；R09 RESERVED崩溃读回拒绝重放，6次竞争1提交；20次SQLite局部中位0.032162s、p95 0.053996s。B01–06及U04/05/06：身份根、KMS/常在线、授权/IAM、独审、HTTP次数及硬期限、STATE漂移、历史失败与凭据，全部未闭，L3禁用。
- 来源：KernelForge-P2-AgentBridge-Final-Consolidated.zip；KernelForge-P2-AgentBridge-Complete-Final-Consolidated.zip / P2_COMPLETE_FINAL_REPORT_ZH.md

## A2-H-029 · 2026-12-03—2026-12-04 · R01–R10及Cycle01根因研究

- 类型：REPORT_FACT；状态：`PARTIAL_BLOCKED`；取代：NONE
- 事实/处理：R01–R10 2312成员；Cycle01 577成员，340文件CID 14f26091cd73a87ae2711635b82111d0e4a4dc4487bd51c614a1da28d96ede4c，父335文件。HTTP信息性100–199错误释放：RED13中5失败，green79；最终160中157通过3历史FAIL。多Store崩溃反例Runtime SUCCEEDED/Ledger UNKNOWN；单库事务Outbox/Inbox、独立时间/generation floor及最终Sink fence仍需真实权威。不能把本地容量模型拒绝派发删除求绿；动态FIFO等权，物理保留不等于模型优先。
- 来源：KernelForge-P2-R01-R10-Final-Consolidated.zip；KernelForge-P2-Cycle01-RootCause-ControlArchitecture-Final-Consolidated.zip

## A2-H-030 · 2026-12-05 · Cycle03单库控制与双向桥接

- 类型：REPORT_FACT；状态：`PARTIAL_BLOCKED_STOP`；取代：NONE
- 事实/处理：8368848B/1516成员；冻结366文件CID sha256:0c7c6b342ba9ef32a6e8f5f64ed8a8795c855ae587caf6ede8ef349a325761aa，80新增函数，Windows双版本各两轮147/147，共588执行；1978历史ID 67 PASS/1 FAIL/1910 NOT_RUN。旧94关联93/1；历史26失败唯一并集。Schema9事务关联与反馈nonce、双向碰撞、防重放；默认legacy multistore，真实迁移未验。L2未接受，Stable未启动，L3禁用；正式0/62、专业0/8。33请求准备未发送；全局上限10，headroom null；131 UNKNOWN和9760 Outbox冻结。
- 来源：KernelForge-P2-Cycle03-Control-L2-and-Bidirectional-Bridge-Final-Consolidated(1).zip / final/REPORT_ZH.md

## A2-H-031 · 2026-12-05—2026-12-06 · V2.0/V2.2/V2.3全量解阻

- 类型：TASK_CONTRACT；状态：`CURRENT_SCOPE_RETAINED`；取代：NONE
- 事实/处理：原V2.0 322项，V2.2新增30=352；任务要求46核心及跨窗包、10研发进展、33必要阻塞、四原FAIL、26历史失败、62正式验收、18专业审查、24补充风险、36历史问题及72复核继续落实。P2调度权威本轮用户优先支持，但不得代签实际资源或绕过安全。V2.3 652413B/342成员，原合同与新卡逐项保留。
- 来源：KernelForge-P2-C03-Special-Remediation-Reverification-V2.0-Task-Contract.md；KernelForge_P2_V2.3_全量解阻与真实双向互联攻坚任务包.zip

## A2-H-032 · 2026-12-06 · Progress10原包与截断副本

- 类型：DELIVERY_CONFLICT；状态：`FULL_ARCHIVE_MISSING`；取代：NONE
- 事实/处理：发送方报告18761114B/2620成员、SHA256 798353e472a6e97ee69fff9e8d7114570a6b176cf9c1152382f7eff31cbfae60；1,850,000B实际可访问副本非有效ZIP，资料库另一5,600,000B副本亦不是声明完整包（未重开）。本地HTTP副本作者报核验，浏览器两次失败。报告RED28/72、修复100/0、consumer37/1、combined413/3，416身份316原+100新增；保护496输入383源码86run目录83作者回执3历史不完整。FAIL_RECORDED、原四FAIL未关闭，不以截断归档授接收信用。
- 来源：FINAL_DELIVERY_CHECKPOINT.json；01_COMPREHENSIVE_REPORT_ZH.md；P2-V2.2-PROGRESS10-PARTIAL-BLOCKED-REVIEW.zip

## A2-H-033 · 2026-12-07 · UCI 07 HTTP/SSE原失败

- 类型：REPORT_FACT；状态：`ORIGINAL_FAIL_OPEN`；取代：NONE
- 事实/处理：候选 sha256:7e1d1bdbd4ef3eb8cd8044cb47a879f7d4c506344616c0205fd3082205d9468f。冻结生命周期27/0，停止5/0，原HTTP7/3，整次退出1；原三FAIL GLOBAL_API_AUTHORITY_UNPROVEN，现有适配无全局权威拒绝仍正确。S10 20项映射实际3、部分11、阻塞6；本地deadline不能硬打断原生阻塞I/O，SSE关闭不证明业务终态、远端取消或释放。
- 来源：REPORT_ZH_07.md；CHECKPOINT_UCI_07.json

## A2-H-034 · 2026-12-07 · UCI 08资源原子预留

- 类型：REPORT_FACT；状态：`LOCAL_TEST_ONLY`；取代：NONE
- 事实/处理：候选 sha256:af53daea3e27f45b28eddae6c051be28b838088f953d764d16b2c4ff666af88f；六维原子预留、writer能力、epoch/fence、最终提交、STOP跨重启、UNKNOWN持资源；RED0/34 GREEN34/0，09/10共享34而非68。25份追加读回作者自检；原共享存储pytest前置扫描两次拒绝（未审查扫描命中及原始秘密模式），未收集未启动，保留拒绝。S10新增映射实际3/部分14/阻塞3。
- 来源：REPORT_ZH_08.md；CHECKPOINT_UCI_08.json；APPEND_READBACK_08.json

## A2-H-035 · 2026-12-07 · UCI 09限定续行

- 类型：USER_DECISION；状态：`SCOPED_LOCAL_AUTHORIZED`；取代：NONE
- 事实/处理：USER_DECISION_09允许标准库补充fixture、P2-11/12 Queue、-04/05/08/15持久消息、-16公平/背压/争用/循环等待；不得改扫描规则、跑受拒pytest、真实路由、生产、UNKNOWN重放、新model/worker/reviewer、正式封包或新周期。历史CHECKPOINT_10仍唯一研发恢复入口，11_05与UCI追加不取代。
- 来源：USER_DECISION_09.json；CHECKPOINT_UCI_08.json

## A2-H-036 · 2026-12-07 · UCI 09执行连接故障及待恢复

- 类型：USER_REPORT；状态：`EXECUTION_CONNECTION_BLOCKED`；取代：NONE
- 事实/处理：用户转交作者报告：标准库存储12/0、Queue RED0/25→25/0、L0 Outbox/Inbox RED0/34→34/0，与08的34合计105跨CID通过次数，非最终同候选回归。最新报告CID sha256:777d34d450e8b965982d0612c1ec03b536dd34eda2c88f190819d3f67af96769，尚未提供最新源码/manifest。Queue run→_one→start/wait/reap→提交，拒绝callback旁路，同deadline；持久幂等、冲突隔离、ACK、背压/FIFO均本地。崩溃恢复脚本未创建、测试未跑，任务七文件、报告、追加检查点未齐，ZIP未生成；原pytest、HTTP3、历史FAIL、预算及独审保持。
- 来源：用户最新报告；四份上传08/09材料；最新CID待核

## A2-H-037 · 2026-12-07 · 续行与正式门禁

- 类型：RECOMMENDATION；状态：`PROPOSED_CONTINUATION_NOT_DISPATCHED`；取代：NONE
- 事实/处理：先恢复既有本地执行连接、最小只读核验，核对最新候选及各run再完成脚本、崩溃恢复/一致性/公平性、09七文件及同CID综合回归。未经许可不重启共享服务、不绕过受拒扫描、不主动额外调用、不生成正式验收包。可在用户批准时产生部分阶段ZIP；四窗全READY后才正式统一复核。
- 来源：A2本次阶段复审及用户最新规范
