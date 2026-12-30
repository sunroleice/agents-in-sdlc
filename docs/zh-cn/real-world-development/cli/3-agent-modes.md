---
title: "练习 3 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 协商方案，使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式下检查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已先为项目添加了一项小功能。更大的改动则需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作方式，帮助我们以正确的方法构建正确的功能。本课是系列练习的第一节：从议题开始开发功能，确保代码有效、行为符合预期，最后成功合并到项目中。

> [!NOTE]
> 后续功能工作将沿用同一个对话和分支。通常，不同类型的文件会分别使用不同分支或 PR；本练习为了聚焦核心概念而简化了流程。

本练习将完成以下任务：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 检查代码。
- 在转发的浏览器中手动验证功能。

继续完成该功能时，你还将更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并打开功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商筛选游戏。待办议题描述了这项功能，但组合多个类别等细节需要在编码前确认。你将使用 Plan 模式确定这些决定，然后授权 Autopilot 在明确范围内实现功能。

## 背景

在开发流程中引入 AI 编码智能体，并不会改变基本原则；这些原则反而更加重要。大多数开发者的工作流程大致如下：

1. 从描述待办事项的已创建议题开始。
2. 制定实现计划。
3. 编写并检查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但通常只是上述流程的不同变体。

遵循这一标准流程，可以确保 AI 生成的代码满足需求，并像手写代码一样经过验证。

## 对话模式

**对话模式**决定智能体可以自主执行多少操作。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式之间切换：

- **Interactive**：你与智能体协作。智能体提出更改建议，并等待你的输入后再继续。
- **Plan**：智能体先制定计划，在此模式下不能编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并反复迭代，直到完成任务。

先使用 Plan 模式，检查计划后再用 Autopilot 实现。

## 从议题开始

开始筛选功能前，返回 Codespace，并确认存储库和终端已准备就绪：

1. 返回 Codespace。如果它已停止，请重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main`，然后创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **议题** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，并返回 **会话** 选项卡。

现在提示开头会出现 `#7`（或类似编号）。`#` 可将 GitHub 上的议题或拉取请求（PR）添加到上下文中。

## 规划筛选功能

规划能让你在交给 Copilot 实现功能或执行任务之前，先确定实现方案。对于复杂工作，花些时间规划总是有益的。切换到 Plan 模式，并要求 Copilot 制定计划：

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会先探索项目，再确定最佳方案并制定计划。

3. Copilot 可能会询问筛选功能的行为细节。根据你的偏好回答；这些问题没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动检查计划。
6. 如果计划与已确定的决策不符，请要求 Copilot 修改。

## 批准 Autopilot

计划编写并审查完毕后，就可以开始实现。使用 Autopilot 让 Copilot 执行任务。

Autopilot 会让 Copilot 反复处理问题，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或你所安装版本中含义相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按照计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先检查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再将检查视为已完成。

## 检查并验证实现

代码生成后，应像合并其他代码一样先进行审查。检查代码并运行网站，确认功能正常：

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能实现和测试。
3. 将结果与议题及规划阶段的决定进行比较。
4. 检查完毕后按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查的输出，并要求 Copilot 修复任何失败。

## 探索新功能

代码看起来不错，但能否正常运行？像之前一样启动应用，通过 Codespaces 转发端口打开网站：

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 尝试按类别筛选、按发行商筛选，以及按计划中确定的方式组合条件。
4. 确认重置和无结果时的行为符合议题要求和你的决定。
5. 返回 Codespace，并要求 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你已使用不同的对话模式构建并检查功能。本练习中，你：

- 从 GitHub 议题开始了新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 检查了代码。
- 在转发的浏览器中手动验证了功能。

下一步将[深入了解代码生成过程，使用自定义指令][next-lesson]确保代码遵循文档化的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
