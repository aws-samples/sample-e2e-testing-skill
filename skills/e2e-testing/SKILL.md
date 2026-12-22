---
name: e2e-testing
description: "利用者やほかのシステムと同じ入口(ブラウザの画面、API、画面を持たないバッチ処理(ジョブ))からアプリを動かして確かめる E2E テスト(システムテスト、受け入れテストと呼ぶものを含む)に関わる作業全般で使う。例: E2E テストを導入・作成したい、テストシナリオや要件を決めたい、要件 ID を採番したい、.feature(Gherkin)をテストコード化したい、E2E テストを実行して結果や証跡を残したい、要件とテストの対応を確認したい、テストの結果を記録したい、E2E テストが落ちた・flaky を直したい、画面、API、バッチの E2E テストの抜けや未検証箇所を、アプリとジョブのコードカバレッジで洗い出したい、要件とシナリオを表で見たい、レビュー用の CSV を出したい、E2E テスト(Playwright)のコードを書く・直すとき、ブラウザの画面を操作して画面で結果を確かめるテスト、API を HTTP で呼んで応答と DB で結果を確かめるテスト、ジョブを起動して終了コード、DB、ファイル、ログで結果を確かめるテストを作りたい・実行したいとき。"
---

# E2E テスト(e2e-testing)

このスキルでの E2E テストは、一連の業務の操作を、アプリの本物の入口から始めて結果が表れるまで通して確かめるテスト。テスト対象のアプリは、入口からデータベースなどの永続化層まで本物の構成要素をつないだ、本番相当の検証環境で動かす。入口は次の 3 つで、3 つとも同じ扱いにする。

| 入口 | feature-map の `entry` | テストがすること | 合否を判断する結果 | 入口の文書 |
|---|---|---|---|---|
| 画面 | `ui` | 利用者と同じようにブラウザの画面を操作する | 画面に表れた結果 | [ui.md](references/ui.md) |
| API | `api` | 画面を通さずに API を本物の入口から HTTP で呼ぶ | HTTP の応答と DB に表れた結果 | [api.md](references/api.md) |
| バッチ | `batch` | 画面を持たないバッチ処理(ジョブ)を本物の入口から起動する | 終了コード、DB、ファイル、ログに表れた結果 | [batch.md](references/batch.md) |

3 つの入口は、同じ仕様書(.feature、要件 ID、照合ツール、ビューア、evidence)と、同じ「ユーザーが判断すること」で扱う。入口によらない流れは、この文書と references/ の共通の文書に書く。入口ごとに違う所(画面の playwright-cli と seed、API の `request`、ジョブの起動と終わりの待ちと止め方)は、入口の文書に同じ見出しの並びで書く。

バックエンドとつながない画面部品のテスト、API のハンドラや部品を単体で呼ぶテスト、ジョブの中の部品(ステップ、クラス)を直接呼ぶテスト、性能と使いやすさの評価は扱わない。

.feature(Gherkin)は、テスト生成 → 実行 → 結果確認を繰り返して検証し続ける仕様として扱う。実行結果と食い違えば書き換えるが、書き換えるかどうかはユーザーが決める。

## 規約ダイジェスト

要件・シナリオ・テストコード・実行結果は ID でつなぐ。要件は .feature の `Rule:` に要件 ID 付きで書き、シナリオとテストにはシナリオ ID をそのまま書く(形式は [conventions.md](references/conventions.md))。対応の有無と不整合の有無は、照合ツール `scripts/e2e-trace.mts` の標準出力と終了コードだけで判断する。ファイル名やシナリオ名が似ていることや推測で補わない。`features/last-run.json`(照合ツールが書く全体実行の結果の控え)と `features/viewer/`(ビューアの出力)は生成物なので、手で編集しない。

## 前提条件

作業の最初に、扱う入口に合わせて次を確かめる。確認と導入のコマンドは [setup.md](references/setup.md) の「1. 前提条件とワークスペースの確認」と、入口の文書の「前提条件」にある。Windows(PowerShell)で実行するときのコマンドの読み替えも、setup.md のその節にある。

