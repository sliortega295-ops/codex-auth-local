# codex-auth-local

Local-only account switcher for Codex CLI `auth.json`.

`codex-auth-local` manages multiple local snapshots of `~/.codex/auth.json` and lets you switch between them. It also wraps the official `codex login` / `codex logout` commands so a newly logged-in account can be saved under a local name.

It does not call OpenAI APIs, does not check usage or quota, and does not print tokens.

## What It Does

- Save the current `~/.codex/auth.json` as a named account.
- Switch the active `~/.codex/auth.json` to a saved account.
- List saved accounts with email and refresh time.
- Run official `codex login`, then save the result.
- Run official `codex logout`, with a local backup first.
- Import/export Codex-format `auth.json` files.
- Convert `accessToken` / `sessionToken` session JSON into Codex `auth.json` format.

## What It Does Not Do

- It does not isolate Codex history, sessions, logs, or config.
- It does not verify whether imported tokens are valid.
- It does not refresh tokens itself.
- It does not query private usage/quota endpoints.

## Install

Clone the repo and copy the script into your PATH:

```bash
git clone https://github.com/sliortega295-ops/codex-auth-local.git
cd codex-auth-local
install -m 755 codex-auth-local ~/.local/bin/codex-auth-local
```

Make sure `~/.local/bin` is in your `PATH`.

## Quick Start

Save your current account:

```bash
codex-auth-local save default
```

Log in through the official Codex flow and save the new account:

```bash
codex-auth-local login work
```

List accounts:

```bash
codex-auth-local list
```

Switch accounts:

```bash
codex-auth-local switch default
```

Restart Codex after switching if it was already running.

## Help

The built-in Chinese guide is grouped into three sections:

```bash
codex-auth-local help
codex-auth-local help 登录
codex-auth-local help 登出
codex-auth-local help 其他
```

English aliases also work:

```bash
codex-auth-local help login
codex-auth-local help logout
codex-auth-local help other
```

## Commands

### Login

```bash
codex-auth-local login <name>
```

Runs official `codex login`, then saves the resulting `~/.codex/auth.json` as `<name>`.

```bash
codex-auth-local login <name> --device-auth
```

Forces the official device-code login flow.

```bash
codex-auth-local import <name> <file>
```

Imports a file that is already in Codex `auth.json` format.

```bash
codex-auth-local import-session-edit <name>
```

Opens an editor where you can paste a session JSON containing `accessToken` and `sessionToken`. This is safer for very long tokens than pasting directly into terminal stdin.

```bash
codex-auth-local import-session <name> <file>
```

Imports a session JSON file containing `accessToken` and `sessionToken`.

### Logout

```bash
codex-auth-local logout
```

Runs official `codex logout`. The current `auth.json` is backed up first.

```bash
codex-auth-local logout --remove-account <name>
```

Runs official logout and removes a saved local account snapshot.

```bash
codex-auth-local remove <name>
```

Deletes only the saved local account snapshot. It does not run official logout.

### Other

```bash
codex-auth-local list
codex-auth-local current
codex-auth-local save <name>
codex-auth-local switch <name>
codex-auth-local backup
codex-auth-local export <name> <file>
```

Use `-f` with save/import/export commands to overwrite existing files.

## File Layout

```text
~/.codex/auth.json                 # active Codex auth file
~/.codex/auth-accounts/<name>.json # saved account snapshots
~/.codex/auth.json.bak-*           # automatic backups
```

## Security Notes

Treat every auth JSON and session JSON as password-level sensitive. Do not commit them, paste them into issue trackers, or share them in chat.

This repository intentionally includes a `.gitignore` that ignores common auth JSON filenames and local account snapshot directories.

## License

MIT
