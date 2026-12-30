---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也需要修改多个文件并运行测试。开发者往往需要找到相关文件、进行修改、运行测试、调试、确定遗漏的文件并再次更新，过程可能很繁琐。

这时就可以使用 Copilot 智能体模式。

Copilot 智能体模式可在 IDE 中更自主地工作。它会先探索项目结构，再进行必要的更新、运行测试等任务，并自动修复发现的问题。接下来使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体名称相似，但适用于不同场景。智能体模式在 IDE 中执行任务，便于快速反馈和交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将学习：

- Copilot 智能体模式如何探索项目、识别相关文件并协调多文件更改。
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- 合并到代码库前，如何检查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断增加，需要允许用户按类别和发行商筛选。上一练习已添加发行商辅助函数，现在使用 Copilot 智能体模式完成数据层、UI 和测试的其余工作。

## 运行 Tailspin Toys 网站

更改代码前，先了解 Tailspin Toys 网站当前的功能。

这是一个带有开发者主题的桌面游戏众筹平台，用户可以浏览游戏列表和游戏详情页。该网站是一个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有独立后端 API，也没有客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互功能则使用标准 DOM API 编写的小型、作用域受限的 Astro `<script>`。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。按以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一练习结束后应已切换回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 更新 `main` 并创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下信息：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现询问是否打开 `http://localhost:4321` 浏览器窗口的对话框，请选择 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`，以打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost URL 时，系统会自动将其转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的专用隧道，网站服务器会在其中运行。

### 浏览网站

网站运行后，可以查看其功能：

- **主页**：显示游戏列表及其标题、图像和说明。
- **游戏详情页**：选择游戏后会打开详情页，显示标题、说明、发行商和类别等信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。不同练习使用的模式和模型可能不同；需要时会在各步骤中说明。

网站初始版本可以正常运行，但还需添加功能。先查看待办事项。根据模板创建项目时，系统已自动创建一组议题；请使用 GitHub Copilot 查看：

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。智能体可以自主规划并跨文件实施更改、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器屏幕截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未偏好任何特定模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此示例中包含该模型，以尽量保持建议一致。但由于大型语言模型具有概率性，Copilot 的建议可能与示例不同。这是正常且预期的情况。

> [!NOTE]
> 由于大型语言模型具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能够完成任务。

3. 向 Copilot 发送以下提示，询问议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 运行列出所有议题的命令。
5. 检查生成的议题列表。

Copilot 还会根据它判断的用户价值对事项排序。

## 检查指令文件

让智能体生成代码前，先查看用于提供上下文的指令文件。本练习将使用[用户界面（UI）指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中说明了如何为网站添加功能：

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看整体指导，包括：
   - 应用架构概述。
   - 组件设计、可测试性和无障碍原则。
   - Astro、Tailwind CSS 和 Drizzle 等特定文件的指令链接。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以拆分并复用大型指令集。

## 实现筛选功能

完成筛选功能至少需要三项应用更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，添加筛选 UI。

合并前还必须运行并通过测试。Copilot 智能体模式可以处理这些任务：

1. 继续当前对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图中仍选择了 **Agent**。

   ![Chat 视图中的智能体选择器屏幕截图](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用待办议题要求 Copilot 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关文件，包括数据层辅助函数、UI 和测试。接着它会修改文件并运行测试。

   ![Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会探索项目、修改文件并运行测试。根据任务和代码库的复杂程度，过程可能需要几分钟。处理中，编辑器可能会出现 **Keep** 和 **Undo**；无需在工作进行时选择它们，Copilot 完成后会为每项更改提供选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中请求用户确认是否运行测试的屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能出现测试失败。这是正常的；Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务且未检测到错误。

   ![Copilot 智能体模式完整 Chat 会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在潜在问题。

> [!CAUTION]
> 务必审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站，在浏览器中探索新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。你了解了：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现功能。
- Copilot 智能体模式如何探索项目、识别相关文件并协调多文件更改。
- 合并到代码库前，如何检查 Copilot 智能体模式生成的更改和测试。

下一步使用 [Playwright MCP 服务器测试功能][next-lesson]，并创建拉取请求。

### 额外探索：实现分页

随着游戏列表增长，网站需要分页功能。使用本练习中学到的技能，提示 Copilot 更新网站并实现分页。编写提示时可以考虑：

- 遵循现有最佳实践，包括使用已有指令文件。
- 决定分页的实现方式，例如允许用户选择每页条目数，还是固定每页条目数。
- 在提示中提供 Copilot 所需的指导。
- 可能需要多次迭代，要求 Copilot 修改并提供上下文。这是使用 Copilot 的正常流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
