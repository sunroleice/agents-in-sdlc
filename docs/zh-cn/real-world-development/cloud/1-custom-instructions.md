---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或 Copilot 需要了解背景信息，就应确保它能获取相关上下文。[指令文件][instruction-files]可提供此类指导，帮助 Copilot 理解你希望它做什么以及应如何完成。

本练习将完成以下任务：

- 了解如何通过存储库自定义指令和针对路径的指令文件，向 Copilot 提供项目上下文、编码准则和文档标准。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 练习不同，本练习不会比较更新指令前后的提示效果。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并排展示差异。稍后审查云智能体创建的拉取请求时，可以看到指令文件带来的影响。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践准则和要求，包括：

- 数据层必须始终有单元测试。
- UI 应使用深色模式，并具有现代感。
- 使用 TSDoc 文档注释记录代码。
- 在每个文件开头添加注释块，说明文件用途。

通过指令文件，可确保 Copilot 按照这些实践完成任务。

### 自定义指令

自定义指令可向 Copilot 提供上下文和偏好，帮助它了解编码风格和需求。你可以指定编码约定、库以及偏好的注释类型，以获得更相关的建议和代码片段。指令既可用于整个存储库，也可针对特定文件类型或任务。

指令文件有两种：

- `.github/copilot-instructions.md`：针对存储库中**每个**请求发送的单个指令文件。内容应是适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目概况、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型提供指导的文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持其他标准的指令文件，例如 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

完整介绍如何创建指令文件超出了本练习的范围；示例项目展示了一种有代表性的方法。总体而言：

- 将 `copilot-instructions.md` 重点用于项目级指导，例如项目简介、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供指导。
- 使用自然语言，让指导清晰易懂，并提供代码应如何编写或不应如何编写的示例。

指令文件没有唯一正确的写法；和使用 AI 一样，需要通过试验找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件集合。浏览项目文件时，可能会看到针对[界面更新][ui-instructions]和 [Astro][astro-instructions]等任务的指令。
>
> Copilot 也能帮助生成指令文件。不同界面的操作方式各异，例如 VS Code 中的 **配置聊天 → 生成智能体指令**，或 Copilot CLI 中的 `/init`。相关课程会在适当位置介绍这些操作。
>
> 需要模板或起点？浏览包含指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

查看此存储库附带的指令文件：其中包括一个核心 `copilot-instructions.md` 和多个针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们：

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下嵌套的 **GitHub Actions Workflows** 指引；这些内容适用于与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹，查看其中的指令文件，例如 Astro、Drizzle 数据层和测试指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。顶部的 `applyTo` 字段指定适用的 glob；此处会匹配任何 TypeScript 测试文件，例如 `**/*.test.ts`。
5. 查看项目中创建单元测试的具体说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并查看文件末尾。注意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可将大型指令拆分为可复用的小文件，并为 Copilot 提供示例。链接路径相对于指令文件所在位置，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但尚未要求添加代码文档。接下来将添加 TSDoc 文档注释和文件注释头的要求。

## 添加存储库级标准

接下来要进行的唯一编辑，是添加一项项目级规则，要求代码中包含 TSDoc 文档注释和文件级注释头。云智能体稍后处理分配的议题时会读取此规则。

编辑前先为更改创建分支。云智能体会读取议题目标分支中的指令，但本练习仍会单独提交更改：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 重新打开 `.github/copilot-instructions.md`。
3. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中记录了项目编码标准，但尚未包含代码文档要求。
4. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，指令文件既可放在存储库级的 `.github/copilot-instructions.md` 中，提供全局指导；也可使用 `*.instructions.md` 为特定语言、文件类型或任务提供指导。存储库级文件适合放置文档注释等项目范围的标准。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令。下一练习中，将议题分配给 Copilot 时，它会从 `main` 创建分支，因此必须先将指令更改合并到 `main`。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样，云智能体在下一练习处理议题时就能读取更新后的指令。

> [!TIP]
> 如果希望在本练习中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。创建分支是为了让工作坊流程符合真实项目实践。

## 总结与后续步骤

你已探索 Copilot 如何读取项目中的指令文件，并向 `.github/copilot-instructions.md` 添加了新的存储库级标准。后续练习中，可以在云智能体生成的拉取请求里看到这项标准的应用。

下一步将[把第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的五个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
