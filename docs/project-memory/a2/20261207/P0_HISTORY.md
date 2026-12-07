# A2 P0历史研发及复审补录

记录来源 A2；整理时间 2026-12-07T11:02:52Z。仅管理记忆，不授予执行或验收。日期为原事件日期/恢复区间；原始时间不可得不补造。REPORT_FACT是作者报告；EXTERNAL_BYTE_REVIEW为既有A2字节审查；EXTERNAL_BYTE_CHECK为本次恢复的字节/CRC；HISTORY/USER_REPORT区分摘要和实测；RECOMMENDATION未实际下发。证据名称用于原资料恢复，不表示GitHub已上传原件。公开仓库只保留脱敏工程记录。

## A2-H-009 · 2026-12-01 · Task06/主线早期综合证据

- 类型：REPORT_FACT；状态：`PARTIAL_BLOCKED`；取代：NONE
- 事实/处理：主线候选Tree 9c7b965e24c34742f6c9ae505d5a10c467b3f521，HEAD 14467ced92092c564a56d6b5936f7049eb56b62c；输入265/268，3拒绝，35入口运行闭包0、可信选择器0。Task02定向22/22、Task04合成8/8；Task01/03专属报告缺失为UNVERIFIED。Task05 749成员覆盖不足，Task06新整合未修改候选或轮次。历史Linux两环境610各595通过/15跳过，Windows两环境610各563通过/47跳过，源码差异不算同候选四环境；首Windows失败34事件9错误保留。
- 来源：KernelForge-P0-Mainline-Final-20261201.zip / task06报告；本次CRC和摘要核验

## A2-H-010 · 2026-12-02—2026-12-04 · 十一轮、R10及两周期主线恢复

- 类型：ARCHIVE_HISTORY；状态：`HISTORICAL_ARTIFACTS_RECOVERED`；取代：NONE
- 事实/处理：可恢复ElevenRounds、R10 V2、Cycle02 Context Recovery三份实际归档；另有Cycle01 foundation RAR、Stage75 R01–R05归档及回执在资料库目录。均按历史范围复用，不能用归档存在宣布正式构建通过。当前原轮次冲突保留，未知轮次不能补签。
- 来源：KernelForge-P0-ElevenRounds-Final-Consolidated.zip；KernelForge-P0-R10-V2-Final-20261203.zip；KernelForge-P0-Cycle02-Context-Recovery-Consolidated-20261204.zip；历史目录索引

## A2-H-011 · 2026-12-05 · C03原V1.0及角色化V1.1/V1.2

- 类型：TASK_CONTRACT；状态：`RETAIN_ORIGINAL_DENOMINATORS`；取代：NONE
- 事实/处理：A2恢复原V1.0 878226B，SHA256 005efc251c8d73fe26533ff2ac20cef87742912021648f0fdc8649fbdee05b5b，原274主任务与2885索引义务；后续角色化主线V1.1/V1.2为300项，不覆盖原分母。C04执行范围300/2978/88，36包及15类核心阻塞。
- 来源：KernelForge-P0-C03-Special-Remediation-Integration-Full-Regression-V1.0-Task-Contract.md；P0_ONLY_C03_V1_2_MAINLINE_EXECUTION_300_TASKS_20261205.zip；CONTINUATION_STATE.json

## A2-H-012 · 2026-12-05 · C04 stock recovery

- 类型：EXTERNAL_BYTE_REVIEW；状态：`VERIFIED_BYTES_ONLY`；取代：NONE
- 事实/处理：370406B/138成员；56产品文件、71测试/夹具，125 AST；历史Windows 3.11/3.12各102项92通过10跳过。缺原始日志、WSL、正式构建、独立复审；候选非Git仓库。bounded_process.py参考摘要8b248b90b2f718ead6e3b0e8eb9922f9eb7c184cedbfe2ff8af28d1539395df7，不作批准基线；本地第二writer竞争被拒不是全局排他证明。
- 来源：C04-P0-evidence-and-source-20261205.zip

## A2-H-013 · 2026-12-05—2026-12-06 · C05严重阻塞攻坚与跨窗口集成

