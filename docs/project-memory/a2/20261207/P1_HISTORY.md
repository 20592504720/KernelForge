# A2 P1历史研发及复审补录

记录来源 A2；整理时间 2026-12-07T11:02:52Z。仅管理记忆，不授予执行或验收。日期为原事件日期/恢复区间；原始时间不可得不补造。REPORT_FACT是作者报告；EXTERNAL_BYTE_REVIEW为既有A2字节审查；EXTERNAL_BYTE_CHECK为本次恢复的字节/CRC；HISTORY/USER_REPORT区分摘要和实测；RECOMMENDATION未实际下发。证据名称用于原资料恢复，不表示GitHub已上传原件。公开仓库只保留脱敏工程记录。

## A2-H-018 · 2026-12-01 · S10/Task08早期交付

- 类型：REPORT_FACT；状态：`PARTIAL_BLOCKED`；取代：NONE
- 事实/处理：Queue01–05与Supervisor隔离候选；SQLite FULL/WAL、lease、STOP/UNKNOWN，20万磁盘参数200000/168000/32000；历史6/8、8/8、14/14、16/16、17/17及65.078秒短soak分组，不累加为正式验收。历史100轮/105万未证，实际Provider容量不明。部分原中文报告实物为问号损坏，保留原字节，不猜测恢复。
- 来源：KernelForge-P1-S10-Final-Consolidated.zip；Task08报告

## A2-H-019 · 2026-12-02 · 十一轮及R01–R10纠正版

- 类型：ARCHIVE_HISTORY；状态：`HISTORICAL_ARTIFACTS_RECOVERED`；取代：NONE
- 事实/处理：已恢复ElevenRounds Corrected 441815B/240成员、R01–R10 REVISED 64794B/18成员。原349500B、33210B等版本在资料库，原件不覆盖。用户对第2窗反复缺件及小包/自行打包不满，要求唯一综合包，保留完整来源与失败。
- 来源：KernelForge-P1-ElevenRounds-Final-Consolidated-Corrected.zip；KernelForge-P1-R01-R10-Final-Consolidated-REVISED.zip；历史用户指令

## A2-H-020 · 2026-12-04 · ROOT-00及周期02原生机制研究

- 类型：REPORT_FACT；状态：`PARTIAL_BLOCKED`；取代：NONE
- 事实/处理：ROOT-00 2656269B/1141成员；历史105万与100轮分别UNRESOLVED，无证据共同根因。固定研究OpenCode v2.4.4 commit 5b84793faccfc258d866080ae3d9bdc3586c6ae9；Bun1.4.4可作独立运行器，原生seams.ts因后缀策略拒绝，原生测试0。定向11/11、三个自有直接子进程取消仅局部；源码/合成/原生/真实宿主/真实Provider/独审分别记。真实运行版本、容量、配置缓存层与计数单位需合法投影。
- 来源：ROOT00_COMPREHENSIVE_REPORT_ZH.md；KernelForge-P1-Cycle02-Continuity-Core-and-Carryover-Final-Consolidated.zip

## A2-H-021 · 2026-12-05 · C03/C04连续性及宿主任务

- 类型：TASK_CONTRACT；状态：`RETAIN_DENOMINATORS`；取代：NONE
- 事实/处理：V1.0→角色化V1.1/V1.2保持364专项；C04存量860义务、112增量、41验收、26路线、9阻塞、6Gap、35 R06、11 AUTH。C03 1208成员归档恢复，C04独立工作根，不覆盖冻结历史。860原逐字ID合同尚缺；不能自造。
- 来源：KernelForge-P1-Cycle03-Native-Continuity-Gap-Closure-and-Recovery-Final-Consolidated.zip；P1_ONLY_C03_SR_V1_1_364_TASKS_20261205.zip；P1_C03_V1_2_364_TASKS_HOST_CONTINUITY_PRIORITY_20261205.zip；C04综合包

## A2-H-022 · 2026-12-06 · C04综合及提前压缩统一包

- 类型：EXTERNAL_BYTE_REVIEW；状态：`VERIFIED_BYTES_ONLY`；取代：NONE
- 事实/处理：13775389B/4980成员综合包A2实收；364任务338 REVIEWED_NOT_ACCEPTED、26 BOUNDARY_DENIED_NO_RETRY，正式0；撤回25无依据PARTIAL、保留12有证限定进展。6合成、18双解释器恢复、10门禁、38 strict_json；旧C03 576次通过不累计。提前压缩专项285347B/103成员此前未收到，后统一包14360595B/5102成员实际恢复，README绑定专项SHA 6d580308354b961daf0c48b77dfb1b6da0c6df60ec2a9423087d9517187771f5；仍不证明五窗运行。
- 来源：KernelForge-P1-S10-Task08-Interim-Comprehensive-Evidence(2).zip；KernelForge-P1-C04-Compaction-Recovery-Unified-Evidence.zip

