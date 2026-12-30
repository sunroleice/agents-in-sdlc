---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」行うかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを通して、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に適用される方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、ここでは変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期に動作するため、リアルタイムに並べて影響を示すのが難しいためです。後の演習で cloud agent が作成したプルリクエストをレビューする際に、指示ファイルの効果を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発手順に関する次のガイドラインがあります。

- データ層には必ず単体テストを追加します。
- UI はダーク モードにし、現代的な見た目にします。
- コードに TSDoc ドキュメント コメントを追加します。
- 各ファイルの冒頭に、ファイルの用途を説明するコメント ブロックを追加します。

指示ファイルを使って、Copilot がこれらの手順に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝えられます。コーディング規約、ライブラリ、コード コメントの好みなどを指定して、より関連性の高い提案やコード スニペットを得られます。リポジトリ全体、または特定のファイル種別に指示を設定できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、このリポジトリへのすべてのリクエストで Copilot に送信されます。技術スタック、構築しているものの概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに共通するプロジェクト情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語や、UI コンポーネントや単体テスト作成などのタスクを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に利用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成について詳しく扱うことは、このワークショップの範囲外です。サンプル プロジェクトには、代表的な方法が含まれています。

- `copilot-instructions.md` には、構築するもの、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関わる情報を記述します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ層などのファイル種別や特定タスク向けの指示を記述します。
- 自然な言葉を使い、明確な指針と、適切なコードや不適切なコードの例を示します。

指示ファイルにも AI の使い方にも、唯一の正解はありません。プロジェクトで試しながら、適切な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意しましょう。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを生成してもらうこともできます。操作方法は環境によって異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。該当するレッスンで説明します。
>
> テンプレートや出発点を探すには、多数の指示ファイル、カスタム エージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中核となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** に関するサブセクションも、Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob はリポジトリ ルートからのパスに適用され、たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象になります。
5. このプロジェクトで単体テストを作成するときの指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の指示ファイル (たとえば `unit-tests.instructions.md`) や既存ファイルへのリンクを確認します。これにより大きな指示を再利用可能な小さなファイルに分割し、コード生成の参考例を示せます。パスはリポジトリ ルートではなく、指示ファイルの場所を基準とします。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc コメントとファイル ヘッダーの規則を追加します。

## リポジトリ全体の標準を追加する

この演習で行う編集は、コード内に TSDoc ドキュメント コメントとファイル レベルのコメント ヘッダーを置くというプロジェクト全体の規則を追加することです。後の演習で Issue を割り当てると、cloud agent がこの規則を参照します。

編集前に、作業用ブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み込みますが、編集もブランチ上で管理します。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` はプロジェクト全体に関する情報を Copilot に提供します。コード提案を改善できるよう、コーディング標準を記録します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。既存のコーディング標準を確認し、コード内ドキュメントの規則がまだないことを確かめます。
3. 既存の標準の直後に、ファイル ヘッダーと TSDoc コメントを追加する次の Markdown を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ レベルの `.github/copilot-instructions.md` はプロジェクト全体に適用し、`*.instructions.md` は特定の言語、ファイル種別、タスクに適用します。今回追加したドキュメント コメントの規則のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチにある指示を読み込みます。次の演習で Copilot に割り当てた Issue からブランチが作られるとき、指示が使われるよう、変更を `main` にマージします。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。これにより、次の演習で cloud agent がこの指示を読み込めます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合、ブランチ作成の手順を省略して、`main` に直接コミットできます。ブランチを使う手順は、実際のプロジェクトの進め方を模しています。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。後の演習で cloud agent が作成するプルリクエストに、この標準が反映されます。

次は [GitHub Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
