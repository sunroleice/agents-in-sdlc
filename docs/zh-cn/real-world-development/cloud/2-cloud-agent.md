---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务，例如未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成任务后，它会创建草稿 PR，供开发者审查。这样可以将繁琐任务交给智能体处理，加快开发流程，让开发者专注于更重要的工作。

本练习将探索以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围清晰的议题。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初承包网站开发的团队没有留下足够的文档，因此第一项工作是为应用中所有导出的函数添加 TSDoc 文档注释。

设计团队也希望改进游戏发现方式。他们想在每款游戏的详情页显示同类别的其他游戏，方便用户继续浏览。当前不需要精致的实现，只需能用于用户体验验收测试。该功能目前是阻塞项，但还有优先级更高的议题。

这类任务很容易被不断推迟，因此适合分配给云智能体异步处理。开发者可以继续处理其他工作，之后再回来审查 Copilot 的结果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发者一样在后台执行任务。你可以通过多种方式使用它，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。任务进行中或完成后，你都可以查看 Copilot 会话。提出的方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 明确任务范围的重要性

GitHub Copilot 并非魔法，不能替代思考。即使看似简单的操作，深入分析后也会发现复杂性，因此应[谨慎界定云智能体任务的范围][cloud-agent-best-practices]。把它当作 AI 结对编程伙伴：分阶段开展工作、学习、试验并不断调整。引入生成式 AI 不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其作用。如果已完成自定义指令练习，就已经看到 `.github/copilot-instructions.md` 的效果；如果没有，也可以现在快速查看。将任务分配给云智能体之前，先只读检查存储库中的指令文件，以便稍后观察它们的影响。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：查看 `applyTo` frontmatter；它会将指令应用于 `**/*.test.ts` 文件。

在下一节将 **Code lacks documentation** 议题分配给云智能体时，注意检查 PR 中的 TSDoc 注释、TypeScript 约定和文件注释头。这些要求来自上述指令文件，稍后的练习还会再次检查。

## 为云智能体设置开发环境

代码任务通常需要特定环境和设置脚本，确保工具可用且项目状态正常。将任务分配给以类似软件工程师方式工作的 Copilot 时也是如此。

云智能体使用 [GitHub Actions][github-actions] 环境。你可以在 `.github/workflows/copilot-setup-steps.yml` 中创建[专用设置工作流][setup-workflow]，在智能体开始工作前运行，以安装开发工具和依赖项。本实验已提前配置该工作流，其中包括 Node.js、项目依赖项、端到端测试所需的浏览器，以及单个 Astro 应用所用的已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中手动运行这些设置步骤进行测试
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为这些步骤所需的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果不在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现已使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，使构建和测试有数据可用。
      - name: Set up the database
        run: npm run db:setup
```

该文件与其他 GitHub 工作流类似，但有几点值得注意：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动运行工作流。等待 Copilot 使用工作流前，可以先确认它运行成功。

## 添加文档

大多数项目都存在文档过期或缺失的问题，这会降低工作效率，也增加维护代码库或帮助新开发者上手的难度。Copilot 擅长生成文档，因此很适合处理这类技术债务。它会在后台生成所需文档，后续练习中再审查结果。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新创建的拉取请求（PR），标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会在 PR 中创建待办列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中生成待办列表，因为它正在创建环境（运行前面介绍的工作流）、分析项目并确定解决方案。

13. 检查任务列表及 Copilot 准备完成的工作。
14. 在拉取请求时间线中向下滚动，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何探索代码、分析当前状态、思考并确定计划，以及编写代码。

这可能需要几分钟。云智能体的主要目标之一是异步执行任务，让开发者可以专注于其他工作。接下来利用这一点，再向 Copilot 云智能体分配一个任务，然后转而为应用编写功能代码。

## 在游戏详情页添加相关游戏

云智能体的一大优势是可以拆分工作：你处理一项任务时，它可以处理另一项。为设计团队添加相关游戏区域未必耗时，但这段时间也可以用于其他工作，因此将任务分配给云智能体：

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择空白议题模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，议题的第一条评论会出现一组 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项任务。云智能体会像软件工程师一样工作，因此无需持续监控；任务完成后再审查即可。现在可以开始创建并使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。你可以将议题分配给云智能体，让它异步处理技术债务、构建新功能，或协助将代码迁移到其他框架。

本练习探索了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围清晰的议题。
- 将议题分配给 Copilot。

云智能体正在后台工作，现在可以开始创建并使用自定义智能体。云智能体也可以使用 [MCP 服务器][cloud-agent-mcp]，并能读取前面模块中介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
