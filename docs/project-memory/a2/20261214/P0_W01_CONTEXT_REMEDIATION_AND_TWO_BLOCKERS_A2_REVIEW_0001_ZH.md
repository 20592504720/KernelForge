# P0/W01上下文整改与两项受阻事件：A2限定独立复核

- 登记编号：A2-TL-20261214-002
- 登记UTC：2026-12-14T02:01:46.907Z
- 事件覆盖日期：2026-12-13至2026-12-14（两个独立事件及后续协调选择）
- 固定远端基线：15b9445f6935e0eff859ce5d4cf632d2614ba549
- 结论：CONTEXT_REMEDIATION_LIMITED_ACCEPTANCE_TWO_EVENTS_CONDITIONAL_WAIT

## 一、实收附件与身份

本次实际读取8份用户附件并重算字节数及SHA256；未读取、散列或触碰被拒绝的辅助脚本对象本体。

| 文件 | 字节 | SHA256 |
|---|---:|---|
| W01_CONTEXT_0001_PRE.json | 5,021 | 44a5f61fe8ee1a0c86799a60077f3c28c8954d848afeeb7cbcefea737107c6ce |
| W01_CONTEXT_0001_POST.json | 6,399 | 99243255e545488e44b7aafbd9de63f90df974df8cce1ecb459d6522ee3e0ca6 |
| W01_CONTEXT_0001.before.jsonc | 878 | 24f7cedee84c057ab81acb3a4b56c5822dfe8a5311b3f512cfdffaca7163ff12 |
| W01_CONTEXT_0001.limits.jsonc | 1,007 | 548daa72ff322d515d923debc3d12325c3c345bc4aa7fd74168cee7f89647eaa |
| W01_CONTEXT_RULES_0001.md | 3,832 | 3d232a86b3f7e8e3582a17faa602f91aa229fe39647ce7799bef748578ec4809 |
| W01_CONTEXT_ALERT_STOP_0001.json | 1,048 | 36c1d64491670bc8c0c691e2aea9b45f2cd0c53c3eaf56f90a6cd2350f05bc7c |
| W01_CONTEXT_CHECKPOINT_STOP_0001.json | 1,551 | dc165bc6ea8fa76be2672dc74ea72c34c589d6bc880f4fb4ecd76eff24a57f48 |
| W01_CONTEXT_CHECKPOINT_DECISION_0001.json | 1,338 | c9c361b76bf794b17ac21bf4ff338a8d2c159bb2de51a94493ee8051f9ef918f |

## 二、上下文整改限定结论

PRE记录：OpenCode 2.4.6，当前会话模型gpt-6.3-astra#max，原上下文/input/output限制1,050,000/922,000/128,000；摘要代理原固定gpt-6.1-sol#max。POST记录：当前会话gpt-6.3-astra#max；限制300,000/268,000/32,000；auto=true、background=false、buffer=68,000、keep=24,000、summary压缩、理论触发200,000；Schema结果报告37条路径、errors=[]。上述配置与运行字段按POST原始回执记录，未独立访问本机OpenCode或供应商端。

两次新增压缩均为manual且status=completed，实际摘要模型均为gpt-6.3-astra#max；第二次完整任务ID字面命中且当前上下文引用该回执，第一次未命中。因此限定接受两次压缩完成及第二次接续证据，不把第一次摘要认定为完整任务身份恢复。自动200,000触发未实测；供应商实际请求参数NOT_VERIFIED；压缩计数不换算可信轮次。

配置身份差异：POST声称当前项目配置1,094B/SHA256 b70167f677db2795f46e6e17af536b1f69207d8a28f326045ba63f2f429d53d1，但本次未附该1,094B精确本体。附带limits.jsonc仅1,007B/SHA256 548daa72ff322d515d923debc3d12325c3c345bc4aa7fd74168cee7f89647eaa，不能视为同一文件；其agents.build.model仍为gpt-6.1-sol#max。POST运行代理build也报告gpt-6.1-sol#max，而会话当前选中gpt-6.3-astra#max；compaction代理未固定模型，两次实际手动摘要使用Astra Max。故当前会话模型及实际手动摘要模型有证据支持；项目build默认模型是否已切换不予确认。

POST实时用量window.measured=90,202，采集于2026-12-13T17:34:14Z。用户报告另称最新121,842 Token，但未随附对应采样回执/时间，登记为作者报告未独立验证，不覆盖90,202实测。供应商请求参数NOT_VERIFIED。

## 三、两项拒绝事件与协调决定

1. W01-CTX-ALERT-0001：2026-12-13T16:41:03.275696Z，新增辅助容量预警脚本首次受控准入结果ENV_ASSIGNMENT，扫描1次；拒绝后正文操作0，未加载、未执行。目标脚本保持原位冻结，禁止重读、散列、重扫、修改、执行、加载、转交或重新封装。根因及与历史是否同因均UNKNOWN。

2. W01-CTX-CHECKPOINT-0001：2026-12-13T17:46:03.070245Z，拟创建综合检查点前的内容准入返回OUTPUT_NOT_ALLOWED；文件未创建、无SHA256、拒绝后正文操作0，底层分类与根因UNKNOWN。不得把该错误推定为ENV_ASSIGNMENT或与第一事件同因。

2026-12-14T00:56:33.179881Z用户选择将检查点写入受阻事件并入R03-MGMT-ZIP-0001/SAFETY原安全协调。该选择确认协调渠道，不改变两个事件各自身份；有权方结论、外部送达凭据均为空，不授权重试被拒写入对象。两项事件分别保留、共同纳入原安全协调，不合并根因。

## 四、六账、义务及工程边界

PRE及STOP回执所载六账L01—L06分别127/41/42/43/22/7，合计282；拟追加12条管理记录尚未入账，本次不擅自补造或代写12条。STOP回执明确综合检查点及随附账目未落盘，六账仍为RF批次282条。

原C01—C18全部保留；P0正式信用0/14、全局0/78；G0=HOLD、H07=SECURITY_STOP、BUILD=STOP、READY_FOR_P2=false；原状态CONDITIONAL_WAIT。预算、历史消耗及可信供应商轮次仍UNKNOWN/未重置。上下文整改不构成R03安全准入、权威裁决、检查点重试授权、正式交付或门禁解除。

## 五、A2复审结论与最小补证

限定接受：当前会话gpt-6.3-astra#max、项目运行限制300000/268000/32000、自动压缩配置参数、两次手动压缩完成及第二次接续命中；两项拒绝事件的独立身份、首次结果和停止边界；用户选择的原安全协调渠道。

待补证：①提供POST所指1,094B配置原件或明确说明limits.jsonc的用途，并说明build代理仍为gpt-6.1-sol而会话选中Astra的配置层关系；②若继续主张121,842为最新实测，提供带采集时刻、会话身份和source=live的原始用量回执；③自动200,000触发及供应商请求参数保持NOT_VERIFIED，不为验证而人为消耗Token。对两项受阻事件须由实际安全Owner/合同Owner/准入规则维护者给出适用结论和正常准入条件；在此之前不重试、不重读受限对象、不写入被拒本地检查点。

本次A2只写入脱敏项目记忆，不修改六套本地台账，不把12条待登记记录当作已入账；不修改源码、不运行测试/构建、不调用Provider、不操作真实资源、不解除门禁。