## A2-H-023 · 2026-12-06 · 先恢复配置后查根因

- 类型：USER_DECISION；状态：`DISK_REMEDIATED_RUNTIME_UNKNOWN`；取代：NONE
- 事实/处理：P3项目整数buffer178000覆盖全局30%，按input268000理论90000吻合80–100k；P2/P3/P4经授权单字段改为字符串30%，原备份和差异核验据回执；P1原磁盘30%正确。P0服务模型目录1050000/922000/128000与UI 300000/105355词元35%冲突，采样间隔约3分钟，实际session request model.limit未知；暂停P0修改，不以目录等于实际容量。watcher、现有会话加载及真实自然压缩均未知。不得改成15%、medium或20万无授权参数。
- 来源：用户提供P0 safe projection、P3/P2/P4回执、opencode.json、截图；P1统一包

## A2-H-024 · 2026-12-06—2026-12-07 · 35万实验、100轮事故及回退

- 类型：USER_DECISION；状态：`ROLLBACK_DISK_REPORTED_RUNTIME_NOT_ACCEPTED`；取代：35万实验授权
- 事实/处理：用户最终实验350000/322000/28000、buffer20%、keep12000、auto true/background false、主及摘要目标max，理论257600。实际P1显示约21万时报100轮模型响应上限、手动压缩无效，非成功自然压缩；实验TERMINATED_NOT_PASSED。新会话接续原角色及任务、旧未知操作不重放，用户授权恢复300000/268000/32000、30%、keep12000；作者报磁盘恢复，运行时仍待证。100轮究竟客户端、Provider或上游来源未知；提前检查点与受支持的会话交接，不以增大Token解决。
- 来源：用户截图/配置指令、P1恢复及UCI报告

## A2-H-025 · 2026-12-07 · 会话恢复与附件准入

- 类型：USER_DECISION；状态：`SCOPED_LOCAL_ONLY`；取代：NONE
- 事实/处理：新会话继承全部C04分母、预算、冻结，KF-UCI-01加入队列后实际接收；附件名空格括号触发NATIVE_IO_DENIED，用户选择一次指定附件导入，保留原拒绝及受控副本，不改守卫。独立本地实现与封包获准；缺AUTH-02及真实合同保持阻塞。
- 来源：用户弹窗裁决、P1 UCI归档中的intake和TASK_LEDGER

## A2-H-026 · 2026-12-07 · UCI 14项与本地28项

- 类型：EXTERNAL_BYTE_REVIEW；状态：`VERIFIED_BYTES_ONLY`；取代：NONE
- 事实/处理：14457043B/5305成员，64305038B展开，5303载荷/5304摘要/5305解压；52源码及AST、CID 920642036c195bf88ab422e4a82514985c3fa5adb15e0bf142a9b87ebccf6443；P1-03至13本地实现，-01阻塞、-02部分恢复、-14受限就绪包。26→27→27→28本地测试，最新28/28，Win3.12.10，非独立重跑。正式0/14，READY false，真实压缩/跨窗/四环境/长稳/独审未验。
- 来源：KernelForge-P1-KF-UCI-01-V1.0-Scoped-Comprehensive-Evidence.zip；P1_KF_UCI_01_EXTERNAL_BYTE_REVIEW.json

## A2-H-027 · 2026-12-07 · 回执实际接收及缺件

- 类型：ACK；状态：`ACK_MANUAL_NOT_AUTOMATED_PEER`；取代：NONE
- 事实/处理：P1接收外部字节复审，回执PASS_EXTERNAL_BYTE_REVIEW_RECEIVED_AND_LOCAL_IDENTITY_MATCHED；归档未改，52源码及14任务匹配，外部Reviewer真实身份未独立认证；无新增执行。预期41回传历史封存路径0，A1/A2 15、P0 10、P2 3、P3 9、P4 4；本轮未重新探测。AUTH-01至11缺件计数3,8,3,2,3,3,6,3,5,3,2；管理端不得把15项全部推给执行端。
- 来源：P1_KF_UCI_01_EXTERNAL_BYTE_REVIEW.json；RECEIPT(3).json；START(2).json
