---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

この演習では、ユーザー体験の改善と機能の追加を目的として、GitHub Copilot にいくつかのタスクを依頼しました。コードへのドキュメント追加、デザイン チームが改善を重ねられる関連ゲーム機能の作成、高コントラスト モードとライト モードを切り替えるアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、作業を改善しましょう。

### シナリオ

これまで何度も説明したように、生成 AI を使ってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームでレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ監督なしでタスクを実行するため、安全性を確保するためのセキュリティ制約が設けられています。次のような制約があります。

- Copilot がリポジトリにアクセスできるのは読み取りのみです。書き込みはコード作成に使うブランチに限られます。
- Cloud agent は GitHub Actions 内で実行され、作業用に独立した一時的な環境を作成します。
- GitHub Actions ワークフローは、人間が承認するまで実行できません。
- MCP サーバーを含む外部リソースへのアクセスは、[既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が作成した最初のプルリクエスト (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準的な PR インターフェイスを使って作業します。

> [!NOTE]
> PR の確認中に、Copilot がファイアウォールでブロックされたという警告が表示される場合があります。MCP サーバーへのアクセスを含む外部リソースへのアクセスは既定で制限されているため、これは**想定どおり**です。必要に応じて、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com でリポジトリを開きます。
2. **Pull Requests** タブを選択して、プルリクエストの一覧を開きます。
3. **Add missing documentation** などのタイトルが付いたプルリクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストのタイトルに **[WIP]** が含まれます。その場合は、Copilot が作業を完了するまで待ちます。数分かかる場合があるため、休憩したり、ここまでに学んだことを振り返ったりしてください。

4. プルリクエストの準備ができたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに更新されたコードを確認します。TSDoc ドキュメント コメントなどが追加されていますが、具体的な変更内容は実行ごとに異なります。

    変更を確認するときは、TSDoc ドキュメント コメント、TypeScript の規約、コメント ヘッダーを確認します。これらは演習 2 の冒頭で確認したカスタム指示ファイルに基づいています。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下へスクロールします。
7. 一部のワークフローが承認待ちであることを示す表示を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック欄にワークフローが登録されます。すべて正常に進めば、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot とのプルリクエスト作業は一方向ではありません。チーム メンバーと同様に、プルリクエストのコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応する新しいセッションを開始します。結果は非決定的なため、依頼する内容を一律に指定することはできません。たとえば、次のような更新を Copilot に依頼できます。

- 各コード ファイルの先頭に、そのファイルの役割を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc ドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 生成されたドキュメントへの変更を依頼するコメントを追加し、他のユーザーと同様に **@copilot** をメンションします。上記のアイデアを使うか、コードベースに追加したいドキュメントについて別の提案を依頼します。
2. **View Session** を選択して Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始することに注目してください。
3. **Back to pull request** を選択すると、プルリクエストに戻れます。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プルリクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

納得できるまで反復して作業できます。問題がなければ、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージできます。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対応して Copilot が作成した PR に戻ります。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下へスクロールします。
6. 一部のワークフローが承認待ちであることを示す表示を確認します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. プルリクエストのチェック欄にワークフローが登録されます。すべて正常に進めば、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace のターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同様に、更新を依頼して Copilot cloud agent と反復的に作業できます。たとえば、関連ゲームの表示件数を変更したり、コメント ヘッダーと TSDoc ドキュメント コメントの追加を依頼したりできます。後者はカスタム指示を更新する前に割り当てたタスクであることに注意してください。前と同様、**Conversation** タブに新しいコメントを追加すれば Copilot に依頼できます。Copilot はコメントを受け取り、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタム エージェントが実装した機能を確認します。この PR には、演習 3 で依頼した高コントラスト モードと、演習 4 で Mission Control から追加依頼したライト モードの両方が含まれるはずです。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストのタイトルに **[WIP]** が含まれます。その場合は、Copilot が作業を完了するまで数分待ちます。

4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 実装をレビューするときは、特に次の点を確認します。
   - モードを切り替えるトグル UI コンポーネント
   - ユーザー設定を保持する local storage の利用
   - 高コントラスト モードとライト モードの CSS またはスタイルの変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下へスクロールします。
7. 一部のワークフローが承認待ちであることを示す表示を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック欄にワークフローが登録されます。すべて正常に進めば、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace のターミナルを開き、Copilot が作成したブランチ名に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーで高コントラスト モードとライト モードの切り替えを試します。ページを再読み込みした後も設定が保持されることを確認してください。

アクセシビリティ用カスタム エージェントによって、Copilot がアクセシビリティのベスト プラクティスに沿って機能を実装できたことに注目してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

Cloud agent には、実際のバックログ項目を任せ、その間に別の作業を進める方法が効果的です。この習慣を身につけるため、リポジトリにいくつか Issue を作成し、Copilot に割り当ててみましょう。たとえば、次のような作業があります。

- ゲーム詳細ページに支援者向け問い合わせフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。ここまでに、次のことを行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認し**、後で cloud agent の出力にどのように反映されるかを確認しました。
- **Issue を Copilot cloud agent に割り当て**、環境の準備、計画、非同期での作業を見届けました。
- **カスタム エージェントを作成して使用し**、アクセシビリティ機能として高コントラストとライト モードの切り替えを追加しました。
- **Copilot agents ページを Mission Control として使い**、アクセシビリティ セッションを監視し、途中で方向を調整しました。
- **cloud agent のプルリクエストをレビューして反復改善し**、**@copilot** に変更を依頼してワークフローを承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。さらに学習したい場合は、ほかのハーネスで今回の内容を補完できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェント モードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェント スキル、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent に戻る任意の `/delegate` ブリッジを使い、ターミナルから 2 つの変更をレビューして届けます。

自分のリポジトリでは、次のアイデアを試してみましょう。

- リファクタリングやテスト範囲の拡大に関する Issue を cloud agent に割り当てる。
- 別の分野向けにカスタム エージェントを作成する。
- 異なる技術スタック用に `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