- テストを実行する機械の Node.js が 22.18 以上であること(照合ツールを型ストリップで直接実行し、表とレビュー用 CSV のビルドにも使うため)。どの入口でも確かめる

画面の機能を扱うときは、次も確かめる。API とバッチの機能だけを扱うときは、確かめない。

- playwright-cli スキルが使えること。ブラウザ操作、テストのデバッグ実行(`--debug=cli` / attach)、コード生成は playwright-cli スキルの手順で行い、本スキルには書かない
- playwright-cli コマンドが動くこと

欠けていれば作業を始めず、導入を案内して待つ。Node.js が古い場合も更新を待ち、`--experimental-strip-types` で回避しない。

## 照合ツールの版の確認

作業の最初に、プロジェクトの `scripts/e2e-trace.mts` と、このスキルのディレクトリの `scripts/e2e-trace.mts` の版を比べる。版は、ファイルの中の `export const TRACE_TOOL_VERSION = <整数>;` の行の整数。このスキルのディレクトリは、このスキルを読み込んだ場所(`viewer/build.mjs` を実行するときと同じ)。プロジェクトに `scripts/e2e-trace.mts` がまだ無いとき(setup の前)は比べない。

- プロジェクトのコピーが古い: ユーザーに確認せずにスキルの `scripts/e2e-trace.mts` をコピーし直し、そのことを報告に書く
- 版が同じなのに、改行を LF にそろえて比べた中身が違う: プロジェクトで手が入っている。上書きしてよいかユーザーに聞く
- プロジェクトのコピーで版の行が読めない: 上書きしてよいかユーザーに聞く
- プロジェクトのコピーのほうが新しい: コピーしない。スキルを更新するよう報告に書く

## 読んだものの控え

作業の始めから終わりまで(テストを回した後の確認の間も含む)、次のものの中身を見るたびに、読んだ箇所(file:行 か URL)と読んだ目的を、プロジェクトの `features/reading-log.md` に書き足す。対象は、アプリのソース、設定ファイル、アプリを動かす手順のファイル(compose、起動のスクリプトなど)、参考資料(公式の文書を含む)。どの決まりや手順を何から決めたかを、後で示すため。

- プロジェクト(`features/`)を作る前に読んだものも、同じ形で控えておき、作ったときに写す
- grep などで当たった行を見たときも、読んだものに数える。探した語と当たった file:行 は、まとめて 1 行に書いてよい。当たった行は省かない(「など」と書かない)
- 当たりが多いとき(目安は 30 を超えるとき)は、当たった file:行 の全部を `features/reading-log/` の下のファイルに保存し、控えの行には、探した語、当たりの数、そのファイルのパスを書く。保存するファイルには行の中身を入れない(資格情報が入ることがあるため)
- ファイルの名前の一覧は、それをもとに決まりや手順を決めたときだけ書く
- アプリを動かして見たもの(画面、応答、DB の行、ログ)は、ここには入れない
- サブエージェントが読んだものも、読んだ箇所を返させて書き足す
- 機能ごとの `sources`(feature-map)とは別のもの。`sources` は今までどおり書く

## ルーティング

状況に合う文書を、作業の前に読む。工程ごとの作業では、機能の `entry` の列にある入口の文書の節を先に読み、続けて「共通」の列の文書を読む。入口の文書を初めて読むときは、冒頭と「対象にする機能」も読む。

