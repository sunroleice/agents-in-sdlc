---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などを自律的に実行するよう設計されています。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せることで、開発を加速し、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- 範囲を明確にした Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。サイトの最初のバージョンを作成した委託先は、ドキュメントを十分に整備していません。実際、ドキュメントがほとんどありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc ドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。ゲーム詳細ページに、同じカテゴリに属する関連ゲームを表示して、利用者が閲覧を続けられるようにします。洗練された実装はまだ必要なく、UX の受け入れテストに使えることが目的です。これは現在ブロッカーですが、ほかに優先度の高い Issue があります。

このようなタスクは優先順位が下がりやすいため、Copilot cloud agent に割り当てるのに適しています。非同期に作業を任せている間に開発者は別の作業を進め、完了後に戻って Copilot の成果が期待どおりかレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当て後、Copilot は進捗を追跡するドラフト プルリクエストを作成し、環境をセットアップしてタスクに取りかかります。進行中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はなく、考える作業を省略できるわけではありません。一見簡単な操作にも、詳細を掘り下げると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を明確にする][cloud-agent-best-practices]ことが大切です。AI ペア プログラマーとして、段階的に作業し、学び、試しながら改善してください。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot のガイド方法を学びました。カスタム指示の演習をすでに行った場合は `.github/copilot-instructions.md` の効果を確認しています。まだの場合は、この機会に確認しましょう。cloud agent に作業を割り当てる前に、このリポジトリの指示ファイルを読み取り専用で確認すると、後でその影響を見つけやすくなります。

リポジトリの GitHub Web UI または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認し、TypeScript の規約と TSDoc ドキュメント コメントの要件に注目します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が `**/*.test.ts` ファイルに指示を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、生成されたプルリクエストで TSDoc コメント、TypeScript の規約、ファイル ヘッダーを確認してください。これらは指示ファイルから反映されます。後の演習で PR をレビューするときにも説明します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には通常、適切な状態を保つための環境とセットアップ スクリプトが必要です。Copilot にタスクを割り当てる場合も同じです。Copilot はソフトウェア エンジニアと同様に作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する `.github/workflows/copilot-setup-steps.yml` の[セットアップ ワークフロー][setup-workflow]を作成すると、必要な開発ツールや依存関係を利用できるように環境をカスタマイズできます。このワークショップでは、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用ブラウザー、単一 Astro アプリ用に移行・シード済みの SQLite データベースを使えるよう、あらかじめ設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は操作用に独自のトークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。手順でクローンしない場合は、完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (現在、アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同様ですが、重要な点があります。

- `copilot-setup-steps` というジョブが 1 つあります。Copilot がプルリクエストの作業を始める前に、GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、Copilot の作業を待たずにリポジトリの **Actions** タブから手動でワークフローを実行できます。ワークフローの正常動作を事前にテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古くなっていたり、まったくなかったりします。このような技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成を得意とするため、cloud agent に割り当てるのに適した Issue です。後の演習で作業結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

    ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成した todo リストが表示されます。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境の準備 (前述のワークフローの実行)、プロジェクトの分析、問題に取り組む方法の検討を行っています。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下へスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、画面を更新する必要がある場合があります。

16. ライブ セッションをスクロールし、Copilot が問題に取り組む様子を確認します。コードベースを調査して状態を理解し、作業計画を検討してからコードを作成します。

この処理には数分かかる場合があります。Copilot cloud agent の主な利点は、別の作業を進めている間にタスクを非同期で実行できることです。この利点を活用し、もう 1 つのタスクを cloud agent に割り当ててから、アプリに機能を追加する作業に移ります。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点の 1 つは、作業を分担できることです。デザイン チーム向けの関連ゲーム セクションの追加に時間がかからないとしても、その時間をほかの作業に使えます。このタスクも cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示されたら、Copilot が作業を始めた合図です。

![Copilot が目の絵文字で Issue に取り組んでいることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同様に作業するため、常に監視する必要はありません。完了後にレビューできます。次はカスタム エージェントの作成と使用に進みます。

## まとめと次のステップ

この演習では [GitHub Copilot cloud agent][copilot-agents]を確認しました。Issue を Copilot に割り当て、非同期に実行できます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに活用できます。

この演習では、コード生成環境のカスタマイズ、安全に操作するための手順、範囲を明確にした Issue の重要性、Issue を Copilot に割り当てる方法を学びました。

cloud agent がバックグラウンドで作業している間に、カスタム エージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使え][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
