# pr-artifacts-skill

`pr-artifacts-skill` を使うと、GitHub のプルリクエスト（PR）に画面比較やテスト結果を添えられる。
PR に添える HTML や Markdown の文書を PR artifacts と呼ぶ。
[GitHub 公式のサンプル](https://github.com/github/pr-artifacts-getting-started/pull/1/artifacts/5)ではスライダーを動かして変更前後の画面を比較できる。

## PR artifacts で何を確認できるか

| 確認したいこと | 形式 | レビューでの使い方 |
|---|---|---|
| レイアウトの変更 | HTML | PC とスマートフォンの画面幅を切り替えて変更前後を見比べる。 |
| 操作手順の変更 | Markdown＋動画 | 操作を始めてから結果が表示されるまでの流れを動画で確認する。 |
| テストの成否 | Markdown | テスト項目と実行結果を表で確認する。 |
| 処理時間の短縮 | HTML | 同じ条件で測った変更前後の値をグラフで比較する。 |

エージェントは PR 本文と差分を読み、[作成基準](SKILL.md#pr-artifacts-の作成基準)に沿って形式を選ぶ。
誤字の修正など、差分だけで変更の影響が分かる場合は作成を省く。

## インストール方法

エージェントは [SKILL.md](SKILL.md) の手順に従い、PR artifacts の閲覧や公開に[公式の GitHub CLI 拡張](https://github.com/github/gh-pr-artifact)を使う。

### 1. スキルをインストールする

macOS や Linux で [Codex](https://developers.openai.com/codex/skills/) を使う場合は [Git](https://git-scm.com/downloads) でスキルを `~/.agents/skills/pr-artifacts-skill` に配置する。

```sh
git clone https://github.com/shunya-mabuchi/pr-artifacts-skill.git "$HOME/.agents/skills/pr-artifacts-skill"
```

Codex CLI または IDE 拡張で新しいセッションを開き、`$` を入力してスキルの候補に `pr-artifacts-skill` が表示されるか確認する。

### 2. GitHub CLI 拡張をインストールする

[GitHub CLI](https://cli.github.com/)（`gh`）を用意し、`gh auth status --hostname github.com` で認証状態を確認する。
GitHub CLI でログインしていなければ `gh auth login --hostname github.com` を実行する。
拡張をすでに使っている場合は 2 行目だけを実行する。

```sh
gh extension install github/gh-pr-artifact
gh pr-artifact --help
```

ヘルプに `list` や `publish` が表示されればインストールは完了だ。

### 3. GitHub で PR artifacts を有効にする

GitHub.com のプロフィール画像から「Feature preview」を開き、[Pull Request Artifacts](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request) の「Enable」を選ぶ。

## 使い方

### GitHub 公式のサンプルを読む

Codex に次の依頼を入力すると、PR を変更せずに公開済みの PR artifacts を確認できる。

```text
$pr-artifacts-skill
https://github.com/github/pr-artifacts-getting-started/pull/1
全コミットを対象に PR artifacts の一覧を取得して。
Visual Diff の URL と、何を比較できるかを教えて。
```

ターミナルで一覧を確認するには次のコマンドを実行する。

```sh
gh pr-artifact list https://github.com/github/pr-artifacts-getting-started/pull/1 \
  --commit all --json number,name,type
```

### 自分の PR で画面を比較する

対象のリポジトリを Codex で開き、例の URL を自分の PR の URL に置き換えて依頼する。

```text
$pr-artifacts-skill
https://github.com/OWNER/REPO/pull/123
一覧画面を変更前後で比較する HTML を作って。
同じテストデータで PC とスマートフォンの画面を撮影して。
画面幅を切り替えてスライダーで比較できるようにして。
まだ公開せず、ローカルに保存してパスを教えて。
```

保存した HTML をブラウザーで開き、画面の違いを確認できるか、個人情報や認証情報が映っていないかを確かめる。
同じ PR に自分が公開した PR artifacts と同じ名前で再公開すると、本文全体が置き換えられる。
新しい名前で公開するには同じ会話で次のように依頼する。

```text
$pr-artifacts-skill
確認した HTML を先ほどの PR に visual-diff という名前で公開して。
同じ名前がすでにあれば更新せずに止めて。
公開後に PR artifacts の URL を教えて。
```

公開後は PR の「Artifacts」タブで `visual-diff` を開く。
PR 本文は変更されず、コメントも投稿されない。

## スキルと拡張を更新する

```sh
git -C "$HOME/.agents/skills/pr-artifacts-skill" pull --ff-only
gh extension upgrade github/gh-pr-artifact
```

## ライセンス

このスキルには [MIT ライセンス](LICENSE) が適用される。
