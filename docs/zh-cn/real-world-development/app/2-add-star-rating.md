---
title: "课程 2 - 添加星级评分：快速上手"
description: "在 GitHub Copilot app 中启动第一个智能体会话，对游戏卡片进行小幅修改，并通过第一个拉取请求合并更改。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

浏览过工作区并尝试快速聊天后，现在启动一次**智能体会话**，开始修改项目。先从小改动入手：游戏数据中已有星级评分，但主页的游戏卡片尚未显示。接下来让智能体显示评分、检查更改，并将其作为第一个拉取请求合并。

本课将完成以下任务：

- 启动智能体会话，并了解会话的结构。
- 让智能体对项目进行一项范围明确的小改动。
- 在工作区差异视图中检查更改。
- 在本地运行应用，并在浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，该评分已显示在游戏详情页中，但主页的游戏卡片只显示标题、类别、发行商和说明。作为热身练习，让智能体在每张卡片上显示已有评分。这项小型、独立的更改非常适合作为第一个会话任务。

## 会话的组成

**会话**是与智能体的对话，并在独立工作区中运行。每个会话都有**专用的 Git 工作树和分支**，因此可以同时运行多个会话（例如一个添加功能，另一个修复 bug），而不会造成更改冲突。会话按存储库分组显示在侧边栏中，选择任一会话即可切换。

会话中包含三类内容：与智能体的**对话**、智能体探索和编辑文件时的**工具活动**，以及包含差异的**已更改文件**列表。

## 启动会话并请求更改

启动新会话以探索项目并实现功能。[设置应用时][prior-lesson]，你已从 GitHub 存储库添加项目。现在为该存储库创建新会话并请求更改：

1. 返回（或打开）GitHub Copilot app。
2. 选择侧边栏顶部的 **+**，启动会话。
3. 为存储库选择 `tailspin-toys`。
4. 在提示框下方选择 **new working tree** 和 **Interactive** 模式。使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot app 会先创建新的工作树，即项目的隔离副本。然后它会探索项目，找到需要更新的文件并生成代码。现在，你已通过 Copilot app 添加了新功能。

## 检查差异

所有 AI 生成的更改都应在合并前检查，即使是小改动也不例外。下面直接在 Copilot app 中查看更改：

1. 在应用右上角选择 **Toggle review panel**。在打开的面板中选择 **Changes**，查看更改文件及其差异。

   ![GitHub Copilot app 顶部工具栏，其中箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 查看 `GameCard.astro` 中新增的代码。它是显示游戏详情的核心文件。代码应与以下内容类似：评分存在时显示评分，`starRating` 为 `null` 时显示 `No rating yet`：

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性，因此实际代码可能与示例不同，但实现应大致相似。

## 检查更改

打开浏览器前，先审查智能体自动运行的检查结果。确认测试覆盖数值类型的 `starRating` 和 `null` 回退状态。缺少先决条件或跳过检查不算通过；批准任何安装请求前，请先审查。

不要只读代码就假定它能正常运行。让 Copilot 启动网站，并在浏览器画布中检查更新后的 UI：

> [!TIP]
> 画布是 Copilot app 中的交互式小组件。稍后你将探索自定义画布，甚至创建自己的画布；本课先使用内置浏览器画布。

1. 使用以下提示让 Copilot 启动应用并在浏览器画布中打开页面：

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. 稍等片刻，应用将启动，Copilot app 内会打开浏览器窗口。
3. 确认已评分的游戏卡片显示满分为五分的评分值。
4. 完成后，使用以下提示让 Copilot 停止为此会话启动的开发服务器，并关闭浏览器画布：

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 创建并合并第一个拉取请求

功能已完成，现在创建拉取请求（PR），将新代码合并到现有代码库：

1. 选择右上角的 **Create PR**。
2. 如果系统提示，请选择 **Sign in with your browser**，并按照提示完成身份验证。
3. 如果 Copilot 说明存储库策略要求先关联议题才能创建 PR，请确认它应遵循此流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查面板中打开 PR。可在此按需检查拉取请求。
6. 准备就绪后，选择 **Ready to merge**。
7. 在新对话框中选择 **Merge pull request**，合并拉取请求。

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot app 发布了第一个更改。具体来说，你：

- 启动了智能体会话，并了解了会话的结构。
- 指示智能体对游戏卡片进行一项范围明确的小改动。
- 在工作区差异视图中检查了更改。
- 在本地运行应用，并在浏览器中确认了星级评分。
- 打开 PR 1、检查其验证结果，并明确执行了合并。

下一步将[从筛选议题开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]
- [关于 GitHub Copilot app][about-copilot-app]
- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#安装并配置-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
