---
title: "演習 2 - Copilot エージェント モードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

単純なアプリの更新でも、複数のファイルを変更し、テストを実行する必要があります。開発者は通常、必要なファイルを見つけ、変更を加え、テストを実行し、問題をデバッグし、漏れていたファイルを特定して、さらに更新します。Copilot エージェント モードを使うと、IDE の中でより自律的に作業できます。既存のプロジェクト構成を調べ、必要な変更を加え、テストなどのタスクを実行し、問題が見つかったら自動で修正を試みます。エージェント モードでサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる体験を提供します。エージェント モードは IDE 内で実行され、素早く対話しながら作業できます。Cloud agent はチームの開発者のように非同期で動作し、Issue とプルリクエストを通してやり取りします。

この演習では、次の方法を学びます。

- Copilot エージェント モードでプロジェクトを調査し、関連ファイルを特定して、連携した変更を加える。
- UI とデータ層をまたいで新機能を実装する。
- コードベースにマージする前に、生成された変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習で publisher ヘルパーを追加したので、残りのデータ層、UI、テストを Copilot エージェント モードで完成させます。

## Tailspin Toys の Web サイトを実行する

変更前に、現在の機能を確認します。Tailspin Toys は、開発者をテーマにしたボードゲームのクラウドファンディング サイトです。ゲームの一覧と詳細を表示します。単一の Astro アプリがビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter で Drizzle ORM を使い、ローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクで Astro 開発サーバーを起動します。

1. Codespace に戻ります。前の演習の後なので、`main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. フィルター作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーの `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上の Web サーバーに接続するプライベート トンネルです。

### Web サイトを確認する

- **ホーム ページ**: タイトル、画像、説明とともにボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルは演習ごとに説明します。

テンプレートからプロジェクトを作成したときに、Issue のバックログも自動的に作成されています。Copilot に内容を確認してもらいます。

1. Chat ビューのエージェント一覧から **Agent** を選びます。Agent は複数のファイルを変更し、ターミナル コマンドを実行し、ツールを使います。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使ったため、体験の一貫性を保てるよう手順に記載しています。LLM は確率的なため、提案が手順と異なる場合がありますが、これは正常です。

> [!NOTE]
> LLM の確率的な性質により Copilot が別の MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Issue 一覧を取得するコマンドを実行するには **Continue** を選択します。
5. Copilot が作成した Issue 一覧と優先順位を確認します。

## 指示ファイルを確認する

コード生成を始める前に、Copilot にコンテキストを与える指示を確認します。この Web サイトに機能を追加する方法を記した [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネント設計・テスト可能性・アクセシビリティの原則、Astro・Tailwind CSS・Drizzle などの指示ファイルへのリンクを確認します。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト ファイルを参照できます。パスは指示ファイルがある場所を基準とします。指示の再利用、複雑な指示の分割、例やテンプレートの提示に役立ちます。

## フィルター機能を実装する

フィルター機能を完成させるには、データ層 (`src/lib/`) のフィルター ロジック、動作を確認するテスト、ゲーム一覧ページのフィルター UI を更新します。すべてのテストを実行して成功を確認してからマージします。Copilot エージェント モードに実装を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選び、指示ファイルを追加します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. エージェント一覧で **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 Issue に基づいて、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がデータ層、UI、テストに関連するファイルを調べ、変更してテストする様子を確認します。

   ![Copilot がプロジェクト ファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストを実行します。コードベースやタスクの複雑さによって数分かかる場合があります。作業中にエディターで **Keep** と **Undo** が表示される場合があります。作業中に選択する必要はなく、完了するとすべての変更に対する選択肢が表示されます。

7. Copilot から確認されたら **Continue** を選び、テストを実行します。

   ![Copilot Chat でテスト実行を確認するダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理の途中で停止したり、テストが失敗したりする場合があります。Copilot はエラーがなくなるまでコード生成とテストを繰り返します。

   ![Copilot エージェント モードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェント モードで Tailspin Toys に機能を追加しました。エージェント モードで UI とデータ層にまたがる機能を実装し、プロジェクトを調査して関連ファイルを変更し、コードとテストをレビューする方法を学びました。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを開きます。

### 追加の演習 — ページネーションを実装する

ゲーム一覧が増えたらページネーションが必要になります。この演習で学んだことを使って、Copilot にページネーションを実装するよう依頼できます。既存の指示ファイルなどのベスト プラクティスに従う方法、ページ サイズを利用者に選ばせるか固定するか、必要なコンテキストをプロンプトに含める方法を検討してください。Copilot に変更を依頼しながら反復するのは通常の作業です。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
