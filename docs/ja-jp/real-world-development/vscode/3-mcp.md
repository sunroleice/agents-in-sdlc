---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードでフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開して PR を開きます。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーで Copilot にツールを追加する方法を学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストするよう依頼します。
- ブランチを公開し、フィルター作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エージェント モードは、エディター外部のツールを使えるとさらに強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと通信するための標準的な方法です。

![エージェント モードがコンテキスト、LLM、MCP サーバーや VS Code 拡張機能のツールと連携する仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部のツールやサービスとリアルタイムに通信できます。リソースを使って最新情報にアクセスしたり、ツールを使って利用者に代わって操作したりできます。

これらのツールやリソースは、エージェントと外部サービスの橋渡しをする MCP サーバーを通じて利用します。MCP サーバーは API や npm パッケージなどのローカル ツールとの通信を管理し、エージェントがアクセスできる機能を提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ、Issue、プルリクエストを管理する API を利用できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使って Web ページを開き、フォームに入力し、ボタンを選択するなどのブラウザー操作を自動化できます。

ほかにも多くの MCP サーバーがあります。GitHub はエコシステム内のプロジェクトを見つけやすくするために [MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> MCP サーバーは、ほかのプロジェクト依存関係と同様に扱います。利用前にソース コードと発行元を確認し、セキュリティへの影響を検討してください。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセス許可には注意します。

## MCP の構成を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用できる MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この設定はプロジェクト テンプレートに含まれており、前の演習で Copilot がバックログの Issue を読み取れたのはそのためです。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルへのインストールは不要です。VS Code が HTTP で接続し、Copilot がツールを初めて使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` で、`github` の隣に `playwright` を追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` はローカル サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行する指定です。デスクトップ画面のない Codespace ではこの指定が必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンド テストに Playwright を使っているため、必要なブラウザーは通常インストール済みです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して再試行するよう依頼します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要になったときに**起動します。Copilot がサーバーのツールを初めて使う際にサーバーが起動し、信頼するか確認されます。

1. `.vscode/mcp.json` の `playwright` の上に **Start** が表示されたら選択し、サーバーを起動して構成を確認します。
2. VS Code から信頼を確認されたら、構成をレビューし、サーバーを起動するために信頼を選択します。

手動で起動する操作は任意です。省略した場合は、次の手順で Copilot が初めてツールを使う際に起動され、信頼の確認が表示されます。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot がブラウザーを操作できます。利用者が自分でアプリを操作して確認する代わりに、エージェントにページを開き、移動し、フィルターを適用させ、その結果を読み取らせて要約できます。会話を離れずに機能を確認する方法です。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。エージェントはボタン、リンク、リスト項目など、ラベル付きの構造化された要素を使って判断します。これは支援技術と同じ方法なので、簡単な機能確認をアクセシビリティの軽いチェックにもできます。

サーバーを接続し、アプリを起動した状態で、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーでブラウザーを起動し、手順を実行して結果を報告します。Issue の受け入れ基準と照らして要約を読み、問題があれば追加質問をしたり、PR を開く前にコードの修正を依頼したりします。

> [!NOTE]
> テストするにはアプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止していた場合は、プロンプトを送信する前に再起動します。Copilot が Playwright MCP サーバーを初めて使う際にブラウザーのダウンロードが必要な場合があります。ブラウザーがないという報告があれば、`npx playwright install chromium` を実行して再試行するよう依頼します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能の動作を確認できたので、チームがレビューできるようプルリクエスト (PR) を開きます。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミット メッセージを生成します。

   ![Source Control パネルの変更一覧](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub CLI など複数の方法で PR を作成できます。ここでは GitHub Copilot に依頼し、関連 Issue を探して PR に関連付けます。

1. Copilot Chat パネルで **New Chat** を選択し、新しいセッションを開始します。
2. GitHub ツールを使えるよう、エージェント一覧で **Agent** が選択されていることを確認します。
3. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報取得や操作を許可するため **Continue** を求められたら選択します。GitHub ツールを初めて使う場合は、GitHub の認証を求められることがあります。
5. Copilot が Issue を検索し、該当するものを見つけて PR を作成することを確認します。
6. Copilot が生成したリンクから PR をレビューします。**まだマージしないでください。**

## まとめと次のステップ

この演習では、MCP と MCP サーバーによる Copilot の機能拡張を学び、Playwright MCP サーバーをワークスペースに追加して、リリース前にブラウザーでフィルター機能をテストし、ブランチを公開して PR を作成しました。

MCP サーバーを機能のテストに使いましたが、MCP は Copilot を拡張する方法の 1 つです。次はアクセシビリティ レビューなどに使う[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
