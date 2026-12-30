---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可针对开发工作流中的特定任务或领域，创建专业 AI 助手。通过在存储库的 `.github/agents` 文件夹中创建 Markdown 文件，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识。团队可将专业知识封装为可复用智能体，例如负责执行 [WCAG][wcag] 合规要求的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可在全局 `~/.copilot/agents` 中定义。每个文件都包含至少有 `name` 和 `description` 字段的 YAML frontmatter，后面接着定义智能体行为、专业知识和指令的 Markdown 提示。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]在形式和用途上有一定重叠：两者主要通过 Markdown 文件定义，都会告诉 AI 如何执行任务。可以将两者区分为：**自定义智能体是执行任务的工作者，技能是它使用的工具**。

自定义智能体有自己的上下文窗口，并可协调技能甚至其他智能体完成工作。本实验中，无障碍自定义智能体会根据无障碍指南审查并更新网站；执行过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 自定义智能体没有唯一正确的编写方式。和其他 AI 用例一样，应针对自己的环境和场景进行测试与迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能访问众筹平台，不受视觉能力或偏好影响。近期用户反馈指出，部分用户难以阅读当前深色主题，因为文字与背景对比度不足。设计团队希望实现可切换的高对比度模式。

无障碍访问非常重要，因此要尽快实现该功能。你将使用自定义智能体生成相关功能。

本练习将完成以下任务：

- 检查现有无障碍自定义智能体。
- 在 Copilot Chat 中使用该智能体实现高对比度模式。

## 检查无障碍自定义智能体

项目已经提供无障碍自定义智能体。先检查它的内容，了解它将如何引导 Copilot：

1. 返回 Codespace，然后在终端中从 `main` 创建无障碍功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

4. 浏览后续部分，查看以下内容：
   - 生成无障碍网站代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见问题和错误清单。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 视图底部的智能体下拉菜单中显示 `.github/agents` 下定义的自定义智能体。选择后，该智能体的指令和工具将用于当前聊天会话。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。不同练习使用的模式和模型可能不同；需要时会在各步骤中说明。

1. 如果 Chat 视图中尚未选择 **Agent**，请从智能体下拉菜单中选择。

   ![Chat 视图中的智能体选择器屏幕截图](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部的智能体下拉菜单（默认活动智能体为 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat 会探索代码库、提出更改并编辑项目文件。每项编辑都会在聊天中显示文件路径和差异，供你检查。
6. 随着更改应用，**Files changed** 指示器会更新，显示智能体修改的文件。

> [!NOTE]
> 过程可能需要几分钟。Copilot 会实际修改存储库，包括 Astro 组件、CSS 和相关测试。

下一课将检查并引导这项正在进行的工作。

## 总结与后续步骤

本课探索了 GitHub Copilot 的[自定义智能体][custom-agents]——针对特定任务和领域的专业 AI 助手。使用自定义智能体可以将团队的专业知识和标准封装为可复用配置，指导 Copilot 更有效地完成特定工作。

本练习探索了以下概念：

- 自定义智能体的定义方式。
- 在 Copilot Chat 智能体模式下使用自定义智能体。

下一步将[监控并引导智能体工作][next-lesson]，审查实时更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 上的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
