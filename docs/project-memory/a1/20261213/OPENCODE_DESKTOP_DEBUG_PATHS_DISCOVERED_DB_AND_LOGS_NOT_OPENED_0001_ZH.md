# A1：OpenCode Desktop只读路径定位——日志与会话数据库路径已确认

登记时间（UTC）：2026-12-13T15:57:35.108Z
固定远端读基线：3fb81936f32477b164fd55b83cac13519171da79
事实来源：用户在当前交互直接提供的 PowerShell `debug paths` 输出；终端执行的精确时刻未提供。

## A1-TL-20261213-014 本轮新增事实

用户再次执行捆绑 CLI `opencode-cli.exe debug paths`，命令正常返回以下路径：

| 类型 | 本机路径 |
|---|---|
| home | `C:\\Users\\Administrator` |
| data | `C:\\Users\\Administrator\\.local\\share\\opencode` |
| cache | `C:\\Users\\Administrator\\.cache\\opencode` |
| config | `C:\\Users\\Administrator\\.config\\opencode` |
| state | `C:\\Users\\Administrator\\.local\\state\\opencode` |
| tmp | `C:\\Users\\Administrator\\AppData\\Local\\Temp\\opencode` |
| bin | `C:\\Users\\Administrator\\.cache\\opencode\\bin` |
| log | `C:\\Users\\Administrator\\.local\\share\\opencode\\log` |
| repos | `C:\\Users\\Administrator\\.local\\share\\opencode\\repos` |
| db | `C:\\Users\\Administrator\\.local\\share\\opencode\\opencode.db` |

与前项A1-TL-20261213-013结合，当前确认CLI/API信息请求可响应，且CLI可定位OpenCode本机数据、配置、状态、缓存、日志及数据库路径。此次仅取得路径，没有枚举日志目录、读取日志正文、打开SQLite数据库或检查进程树。

## 下一步只读诊断边界

1. 先仅枚举日志文件名、大小、修改时间，不读取日志正文。
2. 只读采集OpenCode/Electron相关进程PID、父PID、启动时间、CPU及工作集；不结束或重启进程。
3. 只读取数据库文件元数据（大小、修改时间），不连接、不写入、不执行迁移、修复或VACUUM。
4. 根据上述元数据再决定是否需要对脱敏日志片段做定向检查。不得要求用户公开API Key、Token、认证头、外部隧道URL或其他凭据。

## 当前结论

本机日志目录和会话数据库文件路径已定位，但文件存在性、大小、最近更新时间、数据库可读性及完整性均未验证。OpenCode Desktop卡死根因仍UNKNOWN；不得将路径发现误报为日志/数据库健康或修复完成。

本轮未修改任何本机文件、配置、会话、数据库或缓存；未结束、重启任何进程；未执行KernelForge构建/测试；不增加工程验收信用。