| 状況 | 共通 | 画面(`ui`) | API(`api`) | バッチ(`batch`) |
|---|---|---|---|---|
| 初めて導入する / 環境・テストデータ初期化が整っていない | [setup.md](references/setup.md) | [ui.md](references/ui.md) の「前提条件」と「setup」 | [api.md](references/api.md) の「前提条件」と「setup」 | [batch.md](references/batch.md) の「前提条件」と「setup」 |
| 何をテストするか決めたい / シナリオ・要件を作りたい / 要件 ID を採番したい | [defining.md](references/defining.md) | [ui.md](references/ui.md) の「defining」 | [api.md](references/api.md) の「defining」 | [batch.md](references/batch.md) の「defining」 |
| .feature をテストコード化したい | [generating.md](references/generating.md) | [ui.md](references/ui.md) の「generating」 | [api.md](references/api.md) の「generating」 | [batch.md](references/batch.md) の「generating」 |
| テストコードを書く・直す(どの局面でも) | [test-code-rules.md](references/test-code-rules.md) | [ui.md](references/ui.md) の「テストコードの決まり」 | [api.md](references/api.md) の「テストコードの決まり」 | [batch.md](references/batch.md) の「テストコードの決まり」 |
| E2E テストを実行して結果・証跡を残したい | [running.md](references/running.md) | [ui.md](references/ui.md) の「running」 | [api.md](references/api.md) の「running」 | [batch.md](references/batch.md) の「running」 |
| テストが失敗した / flaky を直したい | 失敗一覧は [running.md](references/running.md)(データ初期化付き)で取る。診断は 1 件ずつ行う。処置は下の「失敗と不整合の扱い」に従う | [ui.md](references/ui.md) の「失敗の診断」 | [api.md](references/api.md) の「失敗の診断」 | [batch.md](references/batch.md) の「失敗の診断」 |
| アプリの機能が変わった / 仕様変更にテストを追随させたい | [defining.md](references/defining.md) で再定義し、[generating.md](references/generating.md) へ | [ui.md](references/ui.md) の「defining」と「generating」 | [api.md](references/api.md) の「defining」と「generating」 | [batch.md](references/batch.md) の「defining」と「generating」 |
| テストの抜け・未検証箇所をカバレッジで洗い出したい | [coverage.md](references/coverage.md) | [ui.md](references/ui.md) の「coverage」 | [api.md](references/api.md) の「coverage」 | [batch.md](references/batch.md) の「coverage」 |

入口によらない作業:

| 状況 | 読むもの |
|---|---|
| テストの結果を記録したい | [running.md](references/running.md) の「4. 結果の記録」(全体実行の後にだけ行う) |
| 要件とテストの対応を確認したい | `npm run e2e:trace` を実行する(検査だけで、何も書かない)。出力の読み方は [conventions.md](references/conventions.md) の「照合ツール(e2e-trace)」 |
| 要件とシナリオを表で見たい / レビュー用の CSV を出したい | [viewer/README.md](viewer/README.md) |
| 要件を指定して実行したい | [running.md](references/running.md) の「要件を指定した実行」 |
| 時計を進めて、何日もまたぐ流れを扱う(どの entry の機能でも。導入、定義、生成、実行、失敗の診断のどれでも) | 上の表の文書に加えて、作業の前に [time.md](references/time.md) を読む |
| パス・命名・ID・config・.gitignore・.gitattributes を確認したい | [conventions.md](references/conventions.md) |

「E2E テストをやりたい」「次は何をすればいい?」のような漠然とした依頼では、`features/feature-map.json` の有無と内容から現在地を判断し、次の段階を提案する。feature-map が無ければ setup → defining の初回調査から始める。

## 機能ループ

全機能を工程ごとにまとめて進めず、1 機能ずつ最後まで通す:

```
feature-map の順に機能を 1 つ選ぶ
  → defining: 探索 → 要件案(Rule)とシナリオ候補(ID 案付き)と疑問点を提示
  → ユーザーが候補を取捨・編集し、.feature を確定する
  → generating: シナリオごとにテストを生成して実行
  → 食い違いは「失敗と不整合の扱い」に従う
  → 全シナリオ green、照合ツール(npm run e2e:trace)で対象機能の不整合 0
  → feature-map を テスト済み にして次の機能へ
```

