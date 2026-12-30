---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

在智能体模式下，GitHub Copilot 会自主探索代码库、提出更改、编辑文件并运行命令。这些工作会在本地实时执行，因此 VS Code 中的 Copilot Chat 会显示每次工具调用和文件编辑。你可以在编辑器中检查每项差异、接受或拒绝单项更改，也可以发送后续提示来调整或扩展工作。

本练习将完成以下任务：

- 实时监控无障碍智能体的工作。
- 检查并接受提议的文件编辑。
- 在同一会话中引导智能体，添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出新需求：也添加浅色模式切换，为认为默认主题过暗的用户提供选择。无需从头开始新对话，可引导现有会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内联差异形式显示，并提供 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 智能体工作时滚动聊天记录，查看工具调用，包括文件读取、文件编辑和请求运行的终端命令。
3. 智能体提出文件编辑时，差异会以内联方式显示：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体再次尝试。
4. 也可以选择聊天顶部的 **Files changed** 指示器，查看本次会话中智能体修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式实现。完成后会显示更改摘要。

## 引导智能体添加浅色模式

现在为同一会话添加浅色模式切换。由于继续使用同一聊天会话，智能体仍保留先前工作的上下文，包括修改过的组件、样式方案和本地存储模式：

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会检查已有更改，并提出添加浅色模式的方案。
3. 和高对比度模式一样，逐项检查新编辑并使用 **Keep** 或 **Undo**。
4. 如果智能体的方向不符合预期，例如试图以不喜欢的方式重构切换 UI，可选择聊天输入框旁的 **Stop** 按钮停止操作，再发送澄清提示。

> [!TIP]
> 通过后续提示引导正在进行的会话，比重新开始更快。可以要求调整（“简化 CSS，使用 CSS 变量而不是重复选择器”）、纠正方向（“不要添加第三个切换按钮，将浅色模式整合到现有设置面板中”）或扩展范围（“同时为两个切换项添加键盘快捷键”）。

## 检查工作集

提交工作前，快速检查智能体修改的所有内容：

1. 在 VS Code 中打开 **Source Control** 视图。
2. 检查已更改文件列表，其中应包括 Astro 组件、样式和相关测试的更新。
3. 打开部分已更改文件并查看差异。确认实现包含自定义智能体要求的无障碍模式，例如 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储保存偏好。
4. 确认无误后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 智能体模式监控并引导正在运行的会话，逐项审查文件编辑、接受或拒绝更改，并发送后续提示扩展工作，同时保留上下文。

本练习中，你：

- 实时监控智能体工作。
- 接受或拒绝单项文件编辑。
- 通过后续提示引导正在运行的会话。

下一课将发布无障碍功能并审查本实验中本地自定义智能体生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
