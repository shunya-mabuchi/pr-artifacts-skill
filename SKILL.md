---
name: pr-artifacts-skill
description: >-
  GitHub の PR に検証結果を PR artifacts として添えるときに使う。
  変更内容に応じて比較スライダーや操作動画、テスト結果の表を作成する。
  公式の GitHub CLI 拡張 gh-pr-artifact で Markdown と埋め込み HTML の PR artifacts を一覧表示、閲覧、公開、編集、復元、削除する。
  Markdown にはローカルの画像や動画も添付できる。GitHub Actions の成果物の管理、PR 本文の編集、コメントの投稿には使わない。
---

# PR に検証結果を添える

GitHub のプルリクエスト（PR）にテスト結果や変更前後の画面を PR artifacts として添付できる。
`gh pr-artifact` で PR artifacts を公開しても PR 本文は変更されず、コメントも投稿されない。

| 目的 | 操作 | 実行結果 |
|---|---|---|
| PR artifacts を探す | `list` | 一覧が表示される。 |
| PR artifacts の本文や編集履歴を読む | `view` | 既定では現在のバージョンが表示される。 |
| テスト結果を公開・更新する | `publish` | 自分の PR artifacts が作成または更新される。 |
| 本文やコミットの変更、添付の追加 | `edit` | 新しいバージョンが保存される。 |
| 前のバージョンに戻す | `edit --restore-version N` | 変更があれば、指定したバージョンの内容が新しいバージョンとして保存される。 |
| PR artifacts を削除する | `delete` | 削除後は復元できない。 |

## PR artifacts の作成基準

PR 本文とコードの差分を読み、レビューで何を確認するかを決める。
PR 本文と差分だけで変更の影響を判断できる場合や追加予定の内容がすべて既存の PR artifacts に含まれる場合は、作成を省く。
原則として HTML を使う。
動画を直接添付する場合や文章と表だけで説明できる場合は Markdown を使う。

| 変更内容 | 推奨する形式 | 作成する内容 |
|---|---|---|
| レイアウト・デザイン変更 | HTML | 同じ画面の変更前後の画像を重ねてスライダーで比較する。 |
| レスポンシブ対応 | HTML | PC、タブレット、スマートフォンの画面幅を切り替えて変更前後を比較する。 |
| 画面遷移・操作フロー変更 | Markdown＋動画 | 操作の開始から結果が表示されるまでを録画する。動画に操作手順を添える。 |
| アニメーション変更 | Markdown＋動画 | 同じ操作を変更前後に録画して動きを比較する。 |
| API 変更 | HTML | リクエストとレスポンスを変更前後で並べる。追加・変更・削除した項目を強調する。 |
| バックエンド変更 | HTML | 処理の流れはフロー図で、サービス間の呼び出し順はシーケンス図で示す。 |
| DB 設計変更 | HTML | 変更前後の ER 図とテーブル定義の差分を示す。 |
| 複雑なロジック変更 | HTML | 条件ごとに実行される処理を条件分岐図や処理フロー図で示す。 |
| パフォーマンス改善 | HTML | 同じ条件で測った変更前後の値をグラフで比較する。単位と測定条件も記す。 |
| テスト追加・変更 | HTML | 結果を集計して成否で絞り込めるようにする。失敗したテストは詳細も表示する。 |
| 大規模なリファクタリング | HTML | レビューする順にファイルへのリンクと変更理由を並べる（Code Tour）。 |
| 簡単な検証結果の報告 | Markdown | テスト項目と実行結果を一覧にする。 |
| 軽微な誤字修正 | 作成不要 | PR 本文と差分で確認する。 |

