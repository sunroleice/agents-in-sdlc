---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几节练习中，你让 Copilot 云智能体处理了三个改善用户体验和添加功能的任务。云智能体可异步自主工作，但监控任务进度仍然很重要。

你可以通过多种工具管理分配给云智能体的任务，包括 GitHub.com 上的 [agents 页面][agents-page]。在这个管理中心可以查看所有具有未关闭拉取请求（PR）的智能体任务、检查已执行的操作，也可以引导正在进行的会话。

本练习将完成以下任务：

- 使用 agents 页面监控云智能体任务。
- 引导正在运行的会话，要求添加其他功能。

## 场景

分配高对比度模式任务后，团队意识到也应添加浅色模式。既然已经在更新网站样式并添加切换功能，就可以顺便实现此功能。你将引导智能体，确保它同时添加浅色模式和高对比度模式。

## 检查 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的任务状态：

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。你应能看到已分配给 Copilot 的任务，包括：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 具体步骤会因 Copilot 的工作状态和采用的方案而异。

4. 同时查看右侧的拉取请求面板，了解 PR 和更改文件，以便进一步监控。

## 引导云智能体

现在，在 Copilot 实现高对比度模式期间，让它也添加浅色模式切换：

1. 选择添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![管理中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 继续查看会话几分钟，直到 Copilot 完成设置并开始工作。此时会显示类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot agents 页面中的云智能体任务屏幕截图，其中突出显示了引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 查看 Copilot 如何确认并将请求纳入工作流程。

## 等待 Copilot 完成工作

Copilot 会继续处理更新后的任务。收到消息后，它会先完成正在执行的步骤，然后再将新请求加入工作流程。

与之前一样，这需要几分钟。等待时可以回顾目前已学习和探索的内容。

## 总结与后续步骤

本课探索了 Copilot agents 页面，这是监控和引导云智能体任务的中心。你可以通过该管理中心跟踪所有活动和已完成的任务、审查正在执行的工作，以及重定向进行中的任务以调整范围或提供更多指导。

本练习探索了以下概念：

- 使用管理中心和 agents 页面监控云智能体任务。
- 重定向正在运行的会话，要求添加其他功能。

Copilot 正在完成无障碍功能。接下来[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
