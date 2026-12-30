---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]は、コード生成のガイダンスを伝える重要な方法です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルから、プロジェクトのコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に適用される方法を確認します。
- 現在の指示を使って、フィルター機能のデータ スライス (publisher ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再送信し、生成コードに新しい標準が反映されることを確認します。
- 指示の更新とフィルター機能のデータ スライスを `main` にコミットし、次の演習で Copilot が更新後の指示を使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れることがあります。Copilot の出力は決定論的ではありません。この演習では、文字単位で同じ出力を得るのではなく、指示を更新した後の傾向の変化を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発手順に関するガイドラインがあります。

- データ層には必ず単体テストを追加します。
- UI はダーク モードにし、現代的な見た目にします。
- コードに TSDoc ドキュメント コメントを追加します。
- 各ファイルの冒頭に、ファイルの用途を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot がこれらの手順に沿って作業できるようにします。

### カスタム指示

カスタム指示は、コーディング スタイルや要件などのコンテキストを Copilot に伝え、より適切な提案やコード スニペットを得るために使います。リポジトリ全体、または特定のファイル種別に指示を設定できます。

- `.github/copilot-instructions.md` は、このリポジトリへのすべてのリクエストで Copilot に送信される単一の指示ファイルです。技術スタック、プロジェクトの概要、ベスト プラクティスなど、プロジェクト全体に関わる情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に使うファイルです。TypeScript や Astro などの言語や、UI コンポーネント、単体テストの作成などを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を確認してください。

### 指示ファイルを管理するベスト プラクティス

このワークショップでは、指示ファイル作成の詳しい手順は扱いません。サンプル プロジェクトには代表的な方法が含まれています。

- `copilot-instructions.md` には、プロジェクトの構成、構築しているもの、全体的なコーディング標準などを記述します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ層などのファイル種別やタスク固有の指示を記述します。
- 明確な自然言語を使い、適切なコードと不適切なコードの例を示します。

指示ファイルや AI の使い方に唯一の正解はありません。プロジェクトで試しながら適切な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意しましょう。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの指示があります。
>
> Copilot に指示ファイルを生成してもらうこともできます。環境ごとに操作方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。該当するレッスンで説明します。
>
> テンプレートや出発点を探すには、多数の指示ファイル、カスタム エージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリに用意されている指示ファイルを確認します。中核となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** の指針も Copilot とのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリ ルートを基準にした glob で対象ファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトで単体テストを作成するときの指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開き、`unit-tests.instructions.md` などの指示ファイルや既存ファイルへのリンクを確認します。指示を小さく再利用可能なファイルに分割し、例を参照できます。ここにあるパスはリポジトリ ルートではなく、指示ファイルの場所が基準です。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準がありますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc コメントとファイル ヘッダーの規則を追加します。

## 変更用のブランチを作成する

変更用にブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルは演習によって異なるため、必要な箇所で説明します。

カスタム指示の影響を確認するため、現在の指示ファイルを使ってプロンプトを送信します。後で指示を更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを取得できるようにします。
2. Copilot にヘルパーの配置先を知らせるため `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント一覧から **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、ヘルパーとそのテストなどのコードを変更します。
6. 提案されたヘルパーが、`db` クライアントを最初の引数として受け取り、publisher の型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層規約に基づいています。
7. 提案コードに TSDoc コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくてもコメントを追加することがあります。その場合も問題ありません。この演習では、指示を更新した後の一貫性の向上を確認します。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` にプロジェクト全体の指示を追加します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけ、コード内ドキュメントの規則がないことを確認します。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ レベルの `.github/copilot-instructions.md` はプロジェクト全体に適用し、`*.instructions.md` は特定の言語やファイル種別、タスクに適用します。今回追加したドキュメント コメントの規則のようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 同じプロンプトを再送信して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択します。
2. `src/lib/publishers.ts` を選択し、Copilot の対象ファイルを明確にします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォーム用の publisher データ アクセス ヘルパーです。
    * データベースから publisher 情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * すべての publisher の ID と名前を含む一覧を返します。
    *
    * @param db - Drizzle データベース クライアントです。
    * @returns publisher オブジェクトの配列で解決される Promise です。
    */
   ```

Copilot に新しいプロジェクト標準を適用させ、次の演習につながる実際のコードを作成しました。

## 指示とブランチをコミットしてプッシュする

指示ファイルもほかのリポジトリ資産と同様にソース管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) で新しいターミナルを開きます。
2. `git status` を実行し、指示の更新とヘルパーの変更を確認します。
3. 指示と Copilot がヘルパー基盤に加えたすべてのファイルをステージし、コミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

プッシュしたブランチからプルリクエストを作成し、バックログにあるドキュメント標準の Issue に関連付けます。接続済みの GitHub ツールを使って Copilot に依頼します。

> [!NOTE]
> Copilot に GitHub 操作を依頼する最初の演習です。プロジェクト テンプレートには GitHub ツールが設定済みです。Copilot が初めてツールを使うときに、VS Code から GitHub へのサインインを求められる場合があります。画面の指示に従ってください。後の演習で、この接続に使う Model Context Protocol について学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント一覧で **Agent** が選択されていることを確認します。
3. 指示ファイル更新の Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を検索し、PR を作成します。
5. GitHub 操作の **Allow** を求められたら、コマンドを確認して適切に許可します。
6. PR の作成後、次のプロンプトで PR をマージし、ローカルのブランチを `main` に戻すよう依頼します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェル コマンドの **Allow** を求められたら、内容を確認して許可します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の指示を使ってコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再送信し、提案コードに新しい標準が反映されることを確認しました。
- 次の演習で使えるよう、指示とヘルパー基盤を `main` にコミットしました。

次は、エージェント モードで指示を活用し、コードベース全体に新機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
