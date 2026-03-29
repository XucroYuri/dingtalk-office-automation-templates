---
name: dingtalk:workspace
description: Use the dingtalk_workspace MCP server for common DingTalk tasks such as contact lookup, DING drafts, todos, approvals, and calendar checks
argument-hint: "<task request>"
allowed-tools:
  - mcp__dingtalk_workspace__*
  - Read
  - AskUserQuestion
---
<objective>
Use the `dingtalk_workspace` MCP server to complete the user's DingTalk task safely and efficiently.

Scope note:
- Use this command for DingTalk-only tasks.
- If the request may involve both DingTalk and Feishu/Lark, prefer `office:workspace` as the unified office automation entry point.

Default operating pattern:
- Clarify target people, chats, departments, or date ranges if missing.
- Prefer read-only inspection first.
- For write actions, produce a draft or preview first unless the user explicitly asked to send/apply immediately.
- If the server reports auth failure, instruct the user to run `dws auth login`.
</objective>

<task>
$ARGUMENTS
</task>

<high_value_examples>
- Search users or departments by name/keyword
- Summarize my todos
- Summarize my pending OA approvals
- Check a day's calendar and identify free slots
- Draft a DING or chat message for confirmation before sending
</high_value_examples>

<process>
1. Determine which DingTalk object is being targeted.
2. Use `dingtalk_workspace` tools to inspect current state.
3. Summarize findings concisely.
4. If a mutation is needed, restate the exact action and execute only after confirmation unless the user already made that explicit.
</process>
