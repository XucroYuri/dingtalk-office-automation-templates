---
name: office:approval-zh
description: 中文办公审批指令，统一处理钉钉 OA 审批、待办审批检查，以及与飞书任务或通知联动的审批场景
argument-hint: "<审批查询或处理请求>"
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
  - mcp__dingtalk_workspace__*
---
<objective>
通过中文指令统一处理办公审批场景，优先覆盖钉钉 OA 审批、待办审批检查，以及审批结果同步到飞书任务或消息的协同流程。

路由规则：
- 如果请求明确是钉钉 OA、审批单、待我审批、我发起的审批，使用 `dingtalk_workspace`。
- 如果请求是审批结果同步、提醒或摘要发送到飞书，则先读取钉钉审批状态，再用 `lark-cli` 处理飞书侧动作。
- 如果目标审批系统不明确，先澄清审批平台、时间范围和审批类型。

默认执行模式：
- 优先读取审批状态、申请人、节点、当前处理人和时间范围。
- 优先输出审批摘要、待处理项和风险点。
- 对审批动作、催办或同步通知，除非用户明确要求立即执行，否则先给预览。
</objective>

<task>
$ARGUMENTS
</task>

<common_patterns>
- 钉钉：使用 `dingtalk_workspace` 查询 OA 审批、待办审批和催办对象
- 飞书联动：必要时使用 `lark-cli task` 或 `lark-cli im ... --format json`
</common_patterns>

<process>
1. 识别审批平台与审批类型。
2. 确认时间范围、申请人、审批状态或待处理范围。
3. 检查当前审批状态与关键节点。
4. 输出简明审批摘要，并说明下一步可执行动作。
5. 如需催办、通知或同步到飞书，先预览目标对象和内容后再执行。
</process>
