---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、指示、ベスト プラクティス、コーディング パターン、専門知識を提供します。チームはアクセシビリティ、セキュリティ、テストなどの専門知識を再利用可能なエージェントとしてまとめられます。

カスタム エージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、指示を記述します。

### カスタム エージェントとエージェント スキルの違い

カスタム エージェントと[エージェント スキル][agent-skills-concept]はどちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。簡潔に言うと、**カスタム エージェントは作業者、スキルはツール**です。カスタム エージェントは独自のコンテキスト ウィンドウを持ち、スキルや他のエージェントを調整します。この演習のアクセシビリティ エージェントはガイドラインに沿ってサイトを確認・更新し、その過程でプルリクエスト用やテスト実行用のスキルを呼び出せます。

> [!NOTE]
> カスタム エージェント作成に唯一の正解はありません。環境やシナリオに合わせて試し、反復してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、誰もがクラウドファンディング プラットフォームを利用できるように取り組んでいます。利用者から、現在のダーク テーマは文字と背景のコントラストが不足していて読みにくい場合があるという意見が寄せられました。デザイン チームは、利用者が切り替えられる高コントラスト モードを求めています。アクセシビリティは重要なため、カスタム エージェントに実装を依頼します。

この演習では、既存のアクセシビリティ用カスタム エージェントを確認し、Copilot Chat で使って高コントラスト モードを実装します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ エージェントはすでに作成されています。指示内容を確認します。

Codespace に戻り、ターミナルを開いて、Exercise 3 のフィルター PR と分けるため `main` からアクセシビリティ用ブランチを作成します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` を含む frontmatter が必要です。

3. アクセシブルなサイトのコード生成における責任、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript の例、よくある問題を確認します。

## Copilot Chat でカスタム エージェントを使う

VS Code は `.github/agents` に定義されているカスタム エージェントを、Copilot Chat ビュー下部のエージェント一覧に表示します。選択すると、そのエージェントの指示とツールに沿った会話になります。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻って Copilot Chat パネルを開き、**New Chat** を選んで新しい会話を開始します。モードとモデルは演習ごとに説明します。

1. Chat ビューのエージェント一覧で **Agent** を選択します。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部のエージェント一覧 (既定では **default**) を開きます。
3. 利用可能なエージェントから **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べて変更を提案し、ファイルを編集します。編集はファイル パスと差分とともにチャットに表示されます。
6. 変更されるファイルの一覧を **Files changed** インジケーターで確認します。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなど、リポジトリの実ファイルを変更します。

次の演習で、進行中の作業をレビューして追加の指示を出します。

## まとめと次のステップ

GitHub Copilot の[カスタム エージェント][custom-agents]を使いました。カスタム エージェントは特定のタスクや分野に合わせた AI アシスタントです。チームの専門知識と標準を再利用可能なエージェントにまとめられます。

このレッスンでは、カスタム エージェントの定義方法と Copilot Chat のエージェント モードでの使用方法を学びました。

次は、エージェントの作業を[監視して指示を出します][next-lesson]。変更を確認し、同じセッションにライト モードのトグルを追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの構成][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
