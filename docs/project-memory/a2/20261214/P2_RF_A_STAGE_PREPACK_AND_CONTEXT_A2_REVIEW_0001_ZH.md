# P2/W03架构重构A段预封材料及上下文整改：A2限定独立复核

登记时点（UTC）：2026-12-14T01:41:01.167Z；固定远端读基线：afef78417af2e2a57216f9683553af34e86cc768。

## A2-TL-20261214-001 实收、复核范围与发现

用户本次提交P2作者报告及package-root.rar；RAR实物2,959,171字节，SHA256 66570766a9238e19bf560f76120326423a289a9858117f2614c98f40e9a1c647；193成员含29目录/164文件，展开18,933,375B；独立读取CRC164/164、Manifest162/162、SHA256SUMS163/163、严格JSON128/128、UTF8 164/164通过。PACKAGE_MANIFEST.json SHA256 8a5d5eaf32371ba6ec360d39dedd52412ee81b19a1d422d2ed8b9281a956cb84。对当前会话提供的A2原发行母包内P2子包13/13文件及包内SOURCE/RF逐字节核对一致；SOURCE/MANAGEMENT四文件与固定e6d402f5e734c53ba1dfa342263d13c2f1385084远端Git blob 4/4一致。未执行载荷、产品测试或数据库。

作者登记RF-P2-01至11及14为COMPLETE_SCOPED，12/13 NOT_RUN；A2只接受本批静态材料身份及结构完整性，不认可正式完成12项或签署独立人工Reviewer。31项RF证据25 PRESENT_STATIC、5 NOT_RUN、1 NOT_RECEIVED；56项缺件矩阵继续保留。六账421/100/81/19/16/11=648，独立Draft202012Validator对所附6 Schema校验通过，逐账record_id唯一；原报告420基数254/78/64/8/11/5、增量228，原六账实物未独立取得，不声称420逐行不变。167正向关系与反向集合完全一致，167字节/SHA匹配。六账保持PARTIAL_SNAPSHOT。

审查发现P2-RF-A2-01：两个历史V8 SOURCE_MANIFEST各7个文件，核心JSON SHA256重算匹配；实际RAR仅各4个源码本体且4/4摘要匹配，各缺__init__.py、test_resource_contracts.py、test_v8_schema_contract_design.py，合计6个候选成员位置；作者本地7/7不能作为本次接收端全量7/7。按原件合法精确引用或正常准入补证，勿重扫拒件或采用历史候选。P2-RF-A2-02：LEDGER_CHANGELOG仅25批次/快照级事件（6创建、6文本引用修复、6状态规范化、6追加及1最终对账）；与648行并非逐行事件闭包。先核适用原合同；若要求逐记录事件，应提交真实历史事件或明确缺口及本批真实增量映射，不造历史。P2-RF-A2-03：原420行实物继承、外部原件引用及实际Owner未获独立确认；P2-RF-A2-04：RF-P2-14无最终冻结ZIP、独立最终读回、浏览器下载和外部ACK，保留NOT_FROZEN及NOT_RECEIVED，不以RAR或旧ZIP回执替代。

技术方向：P2按scope单写协调、事务Outbox/Inbox、稳定幂等键、STOP/Fence与UNKNOWN冻结、资源六维预算、双Sink及释放ACK分层、V8严格结构/字面量与迁移回滚、P0/P1/P3三静态投影已具设计材料；不得视作已实现或真实消费者通过。V8引号及动态等价仍待合法验证；原16义务0/16、62场景精确断言0/62、42原向量/六设计身份、三权威0/3、当前候选和Owner、G08 Reviewer、四窗真实READY仍缺。RF-D01至03未发，实际签发/采用/资源授权无。建议A1/A2协调真正独立人工Reviewer，对固定清单确认或退回；仅在正常合同/准入及Reviewer裁决后按原流程冻结ZIP、独立读回、实际下载并接收。缺件限定于受影响任务，禁止重复执行或扩大B/C/D权限。

上下文整改为执行端报告：OpenCode Desktop/CLI/server 2.4.6；GPT-6.3 Astra max，300000/268000/32000，自动压缩200000、buffer68000、keep24000、自动开/后台关；运行态及理论触发阈值报告PASS，真实摘要模型/推理及压缩后连续性NOT_VERIFIED。最近190232 token，150k/180k/190k检查点已报告，162份材料核验为作者声明；两旧插件版本不配，可信累计轮次UNKNOWN。A2未实际访问本机配置/运行态或触发模型压缩。不得主动耗token验证；自然压缩时保全事件及恢复证据。

工程边界：P2 0/20、全局0/78、G0 HOLD、H07 SECURITY_STOP、BUILD STOP、READY_FOR_P2=false、D17 BLOCKED、活动候选UNKNOWN，预算及轮次不重置，新增正式信用0。只登记脱敏管理事实；未向其他窗口派发、未修改源码、未执行产品、SQLite、迁移、Provider、真实资源、未签发人工复审或解除安全门禁。
