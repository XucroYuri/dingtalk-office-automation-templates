# DingTalk Office Automation Templates

Reusable DingTalk command templates built on top of the `dingtalk_workspace` MCP server.

中文说明见 [README.zh-CN.md](README.zh-CN.md)。

## Scope

This repository packages reusable command templates for:

- contacts and department lookup
- chat and DING drafting
- calendar checks and meeting coordination
- OA approval inspection and follow-up
- todo and task-style work management
- workspace-level routing for common DingTalk office automation tasks

## Included Templates

- `commands/dingtalk/workspace.md`
- `commands/office/workspace.md`
- `commands/office/workspace-zh.md`
- `commands/office/message-zh.md`
- `commands/office/calendar-zh.md`
- `commands/office/approval-zh.md`
- `commands/office/task-zh.md`

## Repository Layout

```text
commands/
  dingtalk/
  office/
README.md
README.zh-CN.md
CONTRIBUTING.md
LICENSE
.gitignore
```

## Design Principles

- inspect first, mutate second
- draft before send when possible
- keep approval, message, and calendar operations explicit
- support Chinese command entry points for daily office use
- keep cross-platform coordination possible through a unified office router

## MCP Baseline

Typical DingTalk operations are expected to use the `dingtalk_workspace` MCP server for:

- contacts and org lookup
- DING drafts and chat actions
- todos
- OA approvals
- calendar checks

## Suggested Usage

1. Ensure DingTalk authentication is available.
2. Reuse the templates directly or adapt them to your own assistant environment.
3. Keep drafts and previews in the loop for write actions.

## Notes

- If DingTalk authorization fails, the user should run `dws auth login`.

## License

This repository is released under the MIT License.
