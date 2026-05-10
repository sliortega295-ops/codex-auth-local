# codex-auth-local

`codex-auth-local` 是一个只操作本地文件的 Codex CLI 多账号管理工具。

它管理的是 Codex CLI 使用的 `~/.codex/auth.json`，可以把不同账号的登录态保存成命名快照，并在需要时快速切换。它也可以调用官方 `codex login` / `codex logout`，让你通过官方渠道登录后自动保存账号。

本工具不联网、不查额度、不调用 OpenAI 私有接口、不打印 token。

## 适用系统

推荐环境：

- Linux
- WSL / WSL2
- macOS

已按 Linux 环境开发和测试。macOS 理论上可用，但剪贴板导入命令需要额外适配；普通文件导入、官方登录、保存、切换不受影响。

不推荐直接在原生 Windows PowerShell/CMD 中使用，因为工具默认使用 Unix 风格路径、文件权限和 `~/.codex` 目录。Windows 用户建议使用 WSL。

## 依赖

必需：

- Python 3.10+
- Codex CLI

可选：

- `nano` 或 `vi`：用于 `import-session-edit`
- `wl-paste`、`xclip` 或 `xsel`：用于 `import-session-clipboard`
- GitHub CLI `gh`：只有发布到 GitHub 时需要，工具本身不依赖

## 功能

- 保存当前 `~/.codex/auth.json` 为命名账号
- 在多个已保存账号之间切换
- 显示账号邮箱和刷新时间，不显示 token
- 调用官方 `codex login` 并保存登录结果
- 调用官方 `codex logout` 并提前备份当前认证文件
- 导入/导出 Codex 格式的 `auth.json`
- 将包含 `accessToken` / `sessionToken` 的会话 JSON 转换为 Codex `auth.json` 格式
- 自动备份切换前的当前 `auth.json`

## 不做什么

- 不隔离 Codex 会话记录、历史记录、日志或配置
- 不验证导入的 token 是否有效
- 不主动刷新 token
- 不查询额度或用量
- 不上传任何认证文件

## 安装

克隆仓库后，把脚本安装到 `~/.local/bin`：

```bash
git clone https://github.com/sliortega295-ops/codex-auth-local.git
cd codex-auth-local
install -m 755 codex-auth-local ~/.local/bin/codex-auth-local
```

确认 `~/.local/bin` 在 `PATH` 中：

```bash
command -v codex-auth-local
```

## 快速开始

保存当前账号：

```bash
codex-auth-local save default
```

通过官方 Codex 登录新账号，并保存为 `work`：

```bash
codex-auth-local login work
```

查看账号列表：

```bash
codex-auth-local list
```

切换回默认账号：

```bash
codex-auth-local switch default
```

如果 Codex 已经在运行，切换后需要重启 Codex 才能稳定生效。

## 中文帮助

内置帮助按三部分展示：

```bash
codex-auth-local help
codex-auth-local help 登录
codex-auth-local help 登出
codex-auth-local help 其他
```

也支持英文别名：

```bash
codex-auth-local help login
codex-auth-local help logout
codex-auth-local help other
```

## 登录相关

官方登录并保存账号：

```bash
codex-auth-local login <name>
```

强制使用官方设备码登录：

```bash
codex-auth-local login <name> --device-auth
```

导入已经是 Codex `auth.json` 格式的文件：

```bash
codex-auth-local import <name> /path/to/auth.json
```

导入包含 `accessToken` / `sessionToken` 的会话 JSON 文件：

```bash
codex-auth-local import-session <name> /path/to/session.json
```

打开编辑器粘贴会话 JSON，适合超长 token：

```bash
codex-auth-local import-session-edit <name>
```

从标准输入导入会话 JSON：

```bash
codex-auth-local import-session <name> -
```

注意：超长 token 直接粘贴到终端可能触发行长度限制，失败时建议使用 `import-session-edit`。

## 登出相关

官方登出：

```bash
codex-auth-local logout
```

官方登出，并删除本地保存的某个账号快照：

```bash
codex-auth-local logout --remove-account <name>
```

只删除本地账号快照，不调用官方登出：

```bash
codex-auth-local remove <name>
```

手动备份当前 `auth.json`：

```bash
codex-auth-local backup
```

## 其他命令

列出保存的账号：

```bash
codex-auth-local list
```

查看当前生效账号：

```bash
codex-auth-local current
```

保存当前账号：

```bash
codex-auth-local save <name>
```

切换账号：

```bash
codex-auth-local switch <name>
```

导出保存的账号：

```bash
codex-auth-local export <name> /path/to/out.json
```

覆盖已存在账号或文件时，加 `-f`：

```bash
codex-auth-local save <name> -f
codex-auth-local import-session-edit <name> -f
codex-auth-local export <name> /path/to/out.json -f
```

## 文件位置

```text
~/.codex/auth.json                 当前生效的 Codex 认证文件
~/.codex/auth-accounts/<name>.json 已保存的账号快照
~/.codex/auth.json.bak-*           自动或手动备份
```

## 安全说明

`auth.json`、`accessToken`、`sessionToken` 都是密码级敏感信息。不要把它们提交到 GitHub、粘贴到 issue、发到聊天窗口或分享给别人。

本仓库的 `.gitignore` 已忽略常见认证文件名和账号快照目录，但这不能替代你自己的检查。提交前建议运行：

```bash
git status --short
```

确认没有认证文件被加入版本控制。

## License

MIT