- 类型：TASK_CONTRACT；状态：`CURRENT_CYCLE_SUPPLEMENT_NOT_NEW_FORMAL_ROUND`；取代：NONE
- 事实/处理：A2制作193617B/9成员原任务包，10专项70新增任务；15阻塞23风险案例及21参考。恢复35源码项目、3生成仓库、DFR、五Bazel查询、Stage1–7.5正式回归，P0↔P2 BC-L4真实消费。另有86执行卡，不能替代70原分母。用户要求非外部问题优先实际解决。
- 来源：KernelForge_P0_C05_严重阻塞攻坚与跨窗口集成任务包.zip；KernelForge-P0-Next-Execution-C04-C05-Continuation-V1.0-20261206.zip

## A2-H-014 · 2026-12-06 · 源字节现时采用及四项清洁替代

- 类型：USER_DECISION；状态：`LIMITED_REPORT_SCOPE_ADOPTION`；取代：NONE
- 事实/处理：批准285条指定来源在报告目录限定采用，222相同/24变化/39新增，10缺失保留；五项变化历史作者及生成链UNKNOWN。四项暂扣测试允许独立清洁替代（build、git policy、release mirror、安全加固），不得读取/复制/导出原暂扣内容，原安全事件及UNCLASSIFIED保持。局部授权不授全局writer、产品写入、运行或正式验收。
- 来源：C05 V7 SOURCE_ADOPTION_SUMMARY、USER_LIMITED_AUTHORIZATION、五弹窗用户裁决

## A2-H-015 · 2026-12-06 · C05 V7最终综合交付

- 类型：EXTERNAL_BYTE_REVIEW；状态：`VERIFIED_BYTES_ONLY_PARTIAL_BLOCKED`；取代：NONE
- 事实/处理：4831135B、701成员、38267619B展开；701/701核验，285源码副本逐摘要匹配；原70任务从原包8个可交付成员恢复，受保护第9成员不导出。四项清洁参考56测试双解释器各56通过；LOCK独立夹具双解释器各32通过。实际产品候选UNASSIGNED、产品修改/测试0；原70任务13进行中57阻塞，86卡19进行中55阻塞12未执行；C04 300项34进行中266阻塞，2978义务UNKNOWN，88行动阻塞，12设计未运行。17类映射3669引用为作者报告，非全面语义审查。
- 来源：P0-C05-UNBLOCK-INTEGRATION-FINAL-P0-C04-STOCK-RECOVERY-20261205-01-PARTIAL-BLOCKED.zip；P0_C05_V7_EXTERNAL_BYTE_REVIEW.json

## A2-H-016 · 2026-12-06 · 14类剩余阻塞与六项本地专项

- 类型：BLOCKER；状态：`OPEN`；取代：NONE
- 事实/处理：来源十缺及完整候选；五历史变化生成链；writer/lease；P2合同/容量；P1旧终态/原轮次；P3 R01/F02/V2消费；P4 CID/准入；四暂扣测试/T09；凭据；LOCAL-01可信终态；LOCK生产与跨平台；Bazel/DFR/Source Lock/真实构建；性能资源；实际跨窗及联合复审。LOCAL-01未复现未修，02消费绑定、03恢复幂等、04清理容量、05证据恢复、06平台独审均设计未运行。PowerShell JSON异常曾展开未过滤输出，改用白名单投影；原输出继续隔离，内容UNKNOWN。
- 来源：C05 V7综合报告、CONTINUATION_STATE.json

## A2-H-017 · 2026-12-07 · UCI G0基线及母子包差异

- 类型：EXTERNAL_BYTE_CHECK；状态：`G0_PARTIAL_NOT_READY`；取代：NONE
- 事实/处理：实际恢复40649B/15成员G0包。P0专属14项；P0-01只读基线、P0-02候选来源阻塞，其余未启动；正式0。实际子包SHA与母包SHA不同属不同对象；本次取得母包及子包，原ROLE_SCOPE母包字段与真实母包吻合。可消除单纯摘要比较口径错误，但P0仍需正式候选根、CID、权威及自身确认，不自动关闭G0。
- 来源：KF-UCI-01_P0_WINDOW1_G0_BASELINE_20261207_01.zip；母包及P0子包；G0中文报告
