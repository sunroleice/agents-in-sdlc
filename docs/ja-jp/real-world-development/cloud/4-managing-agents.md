---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加を目的に、Copilot cloud agent に 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの監視も重要です。

GitHub.com の[agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールが用意されています。この mission control では、オープンなプルリクエスト (PR) を持つすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を出したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

高コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加することにしました。サイトのスタイル更新と切り替え機能をすでに実装しているため、同じ作業に含めるのが妥当です。高コントラストに加えてライト モードも実装されるよう、エージェントに追加の指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左側のペインに表示されるタスクを確認します。割り当てたタスクには、コードベースのドキュメント更新、ゲーム変更用 API の生成、Web サイトの高コントラスト モードの追加などがあります。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、タスク完了に向けた各種作業などが表示されます。

> [!NOTE]
> 表示される手順は、作業状況と Copilot の進め方によって異なります。

4. 右側に表示される PR ペインで、PR と変更ファイルを確認します。

## cloud agent に追加の指示を出す

進行中のタスクを確認したので、高コントラスト モードの実装中にライト モードも追加するよう Copilot に依頼します。

1. 高コントラスト モードの作成を示すセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分待ちます。メッセージが表示され始めたら、作業中であることが分かります。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページで cloud agent に作業中の指示を出すダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が依頼を受け取り、作業計画に加えたことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点の手順が終わると、新しい依頼を作業に取り込みます。

この処理にも数分かかるため、その間にこれまで学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページは、GitHub Copilot cloud agent のタスクを監視し、指示を出すための中心的な場所です。進行中と完了済みのタスクを追跡し、作業内容をレビューし、セッションの範囲や追加の指示を調整できます。

このレッスンでは、mission control と agents ページを使って cloud agent のタスクを監視し、進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は作成された[プルリクエストを反復改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
