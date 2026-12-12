# Codex 跨设备会话续接技术方案

> `Draft` · v0.2 · 2026-12-04 · [评审任务 Project 287](https://project.yeying.pub/single/task/287) · [背景讨论 Project 282](https://project.yeying.pub/single/task/282)

## 0. 摘要

**主方案采用 Codex App 原生 SSH 连接和自托管 Codex App Server。** 用户在任一 Windows 客户端打开同一个远端项目，选择原会话继续。会话、项目文件和终端都在远端主机上，夜莺 Router 负责转发模型请求。 [Codex SSH 连接说明](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host)

## 1. 背景与问题定义

用户换电脑后需要接着做同一个任务，并继续使用夜莺 Router。首期覆盖在远端项目创建的会话。已有本地会话可另测 Codex 的 Handoff。上游账号切换仍按 Router 的 Responses 续接策略处理。 [Codex Handoff](https://learn.chatgpt.com/docs/remote-connections#hand-off-a-chat-between-hosts) · [现有 Responses 行为](Responses有状态会话兼容性.md)

## 2. 需求与约束

两个客户端都要能通过 SSH 登录同一远端账号。远端登录 Shell 的 `PATH` 要能找到 `codex`，远端账号能访问项目和 Codex 会话目录。首次打开项目由用户确认信任。Router 的 URL、模型与 API Key 配在运行 App Server 的远端账号下。 [Codex SSH 连接说明](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host)

## 3. 方案对比

| 方案 | 执行和保存位置 | 换设备方式 | 夜莺 Router 接入 |
| --- | --- | --- | --- |
| **自托管 App Server + SSH** | 用户或团队的远端主机 | 连接同一主机，直接打开原会话 | 在远端配置 Router，客户端共用远端项目和模型配置 |
| Router 归档与导入 | 各自电脑运行 Codex，Router 另存文字对话 | 下载 JSON，再导入目标电脑的 Codex | 继续走 Router，需要开发归档、导出和导入 |
| OpenAI Codex Cloud | OpenAI 托管工作区 | 从受支持的客户端打开同一云任务 | 自定义夜莺 Router 接入待验证。 [Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments#continue-on-web-or-mobile) |

## 4. 详细设计

```mermaid
flowchart LR
    A["Windows Codex App A"] -->|SSH| S["远端 Codex App Server"]
    B["Windows Codex App B"] -->|SSH| S
    S --> H["远端项目与原生会话记录"]
    S -->|Responses API| R["夜莺 Router"]
    R --> M["上游模型"]
```

1. **远端主机**。安装 Codex 并配置夜莺 Router。App 通过 SSH 在远端启动 App Server。远端 Codex 在自己的会话目录写入历史，后续客户端从同一目录打开原会话。
2. **Windows 客户端**。用现有 OpenSSH 别名连接，选择远端项目。配置器首期可复用该别名并打开 Codex 的 SSH 设置，由用户启用连接和确认项目。 [Codex 官方连接链接](https://learn.chatgpt.com/docs/reference/commands#settings)
3. **自动预填**。隔离实验中，App 读取 `$CODEX_HOME/codex-app/config.json` 里的 SSH 别名和远端目录，经 `codex://codex-app/apply-config` 加载后弹出「信任文件夹」。配置器集成时按支持版本复测，手动的 SSH 设置入口可以独立使用。

## 5. 实施、发布与回滚

评审后先用两台 Windows 和带模型权益的测试 Router Key 联调，再将 SSH 连接预填接入配置器。需要撤回时，移除配置器添加的连接配置，远端已有会话和工作区仍可在原主机打开。

## 6. 测试与验证

**环境**。UU 的一台 Windows 运行实际 Codex App，WSL 提供隔离的 OpenSSH 和 Codex App Server。推理端为本地 Responses 模拟接口，使用测试 Key。单 App 实验确认的版本为 Windows App `26.1120.6357.0`、远端 App Server `0.151.0`。

| 实验 | 结果 |
| --- | --- |
| **重启 App 后续接** | 在远端项目发消息后关闭 App。重新启动并打开原会话，第二次请求带上了上一轮提问和回复，App 显示了续接结果。 |
| **同一台 Windows 上的两个 App 同时在线** | A、B 使用各自的配置和缓存。A 创建会话后保持打开。B 新启动后找到了这条会话，读到旧消息并继续发消息。A 无需刷新就显示了 B 的消息和回复。两个进程当时都在线，两个轮次写入了远端同一份会话记录。 |

双 App 实验同时核对了界面、远端会话文件和模拟接口请求。B 的 `POST /v1/responses` 带有 A 的问题、A 的回复和 B 的新消息。A、B 的实验截图与检查结果保存在 UU 的 `E:\YeyingCodexDualApp20261204`。

**待验收**。两台物理机连同一主机、真实夜莺 Router 推理、任务执行中断线重连，以及两个客户端同时提交时的表现。

## 7. 风险与应对

远端主机休眠、断网或会话目录丢失都会影响继续使用。试点需确定主机的可用性、会话目录备份方式和 SSH 账号授权。App 升级后复测远端项目发现、对话续接和连接预填。

## 8. 可观测性与排查

按 SSH 登录、远端 `codex` 启动、项目及会话读取、Router 推理四步定位。桌面连接日志确认 App Server 是否已连接，远端会话文件和 Router 请求记录确认续接与推理是否完成。

## 9. 评审清单

- [x] 实际 Windows App 重启续接、双 App 续接及界面更新。
- [ ] 确定试点主机、支持版本和配置器接入范围。
- [ ] 完成两台物理机与真实 Router 验收。

## 附录 A · AI 协作记录

- **A.1 工具与时间**。2026-12-03 至 2026-12-04 使用 Codex 起草并更新，依据实际 Windows App、OpenSSH 和模拟 Responses 接口的实验结果。
- **A.2 请求与产出**。沿用社区模板，将自托管 App Server 设为主方案，保留原归档导入方案供评审比较。 [社区技术方案模板](https://github.com/yeying-community/book/blob/main/yeying/specification/TECHNICAL_PROPOSAL.md)
- **A.3 人工判断**。主机选择、连接配置器集成和正式验收待评审。
