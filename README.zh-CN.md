# 钉钉办公自动化模板

基于 `dingtalk_workspace` MCP 的可复用钉钉办公自动化命令模板集合。

English version: [README.md](README.md)

## 仓库范围

本仓库沉淀了以下场景的可复用模板：

- 通讯录和部门检索
- 聊天消息与 DING 起草
- 日程查询与会议协调
- OA 审批检查与跟进
- 待办与任务类工作流
- 办公自动化统一路由入口

## 内置模板

- `commands/dingtalk/workspace.md`
- `commands/office/workspace.md`
- `commands/office/workspace-zh.md`
- `commands/office/message-zh.md`
- `commands/office/calendar-zh.md`
- `commands/office/approval-zh.md`
- `commands/office/task-zh.md`

## 目录结构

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

## 设计原则

- 先检查状态，再执行变更
- 能起草就先起草
- 对审批、消息、日程场景保持明确的动作边界
- 提供中文命令入口，适合日常办公使用
- 通过统一的办公路由模板保留跨平台协同能力

## MCP 基础能力

典型钉钉能力依赖 `dingtalk_workspace` MCP：

- 通讯录与组织检索
- DING 草稿与聊天动作
- 待办
- OA 审批
- 日程检查

## 使用建议

1. 先确保钉钉认证可用。
2. 直接复用模板，或按自己的代理环境进行改造。
3. 对发送、审批跟进、同步提醒等动作，默认保留草稿或预览步骤。

## 说明

- 仓库不内置账号、凭据和组织配置。
- 如果钉钉授权失败，运行 `dws auth login`。

## 许可证

本仓库使用 MIT License。
