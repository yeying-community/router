# Codex 会话归档与跨设备恢复技术方案

> `Draft` · v0.1 · 2026-12-03 · [评审任务 Project 287](https://project.yeying.pub/single/task/287) · [背景讨论 Project 282](https://project.yeying.pub/single/task/282)
>
> 方案负责人、评审人和开发窗口待确认

## 0. 摘要

用户在电脑 A 用 Codex，Router 保存对话。换到电脑 B 后，从 Router 网页选择会话下载 JSON，用夜莺配置器导入原版 Codex，继续聊天。

## 1. 背景与问题定义

当前 Router 的响应 ID 绑定用于定位上游渠道。本方案解决换设备后的文字对话恢复。工作区、终端和工具状态另行处理。 [现有 Responses 行为](Responses有状态会话兼容性.md)

## 2. 需求与约束

归档由用户主动开启。Router 网页提供本人会话的查看、下载和删除。用户按标题和时间选会话，钱包登录在 Router 网页完成。

## 3. 方案对比

| 维度 | A · 夜莺 Router 归档与导入 | B · OpenAI Codex Cloud |
| --- | --- | --- |
| 执行与工作区 | Codex 在当前电脑运行。换机只恢复已归档的文字，项目文件由用户另行准备 | 任务和改动留在 OpenAI 托管的工作区，原电脑关机后任务也能继续。 [云端环境](https://learn.chatgpt.com/docs/environments/cloud-environments) |
| 换设备怎么继续 | 从 Router 网页下载 JSON，在第二台电脑导入 Codex 并关联原归档 | 在支持的桌面、网页或手机直接打开同一个云任务。 [跨设备续接](https://learn.chatgpt.com/docs/environments/cloud-environments#continue-on-web-or-mobile) |
| 已有本地对话 | 从用户开启归档时开始保存经 Router 的对话，换机可导入已归档部分 | IDE 可携带本地上下文和源码改动创建新云任务。原会话的 Handoff 目标是已连接的主机。 [云端委派](https://learn.chatgpt.com/docs/prompting#cloud-delegation-ide--cloud) · [Handoff](https://learn.chatgpt.com/docs/remote-connections#hand-off-a-chat-between-hosts) |
| 夜莺 Router 接入 | 两台电脑继续使用夜莺 Router。夜莺负责归档、权限和导入兼容 | CLI `0.173.0` 创建云任务时可传模型及 provider 标识，请求没有本机 `base_url` 或 API Key 字段。云任务能否接入夜莺 Router 尚未实测。 [云任务创建源码](https://github.com/openai/codex/blob/rust-v0.173.0/codex-rs/cloud-client/src/prewarm.rs) |

新任务可以直接在 Codex Cloud 启动时，方案 B 的换机步骤更少。本期面向本地使用夜莺 Router 的用户，要求换机后恢复已归档的对话并继续走 Router，因此建议采用 A。

## 4. 详细设计

1. **保存**。Router 按鉴权账户、会话 ID、轮次 ID 将新增用户文字和已完成的助手文字写入 PostgreSQL。多次工具请求和上游重试按轮次去重，无法确认完整的轮次标记缺口。 [Router 数据结构](../../architecture/数据结构.md)
2. **导入**。在 Router 网页下载带版本和会话标识的 JSON。配置器选文件并预览标题，在本地转成 Claude Code 会话格式，由 Codex App Server 创建会话。 [官方导入接口](https://learn.chatgpt.com/docs/app-server#detect-and-import-external-agent-config)
3. **续写**。配置器打开 Router 确认页，用户用网页登录状态将新的 Codex 会话关联到原记录。Router 核对归属和导出版本后切换写入来源，重复提交安全。只有本人可以操作，日志只记状态和计数。

用户侧接口提供列表、导出、删除和绑定。归档按账户和更新时间查询，消息按会话和序号读取。导出 JSON 包含格式版本、归档 ID、修订号和有序消息。拟议接口随实现纳入 OpenAPI。

## 5. 实施、发布与回滚

评审后并行开发 Router 归档、网页入口和 Windows 导入，再用测试账户完成联调。出现串话、越权或推理回归时关闭归档入口，已有持久化记录保留，推理继续。

## 6. 测试与验证

- **已实测**。Windows Codex CLI `0.171.0-alpha.13.2` 能导入两轮文字，重复导入无副本，源文件追加一轮后更新了原会话。
- **待验收**。A 聊两轮，B 导入后能读回原文、接着问，第三轮出现在 Router 同一条会话中。同时检查断流、重复请求和跨账户访问。

## 7. 风险与应对

工具中间响应、压缩摘要可能被误收录，无法确认完整时标记缺口。Codex 版本升级可能改变导入行为，每个支持版本需通过导入回归。

## 8. 可观测性与排查

记录归档失败、识别缺口、导入失败和关联冲突。异常时依次核对采集、数据库写入和导入返回状态。灰度前比对启用归档前后的推理延迟。

## 9. 评审清单

- [x] 已写明方案对比、数据流程、验证与回滚。
- [ ] 确认归档保留期限、支持的 Windows Codex 版本和双机联调环境。

## 附录 A · AI 协作记录

- **A.1 工具与时间**。2026-12-03 使用 Codex 起草，依据 Router 当前实现、官方导入文档和隔离实验。
- **A.2 请求与产出**。按社区模板梳理 Router 保存、用户选 JSON 和本地导入。草案沿用讨论中的网页钱包登录与本地文件导入。
- **A.3 人工判断**。方案待社区评审，隔离导入实验已验证，完整双机流程待验收。 [社区技术方案模板](https://github.com/yeying-community/book/blob/main/yeying/specification/TECHNICAL_PROPOSAL.md)
