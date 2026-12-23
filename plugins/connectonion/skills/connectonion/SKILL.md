---
name: connectonion
description: Use when someone asks to install ConnectOnion, diagnose a missing co CLI, choose machine or project setup, or link bundled skills. 安装或检查 ConnectOnion。
---

# ConnectOnion setup

Check `co --version` in the agent's terminal. If missing, check the active Python environment and PATH. For a requested install, use `pip install connectonion` with Python 3.11+ for current source compatibility. Verify again, then run `co doctor` for read-only diagnostics. Report the failing check without exposing credentials.

## Choose the requested scope

Installation alone needs no initialization. Explain the effects before running a setup command.

- `co init --no-rem --no-host` sets up the machine identity, profile, bundled skill links and command index without starting the Host or setting up REM.
- `co init --no-rem` also starts the always-on Host.
- `co init` includes the Host and builds the first experimental REM notebook. It can grant access to local sessions and connected mailboxes, include future mailboxes, run models and schedule upkeep without prompting. Obtain explicit consent for collection, model processing and background work first.
- `co init ./` initializes the current project. Confirm the working directory matches the requested project.

## Find commands and skills

Use `co commands` for the full command list and check specific help such as `co init --help` before using options. If the installed version lacks a command, explain the mismatch.

Use `co skills discover` to find installed skills and `co skills list` to inspect visibility. For requested changes, `co skills link` links bundled skills into Claude Code and Codex, `co skills copy NAME` copies a discovered skill, and `co skills index` refreshes generated command instructions. Replace NAME with the discovered name.
