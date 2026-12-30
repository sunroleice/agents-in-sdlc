---
title: "练习 10 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流程、两个拉取请求、可复用的自定义配置及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的完整工作流程中使用 GitHub Copilot CLI。你完成了以下工作：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题开始，使用 Plan 模式确定方案、使用 Autopilot 模式实现，并在 Interactive 模式下检查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，检查需求、覆盖率、技能结果和浏览器证据。
- 检查完整的筛选功能更改，并为筛选 PR 授权 Agent Merge。
- 探索用于管理上下文、模型和共享，以及可选云委派的斜杠命令。

## 交付的内容

本工作坊包含两个 PR 里程碑，每个 PR 都从更新后的 `main` 分支创建自己的分支：

1. **星级评分**：在游戏卡片上显示现有 `starRating`，并明确标记尚未评分的状态。
2. **筛选和质量工作流**：实现筛选、更新指令并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到打开 PR，你始终使用同一个对话和分支。为了简化工作坊，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过自动化测试、亲自检查浏览器，以及使用 Copilot 通过 MCP 探索浏览器等方式检查代码。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在创建 PR 前结合这些结果，检查了需求和测试覆盖率。

新增测试应弥补真实缺口；QA 检查后确认无需添加测试，也可能是正确结果。授权合并前应检查代码和证据；更改后应重新生成受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置文件，并设置了 MCP 服务器。可在不同对话中复用这些配置，并根据团队需求进行调整。指令用于设定标准，技能用于说明可重复的任务，自定义智能体用于定义专业角色，MCP 服务器则用于连接外部工具。检查实际更改和工具结果，不要只看智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在开始构建前梳理方案，使用 **Interactive** 持续参与范围明确的更改，使用 **Autopilot** 处理范围清楚的任务。日常编辑可选择速度更快的模型，复杂工作则可使用能力更强的模型。

上下文和基础设施同样重要。清晰说明希望构建*什么*、*为什么*以及*如何*构建，会显著影响输出。

## 深入探索

你已完成核心工作流程。还可以了解以下 CLI 功能：

- `/review`：要求代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

提升工具使用能力的最好方式就是持续使用它。可以将 Copilot 用于生产代码、个人项目，或那个多年来一直想做却尚未动手的小应用。与团队分享经验，也向团队学习。别忘了继续查阅文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。如需比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
