# Comet Server

Comet Server 的 Windows x64 与 Linux x86_64 二进制发行版，附带中文管理后台。公开发行仓库只提供编译后的服务端程序、配置和网页，不包含项目源码。

## 2026-12-16 · Comet 4.7.5 公开版数据更新

- 卡库新增 262 种卡牌，含新 DIY 内容和 XP-80 露露贝尔。卡组代码表新增 302 项，更新 U-2336 等卡牌的映射。
- Windows 和 Linux 沿用 11 月 30 日公开版程序，首次部署的版本配置更新为 `Comet 4.7.5`。此包不包含正式服专用的在线验证服务。
- **旧服升级前请停服并备份数据库、config.yaml 和 config 目录。** 163 个旧代码的卡牌对应关系发生变化，详见 [代码对照表](DECK-CODE-CHANGES.tsv)。已有卡组不会自动迁移，请先在副本上核对卡组。
- 保留原有账号和密钥配置，在 config.yaml 的 game.version 列表中设置 `Comet 4.7.5`，同时更新 config/library_template.json 和 config/deck_code_library.json 后重启。自定义卡库请先合并改动。

## 下载

点击仓库页面的 **Code → Download ZIP**，或 `git clone` 整个仓库，解压到一个可写入的独立文件夹。

文件夹里需要保持这样的结构（EXE 和两个文件夹必须放在一起）：

| 内容 | 说明 |
| --- | --- |
| `CometServer.exe` | Windows 服务端程序（单文件，已编译） |
| `CometServer-linux-x86_64` | Linux 服务端程序（单文件，已编译），见 [使用说明-Linux.md](使用说明-Linux.md) |
| `config/` | 卡牌资料、规则、模板等外置配置，修改后可在后台一键热重载 |
| `admin_ui/` | 管理后台网页和图片 |
| `config.example.yaml` | 首次运行时用来生成 `config.yaml` 的模板 |
| `CONFIGURATION.md` | 配置文件字段说明 |

## Linux 版

Linux x86_64 版本是 `CometServer-linux-x86_64`，需要 glibc 2.38 或更新（Ubuntu 24.04+、Debian 13+、Fedora 39+）。与 Windows 版共用 `config/` 和 `admin_ui/`。完整步骤、权限设置和 systemd 示例见 [使用说明-Linux.md](使用说明-Linux.md)。

## 首次启动

1. 运行一次 `CometServer.exe`。如果旁边没有 `config.yaml`，程序会创建它并退出。
2. 编辑 `config.yaml`，检查监听地址和端口（默认 `127.0.0.1:5231`，仅本机可访问）。
3. 创建主管理员（会提示输入至少 10 位密码）：

   ```
   CometServer.exe --create-admin 你的名字 --owner
   ```

4. 再次运行 `CometServer.exe` 启动服务，浏览器打开 `http://127.0.0.1:5231/admin/` 登录后台。

`config.yaml` 含有登录签名密钥等安全配置，不要公开上传或发送给他人。

## 管理后台

- 数据面板：在线人数曲线、峰值与低谷、记录间隔可调。
- 玩家管理：搜索玩家，查看战绩、卡组、好友、装备、登录 IP；修改名字、卡组、好友；封禁账号、禁言、禁止改名；同 IP 账号查询。
- 对局历史、兑换码、广播与关服通知、维护模式。
- 管理员账号：主管理员可新建账号、设置权限、暂停；所有后台操作写入操作日志。
- 配置编辑：规则、商店、会话模板等保存前有差异确认，规则类配置保存后立即生效；监听端口、数据库路径、登录签名密钥需要重启。

## 数据与日志

- 数据库：EXE 旁的 `data\comet.db`（SQLite）。文件不存在时程序会自动创建数据库和数据表；旧数据库中缺少的新字段会在启动时自动补上。运行时旁边会出现 `-wal`、`-shm` 文件，属正常现象。
- 运行日志：EXE 旁的 `app.log`；后台操作日志：`logs\admin_audit.jsonl`。
- 更新前请先停止服务，并备份 `config.yaml` 和 `data` 文件夹。更新时用新文件覆盖 `CometServer.exe` 和 `admin_ui`；`config` 里你改过的文件不要被覆盖。

## 许可

程序二进制的使用和原样再分发条件见 [LICENSE.md](LICENSE.md)。构建依赖和第三方许可说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)；这些组件仍受各自许可证约束。

后台里的卡牌图片和卡牌资料来自游戏本身，相关权利归其权利人所有，仅用于服务端管理时识别卡牌。

## 反馈问题

提交问题时不要附上未脱敏的 `config.yaml`、数据库或日志。

## 开发致谢

本项目部分功能由 **OpenAI Codex** 辅助开发，包括外部配置、Vue 管理后台、测试与交接文档。项目由仓库维护者维护和发布。