機能を 1 つ終えたら generating.md「機能の締め」の報告をし、ターンを終えずに次の機能の探索に進む。ターンを終えてユーザーを待つのは、.feature の候補や修正案を提示したとき、アプリのバグ疑いを質問したとき、各 reference でユーザーへの質問・依頼が求められているとき、全機能が `テスト済み` か `対象外` になったときだけ。

.feature の候補は、1 回の提示で 1 機能分だけを出す。2 つ以上の機能の候補を 1 回の質問にまとめない。次の機能の候補は、今の機能を締めてから、次の機能の探索の後に出す。

アプリを操作する作業(データ初期化、探索、seed への attach、ジョブの起動、API の呼び出し、テストの実行)は 1 つずつ行い、サブエージェントに並列で任せない。テストデータとブラウザを共有するので、並列にすると偽の失敗や、別の作業の操作が混ざった観察になる。サブエージェントに任せてよいのは、ソースコードや参考資料を読むだけの調査。

## 表とレビュー用 CSV の更新

以下のときは、ユーザーへ次に報告する前に(ターンを終える前を含む)、頼まれていなくても、プロジェクトのルートでビューアをビルドする。同じターンに何度書き換えたときも、報告の前に 1 回でよい。

- `features/feature-map.json` か `.feature` を書き換えたとき
- 全体実行で `features/last-run.json` を書いた後

```bash
node <このスキルのディレクトリ>/viewer/build.mjs
```

出力は `features/viewer/` の、要件とシナリオの表(`index.html`)と、行ごとにコメント欄を持つレビュー用の CSV(`review.csv`)。エージェントがコミットするときは、書き換えた元のファイルとビューアの出力を同じコミットに入れる。ビルドが失敗したら、エラーの中身で下の「失敗と不整合の扱い」に振り分ける。エラーの読み方と、報告に添えることは [viewer/README.md](viewer/README.md) に従う。

## ユーザーが判断すること

### .feature の確定と変更

要件文(`Rule:`)とシナリオは、新規でも書き換えでも、候補(修正案)と疑問点を提示し、ユーザーの判断を得てから .feature に書く。**疑問点(要件文へのものを含む)が未回答のうちは確定しない。**

### 失敗と不整合の扱い

テストの失敗、実演中の食い違い、照合ツールの不整合は、次の 3 つに分けて扱う。

- テストコードの問題(ロケータ drift、アサーションの取り方、待ち方): .feature の意味は変わらないので、ユーザーに確認せずに直してよい
- .feature の誤り: アプリは意図どおり動いていて、シナリオの記述が古い・誤っているという仮説。停止し、変更前 / 変更後の句を示した修正案を提示する。承認されてから .feature とテストを直す
- アプリのバグ疑い: .feature は正しく、アプリの挙動がおかしいという仮説。停止して質問する。ユーザーがバグと確定したら、[conventions.md](references/conventions.md) の「既知バグ」の書き方で記録する

.feature の誤りとアプリのバグ疑いを提示するときは、シナリオ名、期待した挙動(該当する Then 句)、観測した挙動(snapshot、応答、ログの抜粋など)、どちらだと考えたかとその根拠を含める。迷ったら両方の仮説を書く。

照合ツールの不整合は、[conventions.md](references/conventions.md) の「不整合の種類」の種別ごとに次のように扱う:

- テストコードの問題として直し、照合ツールを再実行する: 孤立テスト、ID 不一致、原因がテスト側の不明 ID 参照、原因がテストファイル側の重複 ID
- エージェントが直し、照合ツールを再実行する: `feature-map の形式` のうち、JSON の書き方の誤り(末尾のカンマなど)。中身を変えない直しに限る
- .feature の誤りとして修正案を提示し、判断を待つ: 原因が .feature 側の重複 ID、ID 未付与、未生成の要件の扱い、原因が .feature 側の不明 ID 参照
- 修正案を示し、判断を待つ: そのほかの `feature-map の形式`、`feature-map に無い .feature`、`.feature の無い機能`、`slug の重なり`

不整合が残る間、feature-map の状態は `定義済み` のままにする。