Markdown に静止画を添えるときは[添付手順](#変更前後の画像や操作動画を添付する)を参照する。

### 作成時の共通ルール

- 複数の変更を含む PR では画面比較や操作の録画など、目的ごとに PR artifacts を分けて別の名前を付ける。
- HTML には変更点の確認に必要な操作だけを用意する（比較・表示の切り替え・絞り込み・拡大表示）。
- 変更前後で画面幅、表示データ、操作手順をそろえて実際の画面をスクリーンショットや動画に収める。
- テストには実行結果を、性能比較には実測値を使い、検証したコミットと実行条件を記す。
- 架空のデータや未確認の結果は載せず、検証できなかった項目には「未確認」とその理由を記す。

### HTML の見た目と操作性を確認する

部品の HTML、CSS、JavaScript は [デジタル庁デザインシステム（DADS）の公式 GitHub リポジトリ](https://github.com/digital-go-jp/design-system-example-components-html) を優先して参照する。
配色・文字サイズ・余白とアクセシビリティの基準は [DADS 公式サイト](https://design.digital.go.jp/dads/introduction/) と下表の各ガイドで確認する。
部品の見た目と動作は [Storybook](https://design.digital.go.jp/dads/html/) で確認する。
DADS の Markdown ドキュメントは必要なときに [公式リソース](https://design.digital.go.jp/dads/resources/) からオンラインで参照し、ローカルには保存しない。
DADS はレポートの見出しや表、操作部品に適用する。
検証対象のスクリーンショットや録画の見た目は変えない。
HTML では `--attach` を使えないため、比較画像は [GitHub 公式の Visual Diff の例](https://github.com/github/pr-artifacts-getting-started/blob/main/recipes/visual-diff.mjs) のようにデータ URL で HTML に埋め込む。

| DADS の参照先 | HTML の作成・確認方法 |
|---|---|
| [カラー](https://design.digital.go.jp/dads/foundations/color/)・[スタイルガイド](https://design.digital.go.jp/dads/guidance/local-design-system/) | 本文と背景のコントラスト比を 4.5:1 以上にする。差分やテスト結果には色に加えて「追加」「削除」「成功」「失敗」などのラベルを付ける。 |
| [タイポグラフィ](https://design.digital.go.jp/dads/foundations/typography/)・[余白](https://design.digital.go.jp/dads/foundations/spacing/) | 見出し、本文、注記ごとに文字サイズと行間をそろえる。画像と説明の間は狭くし、別の検証項目との間は広く取る。 |
| [テーブル](https://design.digital.go.jp/dads/components/table/) | 列見出しに比較対象と単位を記す。変更前後の値は同じ行に並べ、数値を右にそろえる。 |
| [ボタン](https://design.digital.go.jp/dads/components/button/) | 「変更前を表示」「絞り込みを解除」など、操作の結果が分かる名前を付ける。キーボードで移動したときにフォーカスの位置が見えるようにする。 |

比較スライダーには「変更前」「変更後」と表示し、ドラッグに加えてキーボードでも表示範囲を変えられるようにする。
公開前に HTML をブラウザーで開き、PC とスマートフォンの画面幅で文字や画像が欠けず、比較や絞り込みを操作できるか確認する。

## GitHub CLI の拡張と認証先を確認する

`gh pr-artifact` はプレビュー中で仕様が変わる場合があるため、ヘルプで使い方を確認する。
`gh auth status` で対象の PR があるホストの認証状態を確認する。

```sh
gh pr-artifact --help
gh auth status --hostname github.com
```

拡張が未導入で、利用者がインストールを許可した場合に限り、`gh extension install github/gh-pr-artifact` を実行する。

## 対象の PR と PR artifacts の番号を確認する

例の `OWNER/REPO` と `123` を対象のリポジトリと PR 番号に置き換え、`list` で PR artifacts の番号を調べる。

```sh
gh pr-artifact list 123 --repo OWNER/REPO
gh pr-artifact list https://github.com/OWNER/REPO/pull/123
gh pr-artifact list 123 --repo OWNER/REPO --commit all
```

| 指定方法 | 選ばれる対象 |
|---|---|
| 正の整数の PR 番号 | `--repo [HOST/]OWNER/REPO`（短縮形は `-R`）を明示する。省略すると `GH_REPO`、現在の作業ディレクトリのリポジトリの順で選ばれる。 |
| PR の URL | `--repo` よりも URL のホストとリポジトリが優先される。 |
| PR 番号と PR artifacts の番号（`123 7`）、または PR artifacts の URL（`https://github.com/OWNER/REPO/pull/123/artifacts/7`） | `view`、`edit`、`delete` で作成者を問わず PR artifacts を指定できる。別の人が同じ名前で作成した PR artifacts は番号で区別する。 |
| PR 番号と PR artifacts の名前（`123 test-results`） | `edit` と `delete` で自分の PR artifacts だけを指定できる。数字だけの引数は番号として扱われる。`view` では名前を使えない。 |

| `list` の指定 | 表示される範囲 |
|---|---|
| `--commit` を省略、または `--commit current` | PR の先頭コミットに対応するバージョンが表示される。該当するものがなければ、コミットに関連付けられていない最新のバージョンが選ばれる。 |
| `--commit FULL_OID` | 指定したコミットを基準に上と同じ条件で選ばれる。`FULL_OID` には完全なコミット ID を指定する。 |
| `--commit all` | 既定の一覧にないものも含め、コミットを問わず PR artifacts ごとに最新バージョンが表示される。 |
| `--type generic` または `--type embedded_html` | `generic` で Markdown に、`embedded_html` で埋め込み HTML に絞り込む。 |
| `--limit N` | 最大 N 件が表示される。指定しなければ全ページが自動で取得される。 |

| `list` の結果 | 端末での表示 | パイプ（`\|`）やリダイレクト（`>` で上書き、`>>` で追記）での出力 |
|---|---|---|
| 1 件以上 | 件数と対象の下に `NUMBER` `NAME` `TYPE` `COMMIT` `UPDATED` の表が表示される。ID は先頭 7 文字で、更新時刻は相対時間で表示される。 | 見出しは出力されない。番号、名前、種類、完全なコミット ID、更新日時（RFC 3339）がタブ区切りで出力される。未設定の ID や日時は空欄だ。 |
| 0 件（終了コード 0） | 標準エラーに `no artifacts found on OWNER/REPO#123` と表示される。 | 何も出力されない。 |
| 失敗（終了コードが 0 以外） | 標準エラーに原因が表示される。 | 0 件と判断せず、標準エラーを確認する。 |

## 本文と編集履歴を読む

通常の一覧には本文が含まれないため、`view` に PR artifacts の番号（例では `7`）を指定して現在の本文を読む。

```sh
gh pr-artifact view 123 7 --repo OWNER/REPO
gh pr-artifact view 123 7 --repo OWNER/REPO --version 2
gh pr-artifact view 123 7 --repo OWNER/REPO --json body --jq .body
gh pr-artifact view 123 7 --repo OWNER/REPO --json versions
```

| 読み方 | 出力と指定方法 |
|---|---|
| 端末で読む | PR artifacts の情報と本文が表示される。Markdown は整形され、埋め込み HTML はソースのまま表示される。 |
| パイプ（`\|`）で受け取る | `name` `number` `version` `type` `commit` `creator` `created` `updated-by` `updated` `url` の順に 1 行ずつ出力される。区切り行 `--` の後に加工前の本文が続く。 |
| バージョンや表示先を選ぶ | `view` では `--version N`（過去のバージョン）、`--json`（JSON 出力）、`--web`（ブラウザーで開く）を併用できない。非対話環境では `--web` を使わない。 |
| 一覧や本文の出力を整形する | `list` と `view` では `--json fields`、`--jq expression`、`--template template` を使える。JSON では一覧が配列で返される。個別の PR artifacts はオブジェクトで返される。 |
| JSON の項目を選ぶ | `list` と `view` に共通する項目は `body` `commitOid` `createdAt` `creator` `id` `name` `number` `type` `updatedAt` `updatedByActor` `url` だ。 |
| 過去の本文を JSON で読む | `view --json versions` で新しい順に並ぶ履歴から目的のバージョンを選ぶ。各バージョンには `version` `name` `body` `commitOid` `actor` `createdAt` が含まれる。 |

## 公開・編集の前に内容と権限を確認する

`publish` と `edit` には試行モードがない。
本文や添付ファイルが実際に送信されるため、動作確認には使わない。

| 確認項目 | 実行前に確認すること |
|---|---|
| 対象 | リポジトリと PR を特定する。`list` で PR artifacts の名前か番号を照合する。 |
| 本文と添付 | 本文をローカルで用意して添付ファイルのパスを確認する。本文と添付に秘密情報や公開対象外の内容がないか確認する。 |
| 利用者の承認 | 利用者が指定した承認手順に従う。承認が必要な場合は対象のリポジトリと PR を示す。PR artifacts の名前、公開する全文、添付一覧も示して承認を得る。 |
| 添付の権限 | 対象リポジトリへの書き込み権限が必要だ。GitHub Enterprise Server ではファイルを添付できない。 |
| github.com の GitHub Actions からの添付 | アップロード機能のフラグが有効な環境で、ワークフローに `contents: write` と `pull-requests: write` の両方が必要だ。PR artifacts 用の[認可手順](https://github.com/github/gh-pr-artifact#usage)は自動で実行される。 |

## テスト結果を同じ名前で公開・更新する

テスト結果を更新するには `publish` で前回と同じ名前を指定し、今回の結果を全文で渡す。
対象の PR に自分の同名の PR artifacts があれば、1 回のリクエストで本文全体が新しいバージョンに置き換えられ、なければ新規作成される。
更新時に種類（Markdown または埋め込み HTML）を変えると公開に失敗する。
他の人が同じ名前で公開した PR artifacts は変更されない。

```sh
# 公開方法を一つ選ぶ。最初の 2 例では PR artifacts の名前が同じだ。
# 複数行の Markdown をファイルから公開する。
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name test-report --body-file ./report.md

# 短い本文を直接指定する。
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name test-report --body 'Tests passed: 42. No failures.'

# HTML ファイルを埋め込み HTML として公開する。
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name coverage --body-file ./coverage.html

# 2 件をまとめて公開し、2 件目だけ PR artifacts の名前を指定する。
gh pr-artifact publish 123 --repo OWNER/REPO report.md 'plan.md#Implementation plan'
```

| 指定するもの | 条件 |
|---|---|
| 本文 | `--body` と `--body-file` は併用できない。複数行ならファイルを使い、標準入力なら `--body-file -` を指定する。直接入力と標準入力では `--name` が必須だ。空白だけの本文やバイナリは拒否されるため、内容のある UTF-8 テキストを渡す。 |
| ファイル名を直接並べる場合 | 本文のオプションとは併用できない。ファイル名から使えない文字を除いて名前が付けられる。各ファイルに `#<name>` を付けるか、1 件だけなら `--name` で PR artifacts の名前を指定できる。 |
| PR artifacts の名前 | 先頭と末尾には文字か数字を使う。途中には Unicode の結合文字、空白、ピリオド、ハイフン、アンダースコアも使える。ASCII の数字だけの名前は避ける。 |
| 種類 | `.html` と `.htm` は `embedded_html`、それ以外は `generic` として扱われる。`--type generic` または `--type embedded_html` を指定すると、すべての PR artifacts にその種類が適用される。公開後は種類を変更できない。 |
| コミット | 既定では公開時の PR の先頭コミットに関連付けられる。テストしたコミットを指定するときは `--commit FULL_OID` に小文字の 16 進数 40 桁または 64 桁を渡す。短縮形は使えない。 |
| コミットに関連付けない場合 | `publish` で `--commit ''` を指定すると、コミットの追加後も既定の一覧の表示対象になる。 |
| 自動実行 | `publish` では `GITHUB_TOKEN` などのインストールトークンも使える。 |

## 変更前後の画像や操作動画を添付する

画像や動画を添付できるのは Markdown（`generic`）だけで、本文にリンクを書くだけではローカルファイルは送信されない。
次の例では作業ディレクトリに `report.md` と `screenshots/` を置き、本文で参照する画像ごとに `--attach` を指定する。

```md
# ログイン画面を比較する

## 変更前

![変更前のログインフォーム](./screenshots/before.png)

## 変更後

![変更後のログインフォーム](./screenshots/after.png)
```

```sh
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name visual-report --body-file ./report.md \
  --attach ./screenshots/before.png \
  --attach ./screenshots/after.png
```

| 確認する箇所 | 指定方法と公開結果 |
|---|---|
| パス | `--attach` の相対パスは作業ディレクトリを基準にする。カンマで区切らず、ファイルごとに指定する。本文中の相対パスは本文ファイルのあるディレクトリ、作業ディレクトリの順に照合される。直接入力と標準入力では作業ディレクトリだけが使われる。 |
| 本文中の参照 | 一致したリンク先は GitHub の添付用 URL に置き換えられる。画像の代替テキストは維持され、コードブロック内とインラインコード内のパスは変更されない。 |
| 本文で参照していない添付ファイル | 本文の末尾に追加される。画像の代替テキストを指定するには、パスと `#代替テキスト` をまとめて引用符で囲む。動画には代替テキストを指定できない。 |
| 動画の再生 | 本文に参照を書かずに動画を添付するか、独立した段落に `![](./demo.mp4)` だけを書く。この画像記法は再生用 URL に置き換えられる。通常のリンクは動画プレーヤーに変換されない。参照形式の画像記法（`![][id]`）は動画では拒否される。 |
| 複数の PR artifacts を一度に公開する場合 | 各添付ファイルを少なくとも 1 件の PR artifacts から参照する。同じファイルを複数回参照しても、送信されるのは 1 回だけだ。 |

```sh
# 画像だけを末尾に添える別の例だ。同名の PR artifacts を更新する場合は本文も置き換わる。
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name visual-report --body 'Updated login form.' \
  --attach './screenshots/after.png#Login form after the change'

# 動画の再生用 URL を末尾に追加する。
gh pr-artifact publish 123 --repo OWNER/REPO \
  --name demo --body 'Login flow recording.' --attach ./demo.mp4
```

| 添付の条件 | 上限と形式 |
|---|---|
| 件数とファイル | 1 回に異なるファイルを 50 件まで指定できる。空でない通常のローカルファイルを使う。ディレクトリや標準入力は指定できない。 |
| 画像 | PNG、JPG、JPEG、GIF、WebP、SVG を 1 件あたり 10 MiB まで添付できる。 |
| 動画 | MP4、MOV、WebM を 1 件あたり 100 MiB まで添付できる。サーバー側の上限がこれより小さい場合もある。 |

## 既存の PR artifacts を編集する・過去のバージョンに戻す

編集前に `view` か `list --json number,name,creator` で対象を確認し、復元する場合は `view --json versions` の履歴からバージョンを選ぶ。

```sh
# 目的に合う行を一つ選んで実行する。
gh pr-artifact edit 123 7 --repo OWNER/REPO --body-file ./report.md
gh pr-artifact edit 123 7 --repo OWNER/REPO --attach ./screenshots/after.png
gh pr-artifact edit 123 7 --repo OWNER/REPO --commit FULL_OID
gh pr-artifact edit 123 7 --repo OWNER/REPO --restore-version 2
gh pr-artifact edit 123 test-results --repo OWNER/REPO --body-file ./results.md
```

| 変更内容 | 操作と制限 |
|---|---|
| 本文の差し替え | `--body` または `--body-file` を指定すると本文全体が差し替えられる。 |
| 添付の追加 | `--attach` だけを指定すると現在の本文の末尾に添付が追加される。 |
| コミットの変更 | `--commit` を省略すると元の関連付けが維持される。`--commit FULL_OID` で変更できる。API で関連付けを解除できないため、`edit` では `--commit ''` が拒否される。 |
| 誤った更新の取り消し | `--restore-version N` でバージョン N の本文が新しいバージョンとして保存される。関連付けられたコミットがあればその情報も保存される。現在の内容と一致すれば保存は省略され、`skipped` が返される。 |
| 名前による編集 | 自分の PR artifacts が見つからない場合は「該当なし」が返される。対象が一つに決まらない場合は編集が拒否される。`--body`、`--body-file`、`--commit` では PR artifacts の名前が直接 API に送信されるため `GITHUB_TOKEN` も使える。 |
| 名前による添付追加・復元 | PR artifacts の番号が先に照会されるため、`--attach` や `--restore-version` には `GET /user` を利用できる認証情報が必要だ。 |
| 名前と種類 | どちらも変更できない。名前を変えるために PR artifacts の作成と削除を組み合わせない。 |

## 本文と添付の保存結果を確認する

`created` や `updated` と表示されても添付に失敗している場合があるため、終了コードと失敗理由も確認する。
端末以外では `publish` と `edit` の結果がタブ区切りの 5 列で出力されるため、空欄も 1 列として数える。

```text
status	artifact-number	name	source	reason
```

| 確認する項目 | 判定方法 |
|---|---|
| `source` 列 | ファイルなら `#<name>` を除いたパス、標準入力なら `-`、`--body` なら空欄だ。 |
| 保存成功 | 終了コードが 0 で `status` が `created`、`updated`、`restored` のいずれかであることを確認する。さらに `artifact-number` に番号があり `reason` が空欄なら保存に成功している。 |
| 復元の省略 | `skipped` は復元による変更がなかったことを示す。 |
| 入力エラー | 標準エラーに原因と使い方が表示される。タブ区切りの結果は出力されない。 |
| 添付の失敗 | 最初の失敗で送信が中断される。送信済みのファイルがなければ本文も保存されない。1 件以上あればそのファイルだけを添付して本文の保存が試みられる。失敗したファイルと未送信のファイルへの参照は元のままだ。 |
| 一部だけ成功 | `created` または `updated` に失敗理由が付き、終了コードが 0 以外になる。本文は保存されたが添付に失敗したと報告する。 |

本文の保存に失敗しても送信済みのファイルが残る場合があり、この拡張では送信を取り消せない。
失敗や一部成功のときは、同じファイルを重複して送信しないよう再実行を止める。
再公開する前にエラーと保存内容を確認し、原因を直してから必要な承認を得る。
`publish` または `edit` を実行するたびに対象の PR と PR artifacts の名前を報告する。
PR artifacts の番号と URL は取得できた範囲で添え、未解決のエラーがあればその内容も伝える。
URL は `view` か `list` の JSON 出力の `url` から取得する。

## 削除する PR artifacts を特定し、実行結果を確かめる

削除した PR artifacts は復元できないため、対象を 1 件ずつ特定して利用者から削除の承認を得る。
端末で `--yes` を省くと確認メッセージが表示され、利用者が削除を拒否すると終了コード 2 が返される。
対話で確認できない環境では承認を得た後に `--yes` を指定する。

```sh
# 番号で指定すると、他の人の PR artifacts も削除対象になる。
gh pr-artifact delete 123 7 8 --repo OWNER/REPO --yes

# 名前で指定すると、自分の PR artifacts だけが削除対象になる。
gh pr-artifact delete 123 test-results --repo OWNER/REPO --yes
```

| 実行環境 | 削除結果の確認方法 |
|---|---|
| 端末 | 成功と失敗のどちらも標準エラーに表示される。 |
| パイプ（`\|`） | 成功時は何も出力されない。失敗時には標準エラーに `<number-or-name>: <reason>` と出力される。 |
| 複数件を指定した場合 | 一部だけ削除される場合がある。再試行の前に終了コードと報告された PR artifacts の番号を照合する。 |
