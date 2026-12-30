---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可针对开发工作流中的特定任务或领域，创建专业 AI 助手。通过在存储库的 `.github/agents` 文件夹中创建 Markdown 文件，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，帮助它更有效地完成特定工作。团队可将专业知识封装为可复用智能体，例如负责执行 [WCAG][wcag] 合规要求的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可在全局 `~/.copilot/agents` 中定义。每个文件都包含至少有 `name` 和 `description` 字段的 YAML frontmatter，后面接着定义智能体行为、专业知识和指令的 Markdown 提示。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]在形式和用途上有一定重叠：两者主要通过 Markdown 文件定义，都会告诉 AI 如何执行任务。可以将两者区分为：**自定义智能体是执行任务的工作者，技能是它使用的工具**。

自定义智能体有自己的上下文窗口，并可协调技能甚至其他智能体完成工作。在本实验中，无障碍自定义智能体会根据无障碍指南审查并更新网站；执行过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 自定义智能体没有唯一正确的编写方式。和其他 AI 用例一样，应针对自己的环境和场景进行测试与迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

本练习将探索以下内容：

- 自定义智能体的定义方式。
- 将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于让所有用户都能访问众筹平台，不受视觉能力或偏好影响。近期用户反馈指出，部分用户难以阅读当前深色主题，因为文字与背景对比度不足。为解决这一无障碍问题，设计团队要求实现可切换的高对比度模式。

无障碍访问非常重要，因此要尽快实现该功能。你将使用自定义智能体生成相关功能。

## 检查无障碍自定义智能体

项目已经提供无障碍自定义智能体。先检查它的内容，了解它将如何引导 Copilot：

1. 返回 Codespace。
2. 打开 `.github/agents/accessibility.md`。
3. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

4. 浏览后续部分，检查以下内容：
   - 生成无障碍网站代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见问题和错误清单。

## 创建并分配议题

GitHub Copilot 云智能体任务的管理中心是 agents 页面。在这里可以分配任务、监控进度，并重定向会话或提供补充指导。现在创建议题，将高对比度功能交给 Copilot：

1. 打开自己的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

   ![分配云智能体的屏幕截图，其中突出显示了自定义智能体和无障碍智能体](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务。

## 总结与后续步骤

本课探索了 GitHub Copilot 的[自定义智能体][custom-agents]——针对特定任务和领域的专业 AI 助手。使用自定义智能体可以将团队的专业知识和标准封装为可复用配置，指导 Copilot 更有效地完成特定工作。

本练习探索了以下概念：

- 自定义智能体的定义方式。
- 将任务分配给自定义智能体。

Copilot 正在实现高对比度模式。接下来前往 agents 页面中的[监控和引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
