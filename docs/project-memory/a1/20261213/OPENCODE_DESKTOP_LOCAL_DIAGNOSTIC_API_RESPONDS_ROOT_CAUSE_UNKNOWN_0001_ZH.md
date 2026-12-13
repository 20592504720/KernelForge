# A1：OpenCode Desktop本机只读诊断——后台 API 可响应，桌面端根因未定

登记时间（UTC）：2026-12-13T15:52:45.433Z
固定远端读基线：cb9d574e02a0c82eb48e3436bc628a29f4989800
事实来源：用户在当前交互直接提供的 PowerShell 终端输出；事件发生日期可确认，具体执行时刻未提供。

## A1-TL-20261213-013 本轮诊断事实

1. 用户先前输出确认本机 OpenCode CLI 文件存在，版本输出为 `opencode v2.4.6`；CLI 帮助可正常显示。
2. 以完整可执行文件路径执行 `service status`，返回本机服务地址 `http://127.0.0.1:28894`。
3. 用户对 `http://127.0.0.1:28894/global/health` 发起 GET，收到 OpenCode 前端单页应用 HTML，而非 JSON 健康对象。该结果只说明该路径返回前端页面，不能据此判定后台进程失效，也不能作为健康检查成功。
4. 随后以 CLI 执行 `api get /api/info`，成功返回 JSON：版本 `2.4.6`、后台 PID `11392`、本机 URL `http://127.0.0.1:28894`、临时目录 `C:\\Users\\Administrator\\AppData\\Local\\Temp\\opencode`、`persistentPty=true`。原始响应还包含一个外部隧道 URL；为避免把可访问入口扩散到公开管理档案，本记录不复制该 URL。
5. 用户早先输出中，桌面程序路径为 `...\\ai.opencode.desktop\\OpenCode.exe`，CLI 路径为 `...\\ai.opencode.desktop\\resources\\opencode-cli.exe`。本轮没有重新启动或检查桌面渲染进程。

## A1限定判断

`service status` 与 `api get /api/info` 成功，足以确认本机 OpenCode 后台 API 进程至少能够响应服务发现及 `/api/info` 请求；不能证明全部 API 路由、会话加载、PTY、模型请求或 Desktop—后台通信均正常。当前证据不支持“后台服务完全未启动”这一判断。

`/global/health` 返回 HTML 应视为本次探测路径未得到预期 JSON，而不是后台故障证据。OpenCode Desktop 卡死的根因仍为 UNKNOWN；候选检查层包括 Electron renderer、桌面主进程、会话加载及后台通信，尚未取得区分这些层级的证据。

## 尚未完成的只读检查

- `debug paths`：确认当前版本的数据、配置、缓存、状态路径。
- OpenCode 相关进程的 PID、父 PID、启动时间、CPU 与内存占用。
- 已有 Desktop 调试日志及相关服务日志的只读检查。
- 必要时对已知会话加载/列表 API 做无写入验证；在确认具体端点前不猜测调用。

## 操作边界与状态

本轮未停止、重启或结束任何进程；未修改配置、会话数据库或缓存；未卸载/重装 OpenCode；未触发构建、测试或 KernelForge 源码操作。未确认 Desktop 恢复，未认定根因，未增加工程验收信用。外部隧道地址不进入公开总账。

