# 钉钉办公自动化模板

> 基于 `dingtalk_workspace` MCP 的可复用钉钉办公自动化命令模板集合。

[English](README.md) · [贡献指南](CONTRIBUTING.md) · [许可证](LICENSE) · [版本说明](RELEASE-v0.1.0.md)

## 项目简介

本仓库用于沉淀可复用的钉钉办公自动化模板，适合接入助手系统、内部自动化平台、提示词路由器，以及基于 MCP 的办公工具链。

它关注的不是一次性操作，而是把钉钉常见工作流抽象为结构化、可维护、可扩展的命令模板。

## 核心亮点

- 提供覆盖钉钉核心办公场景的模板
- 提供双语统一办公路由入口
- 提供适合日常使用的中文子命令模板
- 默认遵循“先检查、先起草、先预览”的执行模式
- 模板结构清晰，适合内部复用与公开维护

## 覆盖场景

- 通讯录和部门检索
- 聊天消息与 DING 起草
- 日程查询与会议协调
- OA 审批检查与跟进
- 待办与任务类流程
- 办公自动化统一路由入口

## 模板索引

### 钉钉基础模板

- `commands/dingtalk/workspace.md`

### 办公路由模板

- `commands/office/workspace.md`
- `commands/office/workspace-zh.md`
- `commands/office/message-zh.md`
- `commands/office/calendar-zh.md`
- `commands/office/approval-zh.md`
- `commands/office/task-zh.md`

## 仓库结构

```text
.
|-- commands/
|   |-- dingtalk/
|   `-- office/
|-- CHANGELOG.md
|-- CONTRIBUTING.md
|-- LICENSE
|-- README.md
|-- README.zh-CN.md
`-- RELEASE-v0.1.0.md
```

## 设计原则

- 先检查状态，再执行变更
- 能起草就先起草
- 对审批、消息、日程操作保持明确边界
- 通过统一办公路由模板保留跨平台协同能力
- 提供适合中文团队直接使用的命令入口

## 快速开始

### 1. 准备钉钉访问能力

先确保 DingTalk MCP 环境和认证可用。如果认证失败：

```bash
dws auth login
```

### 2. 选择模板入口

- 钉钉单平台场景：使用 `commands/dingtalk/workspace.md`
- 统一办公路由场景：使用 `commands/office/workspace.md`
- 中文办公入口场景：使用 `commands/office/*-zh.md`

### 3. 保持安全执行方式

- 先检查当前状态
- 先起草或总结，再执行变更
- 写操作尽量保留确认或预览步骤

## 适用场景

- 为钉钉办公助手构建能力模板包
- 汇总审批、待办、日程信息
- 标准化 DING 和聊天消息起草流程
- 复用 MCP 驱动的办公自动化命令模板

## MCP 基础能力

本仓库模板默认依赖 `dingtalk_workspace` MCP 提供：

- 通讯录与组织检索
- DING 草稿与聊天动作
- 待办
- OA 审批
- 日程检查

## 说明

- 本仓库不包含账号、组织专属 ID、密钥或私有环境配置。
- 如果你的助手运行环境有额外约束，可以按需要调整模板说明、路由规则和执行流程。

## 参与贡献

欢迎贡献，但建议保持以下约束：

- frontmatter 稳定
- 路由清晰
- 审批与消息流程边界明确
- 中英文文档同步维护

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

本仓库使用 MIT License，见 [LICENSE](LICENSE)。
