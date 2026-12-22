# バッチのテスト(batch)

画面を持たないバッチ処理(ジョブ)を、画面の機能と同じ仕様書で扱うときの読み替え。.feature、要件 ID、シナリオ ID、照合ツール、ビューア、evidence、ユーザーが判断すること(SKILL.md)は、画面の機能と同じ。[setup.md](setup.md)、[defining.md](defining.md)、[generating.md](generating.md)、[running.md](running.md) の手順のうち、ブラウザ、seed、playwright-cli、ロケータに関わる部分だけを、この文書で読み替える。

バッチのテストは、ジョブを本物の入口から起動して終わりを待ち、終了コード、DB、ファイル、ログに表れた結果で合否を判断する。ジョブの中の部品(ステップ、クラス)を直接呼ぶテストは扱わない。

## 対象にするジョブ

- 1 つのコマンドか、1 つの要求(ジョブ要求テーブルへの登録、ジョブ起動の API)で起動できるジョブを対象にする
- ジョブスケジューラの定義(いつ、どの順で動くか)は対象にしない。スケジューラが起動するジョブを、同じコマンドで直接起動して確かめる。テストの間にアプリの中のスケジューラがジョブを動かすときの止め方は、setup.md の「2. ユーザーへの質問」4 で決める
- 画面の機能と同じく、本物の DB とファイルの置き場所をつないだ、壊してよい検証環境で動かす

## 前提条件の読み替え

- バッチと API の機能だけを扱うときは、playwright-cli スキルと playwright-cli コマンドは要らない。SKILL.md の「前提条件」のうち、Node.js だけを確かめる
- DB を読むために、DB のドライバを 1 つだけ devDependencies に足してよい(PostgreSQL なら `pg`)。足す前にユーザーに伝える
- Playwright ワークスペースが無く、バッチと API の機能だけを扱うときは、ブラウザとサンプルを入れずに作る: `npm init playwright@latest -- --quiet --lang=ts --no-browsers --no-examples`

## setup の読み替え

### ユーザーへの質問に足すこと

setup.md の「2. ユーザーへの質問」に次を足して、まとめて聞く。答えは `features/feature-map.json` の `baseline_data` と、その機能の `includes`、`sources` に書く。

1. 起動の入口。ジョブごとの起動コマンド(シェル、`java -cp …`、`docker compose run …`、`kubectl …`)か、要求の登録先(テーブル、API)。常駐プロセスが要るか、要るなら誰が起動しておくか。入口が API なら、[api.md](api.md) の「ユーザーへの質問に足すこと」にある URL、認証の方式、すべての要求に要るヘッダも聞く
2. テストを実行する場所から、その入口に届くか。届かなければ、届く方法(同じホストで実行する、ランタイムを使えるようにする、コンテナの中のコマンドを呼べるようにする)をユーザーと決めてから進む。ジョブがコンテナやリモートの中で動くときは、テスト側の子プロセスを止めてもジョブが止まらないことがあるので、ジョブを止める手段も決める。コンテナの中のジョブで何を止めるかは、「テストコードの決まり」の、子プロセスを止める箇条のとおりに決める。決めた止め方は、探索の「途中で止めた後の起動」で確かめる。要求で起動してアプリの中で動くジョブには、止める手段が無いことがある。無ければ、無いことと、ジョブが終わらないときの対処(アプリの再起動など)を決める
3. 入力の置き場所(入力ファイルのパス、入力になるテーブル)と、出力先(出力ファイルのパス、更新されるテーブル)
4. 終了コードの決まり(正常、警告、業務エラー、異常の値)、ログの出力先、実行履歴のテーブルの有無。要求で起動するジョブでは、次も聞く
   - 起動の要求の応答(状態のコード、起動の ID が返るか)と、実行履歴の状態の値
   - ジョブが実行中かどうかが分かる場所(実行履歴の行、ジョブの一覧の実行中の表示など。2 つ以上あれば全部。待ち方は「テストコードの決まり」)と、実行履歴の行が出るタイミング(起動したとき、終わったとき)
   - 失敗で終わったときに、それぞれの場所に出る値
   - 自動の再試行(失敗の後に、ジョブの仕組みが自分でもう一度動かすこと。7 のやり直しとは別)があるか。あれば、その間隔と回数と、再試行がまだ残っているかが分かる場所
5. いちばん長いジョブの所要時間の見込み
6. 日付の引数と、ジョブが「今日」を読む場所(アプリの「今日」と同じ場所か、OS や DB の時計か)。アプリの「今日」の置き場所と進め方、タイムゾーン、アプリの中のスケジューラは、setup.md の「2. ユーザーへの質問」4 で聞く
7. やり直しの手段(同じ引数でもう一度起動できるか、途中から再開する指定があるか)

### config

バッチの機能は、ブラウザを使わない project で実行する。`setup` project と `storageState` は書かない。`baseURL` は、HTTP の要求で起動するジョブがあるときだけ書く。conventions.md の「既存プロジェクトでも無ければ追加する」5 つのうち、バッチだけのプロジェクトで足すのは json レポータ、.gitignore、.gitattributes の 3 つ。

```ts
import { defineConfig } from '@playwright/test';

// バッチの置き場所と、ベースラインの元(入力ファイルの原本など)の置き場所。テストのコードの中で、対象はここにだけ書く
process.env.E2E_BATCH_HOME ??= 'app';
process.env.E2E_BATCH_BASELINE ??= 'app-src';
// DB の接続先は環境変数 E2E_DATABASE_URL で受け取り、値を書かない

export default defineConfig({
  testDir: './tests',
  timeout: 30_000,
  expect: { timeout: 5_000 },
  fullyParallel: false,
  retries: 0,   // エージェントは増やさない
  workers: 1,   // エージェントは増やさない
  reporter: [
    ['list'],
    ['html', { open: 'never' }],
    ['json', { outputFile: 'test-results/results.json' }],  // 照合ツールが読む
  ],
  use: { trace: 'retain-on-failure' },
  projects: [
    {
      name: 'batch',  // ブラウザを使わない
      // バッチの上限。探索で測った最長の所要時間をユーザーに示して決めた値。テストの中では上書きしない
      timeout: 60_000,
      expect: { timeout: 15_000 },
    },
  ],
});
```

- バッチの上限は、batch project の `timeout`(1 テストの上限)と `expect.timeout`(`expect.poll` の上限)にだけ書く。値は、探索で測った最長の所要時間をユーザーに示して決める。[test-code-rules.md](test-code-rules.md) の「タイムアウトは config の値を使う」は、そのまま守る
- HTTP の要求で起動するジョブがあるときは、batch project の `use` に `baseURL` と `extraHTTPHeaders`(ヘッダで送る資格情報と、すべての要求に要るヘッダ)を書く。書き方は [api.md](api.md) の「config」と同じで、`baseURL` にはスキームとホストとポートだけを書く。URL を渡す環境変数は作らない。config の外のスクリプトでの URL の書き方は、下の「データ初期化」にある
- 画面の機能と同じプロジェクトに置くときは、batch project の `testMatch` にバッチの機能のディレクトリ(`tests/e2e/<機能スラッグ>/`)を書き、画面の project の `testIgnore` に同じものを書く
- API の機能と同じプロジェクトに置くときも、batch project と api project の `testMatch` に、それぞれの機能のディレクトリを書く。書かないと、どのテストも両方の project で走る

### データ初期化

`e2e:reset-data` は、DB だけでなく、ジョブが読み書きするファイルの置き場所もベースライン状態に戻す。

- 入力ファイルを、ベースラインの中身に戻す(ジョブが名前を変えたり消したりするため)
- 出力ファイルの置き場所を空にする(前の出力が残っていると、やり直しのジョブが失敗することがある)
- 実行履歴のテーブルは消さない。ただし、実行履歴が業務の DB と同じ場所にあり、DB を丸ごとベースラインに戻すとき(テンプレートから作り直す、など)は、一緒に戻ってよい。そのときは、テストの `afterEach` で、戻す前に実行履歴の行を添付して残す。添付の順は「テストコードの決まり」に書いてある
- 初期化スクリプトを作るときは `scripts/e2e-reset-data.mjs` に置き、`npm run e2e:reset-data` から呼ぶ。バッチの置き場所と DB の接続先は、config と同じ環境変数から読む。config の外で動くスクリプト(初期化、ベースラインを作るスクリプト)には、置き場所の既定値と、必要ならアプリの URL を、config と同じ値でもう一度書く。値を変えるときは、書いた箇所を全部直す
- ベースラインのデータが「今日」から作られるとき(今日から 90 日前までの予約、など)は、そのことを `baseline_data` に書く。日付の入った期待値を、テストに固定で書けなくなるため

### seed は作らない

`tests/fixtures.ts`、`tests/seed.spec.ts`、`tests/auth.setup.ts` は、バッチだけのプロジェクトでは作らない。setup.md の「7. 動作確認」の代わりに、`npm run e2e:reset-data` の後でジョブを 1 つ手で起動し、終了コードとログが読めることと、DB に接続して件数が読めることを確かめる。

## defining の読み替え

### 全体調査は、ジョブの一覧から始める

defining.md の「1. 初回のみ: 全体調査と機能マップ」の、seed に attach して一巡する部分は、ジョブの一覧(起動スクリプト、ジョブの定義、参考資料)を読むことに読み替える。機能の案は、1 ジョブを 1 機能にする。いつも続けて動かすジョブをまとめるかどうかは、確認したいことに書いてユーザーに聞く。ジョブが多くて候補が長くなるときは、まとまり(メニューの大きな項目、ジョブの名前の先頭の語)ごとに 1 つの候補にまとめてよい。まとめた候補の `sources` には、中のジョブの名前を並べる。

### 探索は、ジョブを手で起動して観察する

seed への attach の代わりに、ベースライン状態からジョブを実際に起動する。起動するたびに、次の 5 つを記録する。シナリオ候補の Then には、ここで観測した値だけを書く。

1. 終了コード(要求で起動するジョブでは、起動の要求の応答)
2. ログ(標準出力、標準エラー、ログファイル)の件数とエラーの行
3. 業務テーブルの変化(件数と、変わった行)
4. 実行履歴のテーブルにある、そのジョブの状態(テーブルがあれば。状態の値が 2 つあれば両方)。あわせて、次も記録する
   - 要求で起動するジョブでは、動いている間にも状態を読み、実行中がどこで分かるかを記録する。実行履歴の行が起動したときに出るか、終わった後に出るか、ほかの場所に実行中の表示があるかを見る。2 つ以上あれば全部を記録する(待ち方は「テストコードの決まり」)
   - 終わりを示す場所ごとに、成功で終わったときの値と、失敗で終わったときの値を記録する。失敗で値の変わらない場所は、変わらないことを記録する。自動の再試行があれば、再試行が全部終わった後の値を記録する。再試行がまだ残っているかが分かる場所も、終わりを示す場所に含める
   - 再試行が config の上限の中で終わらないとき(時間を置いて動く、回数が多い)は、再試行を止める手段を setup で決め、ベースラインで止めて、そのことを `baseline_data` に書く。止めたときは、1 回目の失敗の値を、失敗で終わったときの値として記録する。止められないときは疑問点にする
   - 失敗で終わる場面を探索で作れないときと、失敗で値の変わる場所が 1 つも無いときは、失敗の値をソースか参考資料で確かめて疑問点にする
   - 速く終わって動いている間を読めないときは、ジョブごとに読めなかったことを記録し、次の順に試す
     1. 探索の中だけ対象の行を増やしてジョブを遅くし、動いている間を読む
     2. 遅くできないか、遅くしても読めないときは、同じ仕組みで動く別のジョブで動いている間を読めていれば、その観察を根拠に、実行中がどこで分かるかを記録する。同じ仕組みとは、同じ入口(同じ API、同じコマンド)で起動し、同じ記録(実行履歴など)に行を残すこと。根拠にしたジョブの名前と、同じ仕組みだと判断した理由を、そのジョブの記録に書く
     3. どちらもできないときは、実行中の表示がある場所をソースか参考資料で確かめて疑問点にする
5. 入力ファイルと出力ファイルの置き場所の変化(増えたファイル、名前の変わったファイル、消えたファイル)

変わった行が多いときは、件数、境目の行、最小と最大の値で記録してよい。

常駐プロセスやアプリの中で動くジョブのログには、ほかの処理のログが混ざる。起動の前にログの長さを控え、その後ろだけを読み、ジョブの名前を含む行で確かめる。ログに出るジョブの名前は、起動に使う名前と違うことがあり、2 つ以上の形で出ることもある(`job_a` と `JobA` など)。探索で、そのジョブの行だけに出る形を確かめ、その全部を使う(どれかを含む行を読む)。長さは、ログファイルなら大きさ、コンテナのログなら `docker logs <コンテナの名前>` の行数(標準出力と標準エラーごと)で控える。長さで区切れないとき(ログが切り替わって古い行が消える設定のときなど)だけ、起動の前の時刻から `docker logs --since <時刻> <コンテナの名前>` で読む。この時刻は時計の時刻で、業務の日付ではない。テストを実行する場所と docker の動く機械とで時計がずれていると、行を読み落とす。

日付の入った結果は、どの日付と一致するかも記録する(アプリの「今日」、そこから決まる別の日付、OS や DB の時計)。1 つのジョブの中でも、結果ごとに違う日付を使うことがある。

所要時間も測って記録する(config の上限を決めるため)。

1 つの機能につき、少なくとも次の起動を試す。試せなかったものは疑問点にする。

- 正しい入力
- 入力が 0 件(空のファイル、対象の行が無い)
- 入力が無い(ファイルが無い)
- 形式の誤った入力(桁、文字の種類、必須の欠け)
- やり直し(同じ入力、同じ引数で、もう一度起動する)
- 途中で失敗した後の再開(再開の手段があるとき)
- 途中で止めた後の起動(`afterEach` が止めることのあるジョブ。ホストの子プロセスも、コンテナの中のジョブも対象)。次のように試す
  - 決めた止め方でジョブを途中で止め、止める合図からプロセスが無くなるまでの秒数を記録する。この秒数も、config の上限を決めるときに所要時間と一緒に示す
  - その後に `npm run e2e:reset-data` をして、すぐに同じジョブを起動し、止めなかったときと同じように動くこと(同じ行が変わること)を確かめる。止めた跡(実行中の表示、ロック)がアプリの中や DB の外に残ると、初期化の後の起動が何もせずに終わることがあるため。結果が違えば(何もせずに終わったときも)、ほかの止め方を試す。どの止め方でも違うときは疑問点にする
  - 速く終わって途中で止められないときは、動いている間を読むときと同じく、探索の中だけ対象の行を増やして遅くする。それでも止められないときは疑問点にする
  - コンテナの中のジョブは、起動の直後(中のジョブが始まる前)に止める形も 1 回試す。止めた後、探索で測ったいちばん長い所要時間が過ぎるまで、コンテナの中のプロセスの一覧にそのジョブ(番号を書く sh も含む)が出ないことと、データが変わらないことを見る。出たときは疑問点にする
- 日付の引数の、範囲の内と外(日付の引数があるとき)

入力がテーブルのジョブでは、「入力が 0 件」を対象の行が 0 件に、「形式の誤った入力」をジョブの入力チェックに引っかかる値の行に読み替える。対象の行の状態ごとにも起動する(期日の前、当日、後、処理済み)。日付の引数が無く、ジョブが自分で「今日」を読むときは、境目の前と後の行で範囲を確かめる。

期限が日付だけでなく時刻まで持つかどうかは、カラムの型でなく、探索で値を見て決める(時刻を数値や文字列で持つアプリもあるため)。時刻まで持つときは、期日の当日の行の代わりに、ジョブが動く時刻が境目の時刻より前になる行と、後になる行の 2 行を作る。この 2 行は、上の段落の「境目の前と後の行」にあたる。

- 境目は、ジョブが現在時刻と比べる時刻で、期限そのものか、期限に決まった長さ(日数に限らず、時間や分も)を足し引きした時刻になる。どちらなのかは探索で確かめる
- 2 行の境目の時刻は、起動の時刻から、ジョブの所要時間と時計のずれより十分に離して作る(例: 1 時間前と 1 時間後)
- 2 行の境目の時刻は、アプリが日付を決めるタイムゾーンで、起動の日と同じ日にする。日付の変わり目の近くで起動すると、1 時間後が次の日になるため。起動は、日付の変わり目から 2 行の幅より離れた時刻に行う
- 現在時刻の読み方は、「テストコードの決まり」の「今日」の箇条にある
- 時刻まで持つときの表の「期日の前」と「後」の行は、境目から 1 日以上離れた行にする(境目の前と後の 2 行とは別に作る)
- 境目とちょうど同じ時刻の行は作らない。ジョブが時計を読む時刻が決まらず、結果も決まらないため。表には「しない」とその理由を書く
- 時計を任意の時刻に設定できるときの作り方と、「ちょうど」を確かめてよい場合は、[time.md](time.md) の「3. シナリオの書き方」にある

当てはまらない起動は、理由を記録して飛ばす。対象の行の状態ごとの起動は、下の表のように、状態ごとに 1 行で記録する。

| 対象の行の状態 | 起動したか(しないなら理由) |
|---|---|
| 期日の前 | した |
| 当日 | した |
| 後 | した |
| 処理済み | した |

期限が時刻まで持つときに、上の表の「当日」の行の代わりにする行の例:

| 対象の行の状態 | 起動したか(しないなら理由) |
|---|---|
| ジョブが動く時刻が、境目の時刻の前 | した |
| ジョブが動く時刻が、境目の時刻の後 | した |
| ジョブが動く時刻が、境目の時刻ちょうど | しない(ジョブが時計を読む時刻が決まらず、結果も決まらないため) |

当てはまらない状態は、「しない」と、当てはまらない理由を書く。行を作る手段が無くて起動できないときは、「しない」とその理由を書き、試せなかったものとして疑問点にもする。

終了コード、ログ、実行履歴、データが互いに食い違うとき(ログはエラーなのに終了コードが 0、など)は、どれが正しいかを決めずに疑問点にする。食い違った項目は Then に書かない。ユーザーがバグと確定したら、conventions.md の「既知バグ」で記録する。

### シナリオの書き方

- Given に、入力ファイルの中身、テーブルの状態、日付を書く。アプリの「今日」を決められて、前の日付に設定し直しても壊れないとき([time.md](time.md) の「3. シナリオの書き方」)は、Given で決め(「アプリの日付が 2026-01-15 である」)、日付を固定で書く。そうでないときだけ、「今日」に依存する日付を「前日」「当日」のように今日からの相対で書く。期限が時刻まで持つときは、Given の期限を「当日」と書かず、現在時刻より前か後かと、その幅で書く
- When には、ジョブの起動を 1 つだけ書く。何日もまたぐ流れの When は、[time.md](time.md) の「3. シナリオの書き方」に従う。起動の入口(スクリプトの名前、要求の登録先)が分かるように書く
- Then と検証の And に、終了コード、テーブル、ファイル、ログの観測できる結果を 1 つずつ書く。終了コードだけ、またはログだけのシナリオにせず、データ(テーブルかファイル)の結果を 1 つ以上入れる
- 要求で起動するジョブでは、終了コードの代わりに、起動の要求の結果(状態のコード、要求の状態)と、その起動の実行履歴の行の状態を、それぞれ Then に書く。実行履歴が状態を 2 つ持つとき(成否と、何をしたかを表す終了の値)は、両方を観察して書く
- 実行の記録が 2 か所以上にあるとき(アプリの実行履歴と、アプリが使うジョブの仕組みの記録など)は、起動が受け付けられたシナリオの全部で、記録ごとに、その起動の行の状態を Then に書く。断られた起動と、Given の中の起動は除く。アプリの実行履歴は上の箇条のとおりに書く。ジョブの仕組みの記録は 1 句だけ書き、状態を 2 つ持つときは終了の値を書く(成否はアプリの実行履歴の句で分かるため)
- 実行の記録が 2 か所以上にあるときは、その起動の行を記録ごとにたどる。登録や起動で返った ID でたどれない記録では、起動の前にそのジョブの最大の ID を控え、それより後の、そのジョブの行を読む。ジョブの名前が記録ごとに違うときは、探索で確かめた名前で絞る。2 つの記録を時刻で結び付けない
- 前の準備としてジョブを起動する場合(やり直し、再開)は、その起動を Given に書く
- Given の中で When と同じジョブを起動するシナリオでは、Given の起動が終わってから、記録ごとの ID とログの長さを控え直す。終わったと判断するのは、控えた ID より後に Given の起動の行が出て、終わりを示す場所の全部が終わりを示したとき。終わりの読み方と待ち方は、「テストコードの決まり」の、要求で起動してアプリの中で動くジョブの箇条と同じ。コマンドで起動するジョブは、「テストコードの決まり」の、ジョブの起動の箇条のとおりに子プロセスの終わりを待ち、その後に記録の値を同じ読み方で確かめる。待ちが終わったら、Given の起動の終わりの値が Given の期待する値(成功など)かを確かめ、違えばそこでテストを失敗にする。When の起動の行とログは、控え直した位置より後だけを読む。`afterEach` では、Given の前に控えた ID より後に、そのジョブの行が受け付けた起動の数(Given と When。応答が無かった起動も数える)だけ出て、どれも終わるまで待つ
- ベースラインのデータが「今日」から作られていて、件数やファイル名が実行した日で変わるときは、Then を、ジョブの前の値と今日からの相対で書く(「ジョブの前に数えた、搭乗日が前月 1 日より前の行の数だけ、ファイルに行がある」「当月の年月 6 桁で始まる名前のファイルがある」)
- Scenario Outline 以外の句に `<…>` を書かない(Examples の引数に見えるため)

```gherkin
Rule: REQ-001 WHEN 更新ファイルを置いてフライト情報更新ジョブを起動した, the 予約バッチ SHALL 更新ファイルの全行をフライト情報テーブルに登録する

  @REQ-001-1
  Scenario: REQ-001-1 正しい更新ファイルの全行が登録される
    Given 3 行の正しい更新ファイルが inputFile/FlightUpdate.csv にある
    When フライト情報更新ジョブ(scripts/JBBA01001.sh)を起動する
    Then ジョブが終了コード 0 で終わる
    And フライト情報テーブルに、更新ファイルと同じ 3 行が増えている
    And ログに「フライト情報登録件数:3件」と出る
    And 更新ファイルの名前が FlightUpdate_finish.csv に変わっている
```

### feature-map

バッチの機能には `"entry": "batch"` を書く(書かない機能は画面の機能)。照合ツールは値が `batch` か `api` かだけを確かめ、集計には使わない。エージェントが、どの読み替えを使うかを決めるために読む。`summary`、`includes`、`excludes` は、画面と操作の言葉の代わりに、ジョブの名前、入力、出力の言葉で書く。

## generating の読み替え

playwright-cli の実演の代わりに、探索と同じようにジョブを実際に起動して観測した値を使う。観測していない終了コード、文言、件数、ファイル名をテストに書かない。「シナリオ 1 件の手順」は次のとおり。

1. `npm run e2e:reset-data` でベースライン状態にする
2. Given のとおりに入力を置き、When のジョブを手で起動して、Then の各句の値を観測する(探索で同じ起動を済ませていれば、その記録を使う)
3. テストファイルを `tests/e2e/<機能スラッグ>/<シナリオ ID>-<シナリオスラッグ>.spec.ts` に書き出す
4. 書き出したテストを単体で実行し、green を確かめる。続けて、実行の後にベースライン状態へ戻っていること(テストが足した行、置いたファイルが残っていないこと)を確かめる。ジョブが読み書きするテーブルの件数と中身のハッシュ(`SELECT count(*), md5(string_agg(t::text, ',' ORDER BY <主キー>)) FROM <テーブル> t`)と、入力ファイルと出力の置き場所の一覧を、`npm run e2e:reset-data` の直後の値と比べる

### テストコードの決まり

[test-code-rules.md](test-code-rules.md) の「1. テストは 1 ファイルで完結させる」と「4. 実行とデータ」は、そのまま守る。「2. 待機とタイムアウト」と「3. ロケータ」は、次で読み替える。ヘッダ、句のコメント、test の名前と tag は conventions.md の「テストファイル」と同じ。

- `test` と `expect` は `@playwright/test` から直接 import する(seed fixture は無い)。`page` は受け取らない
- HTTP の要求で起動するジョブでは、`request` を受け取り、起動の要求も準備の要求も `request` で送る。Node の `fetch` や HTTP のライブラリは使わない。`request` の要求と応答は、ヘッダと本文ごと trace に残るため。パスの書き方、断られる要求の扱い、trace に認証のヘッダが残ることは、[api.md](api.md) の「テストコードの決まり」と同じ
- ジョブの起動は、`node:child_process` の `spawn` に `detached: true` を付けて行い、`once(job, 'close')` で終わりを待つ。`spawnSync` と `execSync` は使わない(待っている間、Playwright の timeout が効かない)。Windows では `detached: true` を付けない。Windows の `detached: true` はプロセスのグループを作らず、子プロセスに新しいコンソールを持たせる。そのため cmd.exe から起動したジョブでは、標準出力と標準エラーを読めなくなる。Windows で子プロセスごと止めるのは、下の、起動した子プロセスを止める箇条の `taskkill` の `/T`
- Windows では `bash` が PATH に無いことが多く、`spawn('bash', …)` は `ENOENT` で失敗する。`.bat` と `.cmd` のジョブは `spawn('cmd.exe', ['/d', '/s', '/c', 'scripts\\job.bat'], …)` で起動する。シェルスクリプトのジョブは、Git for Windows の bash を絶対パスで起動する
- 起動した子プロセスは、ファイルの先頭の変数に入れる。`afterEach` の最初で、まだ動いていれば子プロセスごと止めてから、データを消す。テストが timeout で終わってもジョブは止まらず、後片づけの後に DB とファイルを書き換えるため。コンテナの中で動くジョブは、子プロセスを止めても中で動き続けることがある。そこで続けて、中のそのジョブのプロセスも、setup で決めた手段(「ユーザーへの質問に足すこと」2)で止める
  - 止め方は OS で分ける。Linux と macOS では、`process.kill(-job.pid!, 'SIGKILL')` でプロセスのグループに合図を送る
  - Windows には、プロセスのグループに合図を送る仕組みが無い。`process.kill(-job.pid!, …)` は例外 `ESRCH` になり、`afterEach` の後片づけも止まる。代わりに `spawn('taskkill', ['/pid', String(job.pid), '/T', '/F'])` を起動し、`once(…, 'close')` で終わりを待つ
  - `/T` を外した `taskkill` と `job.kill()` は、`shell: true` や `.bat` のように間に cmd.exe が入るジョブでは cmd.exe だけを止める。ジョブは動き続ける
  - 止める相手は、探索でコンテナの中のプロセスの一覧(見方は「running の読み替え」)を見て、そのジョブだけに当てはまり、ほかのプロセスには当てはまらない目印(コマンドの行の全体、起動したときに控えた中の番号など)で決める。中の番号で止めるときの、起動の前と `afterEach` の手順は、下の「起動したときに中の番号を控えるなら」の箇条にある
  - 探索では、動いている間の一覧を親の番号つきで見て、ジョブが子のプロセスを作るかどうかも控える。作るときは、子も止める相手に入れ、子も無くなるまで待つ
  - 止めたら、コンテナの中にそのプロセスが無くなるまで `expect.poll` で待ってから、データを消す。止める命令と一覧の読み出しも、`spawn` と `once(…, 'close')` で呼ぶ
- 起動したときに中の番号を控えるなら、次のようにする
  - 起動の前に、前の起動の番号のファイルを消す。`['exec', process.env.E2E_BATCH_CONTAINER!, 'rm', '-f', '/tmp/e2e-job.pid']` を、ほかの命令と同じく `spawn` と `once(…, 'close')` で呼び、終了コードが 0 であることを確かめる。ジョブを別の利用者で起動するとき(`exec` に `-u` を付けるとき)は、消す命令にも同じ `-u` を付ける
  - 起動の引数は `['exec', process.env.E2E_BATCH_CONTAINER!, 'sh', '-c', 'echo $$ > /tmp/e2e-job.pid && exec <コマンド>']` のようにする。`exec` によって、控えた番号がジョブの番号になる。`&&` によって、番号を書けないときはジョブを始めない
  - 止めるときは、ホストの子が止まった後に番号のファイルを読み、その番号と、ジョブが作った子のプロセスに合図を送る
  - ファイルが無いのは、中のジョブがまだ始まっていないとき。ホストの子を起動の直後に止めると、そのまま始まらないこともある。そのときは、中のプロセスの一覧を、ジョブのコマンドの行の全体と、番号を書く sh の行(`echo $$ > /tmp/e2e-job.pid` を含む行)の両方で探し、どちらかがあれば止めて、無くなるまで待つ。sh が番号を書いて `exec` するまでは、一覧に出るのは sh の行のため
  - コマンドの行で探すのは、同じコマンドの行のプロセスがほかに無いことを探索で確かめたときだけにする。確かめられないときは疑問点にする
- 要求を登録して別のプロセスが実行するジョブは、`expect.poll` で DB の状態(要求の状態、実行履歴の状態)を問い合わせて終わりを待つ。待つ時間を数字で書かない(`setTimeout`、`sleep`)。終わりの読み方は次の箇条と同じ。終わりを示す場所が 2 つ以上あるとき(要求の状態と実行履歴の状態など)は、全部が終わりを示すまで待ってから、業務テーブルやファイルを読む
- 要求で起動してアプリの中で動くジョブには、止める子プロセスが無い。`afterEach` の最初で、そのテストが起動したジョブが終わるまで `expect.poll` で待つ
  - 起動の要求を送る前に、送ったことをファイルの先頭の変数に控える。`afterEach` は、送った要求があれば、応答が無くても待つ(要求が上限で切れても、アプリはジョブを続けることがあるため)。応答が起動を断ったことを示したテストだけは待たない
  - 待つ対象は、実行中か終わったかが分かる場所として探索で確かめた場所(実行履歴の行の状態、ジョブの一覧の実行中の表示、要求の状態など)にする。終わりを示す場所が 2 つ以上あるときは、全部が終わりを示すまで待つ。どれが後に変わるかはアプリによって違うので、1 つの場所だけで判断しない
  - 終わりは、探索で控えた、場所ごとの成功の値か失敗の値で読む。失敗で終わっても値の変わらない場所(ファイルの欄が空のまま、など)は、ほかの場所が失敗の値を示したら、終わったと読む
  - テストの本文の Then は、期待する終わりの値を待つ。`afterEach` と、Given の中の起動の待ちは、成功と失敗のどちらの終わりでも待ちを終える。テストの本文で業務テーブルやファイルを読むのも、待ちの後にする
- 実行履歴で待つときは、起動の前に控えた ID より後の、そのジョブの行だけを見て、その行が出て終わりの値(読み方は、要求で起動してアプリの中で動くジョブの箇条)になるまで待つ。ジョブが終わった後にしか実行履歴に行が出ないアプリもあり、そこでは実行中の行の数を数えても、ジョブが動いている間も 0 のままなので、すぐに通ってしまう。前の実行の跡で実行中のまま残った行も、ID とジョブの名前で絞らないと、待ちが切れる原因になる。Given の中で同じジョブを起動するシナリオの控え直しと待ち方は、「シナリオの書き方」の、Given の中で When と同じジョブを起動する箇条に従う
- `afterEach` の待ちが切れると、ジョブは動いたままになり、その後の後片づけも走らないので、次のテストは汚れた DB で走る。待ちが切れたテストがあれば、その後のテストの失敗より先に、これを直す
- タイムアウトは config の batch project の値を使う。`test.setTimeout()`、`{ timeout: ... }`、`spawn` の `timeout` で上書きしない。timeout が出たら、値を伸ばす前に、添付したログと実行履歴でジョブが何をしていたかを確かめる
- 標準出力と標準エラーを集め、終了コードと一緒に `testInfo.attach` で添付する。Then で確かめたテーブルの行と出力ファイルも添付する。添付は HTML レポートに入り、証跡になる
- 常駐プロセスやアプリの中で動くジョブのログは、探索と同じく、起動の前に控えた長さ(長さで区切れないときは時刻)より後ろだけを読み、探索で確かめたジョブの名前の形のどれかを含む行で確かめて添付する。時刻で区切るときの時刻は時計の時刻で、業務の日付ではないので、`new Date()` で控えてよい(下の「今日」の決まりの対象外)。コンテナのログを読むときは、コンテナの名前を `process.env.E2E_BATCH_CONTAINER` から読む
- DB は、Then が言う行とカラムだけを SELECT で読む。日付は文字列に直して読む(`to_char(…, 'YYYYMMDD')`)。件数は数値に直して読む(`count(*)::int`)。ドライバの型変換とタイムゾーンで値が変わらないようにするため
- 「変わっていない」を確かめるときは、ジョブの前に同じ SELECT で値を取り、後の値と比べる。時計を進めた後の「変わっていない」をいつ読むかは、[time.md](time.md) の「4. 進めた後」に従う
- テストの中で「今日」が要るときは、アプリが「今日」を持つ場所(業務日付のテーブルなど)があれば、そこから読む。無ければ DB から読む(`current_date`)。テストの中で `new Date()` から日付を作らない。ジョブが現在時刻と比べる時刻(期限など)を作るために「今」の時刻が要るときも、ジョブが読む時計と同じところから読み(DB の時計なら `now()`)、`new Date()` から作らない。テストが時計を進めたときは、この箇条の代わりに、[time.md](time.md) の「4. 進めた後」の「今日」の箇条に従う
- 実行履歴の「最後の実行」を読んでよいのは、`workers: 1` のときだけ。要求を登録するジョブでは、登録で返った ID でたどる。起動の応答が ID を返さないときは、起動の前にそのジョブの実行履歴の最大の ID を控え、それより大きく、同じジョブの名前の行を待つ。アプリの中のスケジューラが、ほかのジョブの行を足すことがあるため。Given の中で同じジョブを起動するシナリオは、「シナリオの書き方」の、Given の中で When と同じジョブを起動する箇条のとおりに控え直す
- シナリオ固有の入力ファイルは、テストの中に文字列で書き、`beforeEach` かテストの最初で置く。`afterEach` で、テストが足した行を消し、入力ファイルと出力ファイルの置き場所をベースライン状態に戻す
- Given の準備の要求(アプリの日付を決める、など)も、テストの本文の Given の句の下で送ってよい。戻すのは `afterEach` で、DB を丸ごと戻すときは、その初期化で戻る
- ジョブがベースラインの行を消したり書き換えたりするときは、`beforeEach` でその行を控え(同じ接続の一時テーブルに `CREATE TEMP TABLE … AS SELECT *`)、`afterEach` で戻す。この控えには、Then が言うカラムだけでなく全部のカラムを取る
- ジョブが書き換えるテーブルが多く、控える行を決めきれないときは、`npm run e2e:reset-data` が速ければ(目安は数秒)、`afterEach` で呼んで DB を丸ごと戻してよい。呼ぶときは `spawn('npm run e2e:reset-data', { shell: true, stdio: 'inherit' })` と `once(…, 'close')` を使い、`spawnSync` と `execSync` は使わない。`shell: true` は、Windows で `npm` が `npm.cmd` になるため。戻す前に、テストの DB の接続を閉じる
- `afterEach` で DB を丸ごと戻すときは、そのテストが起動したジョブが終わるまで待つ、そのジョブの実行履歴の行を添付する、初期化する、の順にする。時計を進めたテストは、[time.md](time.md) の「5. 戻し方」の順にする。丸ごと戻すと実行履歴の行も消えるので、失敗の診断で読めるように添付で残す。添付をテストの本文でなく `afterEach` でするのは、本文の途中で落ちても残すため
- 探索で、ジョブが触らないと確かめた置き場所(入力ファイル、出力の置き場所)は、`afterEach` で戻さなくてよい
- 添付するテーブルの行や出力ファイルが大きいとき(目安は 1 MB を超えるとき)は、件数と先頭の数行だけを添付する
- ジョブが「今日」を、アプリが持つ日付でなく、OS、実行環境、DB の時計から読むときは、[setup.md](setup.md) の「2. ユーザーへの質問」4 のタイムゾーンがそろっていることを setup で確かめる。そろわないときは、ジョブが使うタイムゾーンを確かめる。どのタイムゾーンでも、実際の時刻(壁時計)で日付の変わり目をまたぐ時刻には実行しない。テストが時計を進めて日付をまたぐのは、この決まりの対象外で、[time.md](time.md) の「3. シナリオの書き方」に従う
- バッチの置き場所は `process.env.E2E_BATCH_HOME`、DB の接続先は `process.env.E2E_DATABASE_URL` から読む。パスと接続先をテストに直接書かない。テストのコードの中で、HTTP の要求で起動するジョブの URL は config の `baseURL` にだけ書き、テストにはパスだけを書く。その project の `baseURL` とホストかポートが違う 2 つ目の入口は、[time.md](time.md) の「3. シナリオの書き方」に従う。コンテナの中のジョブを起動するときは、コンテナの名前を `process.env.E2E_BATCH_CONTAINER` から読み(既定値は config に書く)、`spawn('docker', ['exec', process.env.E2E_BATCH_CONTAINER!, …], { detached: true })` のように起動する。止め方は、子プロセスを止める箇条に従う

### 例

コマンドで起動して終わるジョブ:

```ts
// feature: features/flight-update.feature
// scenario: REQ-001-1 正しい更新ファイルの全行が登録される
// 引用元: docs/batch-jobs.md > 同期ジョブの実行
import { test, expect } from '@playwright/test';
import { spawn, type ChildProcessWithoutNullStreams } from 'node:child_process';
import { once } from 'node:events';
import { copyFileSync, existsSync, rmSync, writeFileSync } from 'node:fs';
import { Client } from 'pg';

let job: ChildProcessWithoutNullStreams | undefined;
const home = process.env.E2E_BATCH_HOME!;
const input = `${home}/inputFile/FlightUpdate.csv`;
const finished = `${home}/inputFile/FlightUpdate_finish.csv`;
let db: Client;

test.beforeEach(async () => {
  db = new Client({ connectionString: process.env.E2E_DATABASE_URL });
  await db.connect();
  rmSync(finished, { force: true });
});

test.afterEach(async () => {
  if (job && job.exitCode === null && job.signalCode === null) {
    const closed = once(job, 'close');
    if (process.platform === 'win32') {  // timeout で残ったジョブを、子プロセスごと止める
      await once(spawn('taskkill', ['/pid', String(job.pid), '/T', '/F']), 'close');
    } else {
      process.kill(-job.pid!, 'SIGKILL');
    }
    await closed;
  }
  await db.query("DELETE FROM flight WHERE departure_date >= DATE '2114-01-01'");
  await db.end();
  rmSync(finished, { force: true });
  copyFileSync(`${process.env.E2E_BATCH_BASELINE}/inputFile/FlightUpdate.csv`, input);
});

test('REQ-001-1 正しい更新ファイルの全行が登録される', { tag: '@REQ-001-1' }, async ({}, testInfo) => {
  // Given: 3 行の正しい更新ファイルが inputFile/FlightUpdate.csv にある
  writeFileSync(
    input,
    '"21150401","NTT001","N","OW","10"\n"21150401","NTT001","N","RD1","20"\n"21150402","NTT001","N","ED","30"\n',
  );
  // When: フライト情報更新ジョブ(scripts/JBBA01001.sh)を起動する
  job =
    process.platform === 'win32'
      ? spawn('C:\\Program Files\\Git\\bin\\bash.exe', ['scripts/JBBA01001.sh'], { cwd: home })
      : spawn('bash', ['scripts/JBBA01001.sh'], { cwd: home, detached: true });
  let log = '';
  job.stdout.on('data', (d) => (log += d));
  job.stderr.on('data', (d) => (log += d));
  const [exitCode] = await once(job, 'close');
  await testInfo.attach('job-log', { body: log, contentType: 'text/plain' });
  // Then: ジョブが終了コード 0 で終わる
  expect(exitCode).toBe(0);
  // And: フライト情報テーブルに、更新ファイルと同じ 3 行が増えている
  const { rows } = await db.query(
    "SELECT to_char(departure_date, 'YYYYMMDD') AS departure_date, flight_name, boarding_class_cd, fare_type_cd, vacant_num FROM flight WHERE departure_date >= DATE '2114-01-01' ORDER BY departure_date, fare_type_cd",
  );
  await testInfo.attach('flight-rows', { body: JSON.stringify(rows, null, 2), contentType: 'application/json' });
  expect(rows).toEqual([
    { departure_date: '21150401', flight_name: 'NTT001', boarding_class_cd: 'N', fare_type_cd: 'OW', vacant_num: 10 },
    { departure_date: '21150401', flight_name: 'NTT001', boarding_class_cd: 'N', fare_type_cd: 'RD1', vacant_num: 20 },
    { departure_date: '21150402', flight_name: 'NTT001', boarding_class_cd: 'N', fare_type_cd: 'ED', vacant_num: 30 },
  ]);
  // And: ログに「フライト情報登録件数:3件」と出る
  expect(log).toContain('フライト情報登録件数:3件');
  // And: 更新ファイルの名前が FlightUpdate_finish.csv に変わっている
  expect(existsSync(finished)).toBe(true);
  expect(existsSync(input)).toBe(false);
});
```

要求を登録して、常駐プロセスが実行するジョブ(起動と待ちの部分):

```ts
  // When: ジョブ要求テーブルに、開始日が前日、終了日が当日の JBBB01001 の要求を登録する
  const request = await db.query(
    "INSERT INTO batch_job_request (job_name, job_parameter, polling_status, create_date) VALUES ('JBBB01001', $1, 'INIT', current_timestamp) RETURNING job_seq_id",
    [`firstDateStr=${yesterday} lastDateStr=${today}`],
  );
  const jobSeqId = request.rows[0].job_seq_id;
  // Then: 要求の状態が EXECUTED になる
  await expect
    .poll(async () => (await db.query('SELECT polling_status FROM batch_job_request WHERE job_seq_id = $1', [jobSeqId])).rows[0].polling_status)
    .toBe('EXECUTED');
  // And: 実行履歴テーブルの、その要求のジョブの状態が COMPLETED になる
  await expect
    .poll(
      async () =>
        (
          await db.query(
            'SELECT e.status FROM batch_job_request r JOIN batch_job_execution e ON e.job_execution_id = r.job_execution_id WHERE r.job_seq_id = $1',
            [jobSeqId],
          )
        ).rows[0]?.status,
    )
    .toBe('COMPLETED');
```

HTTP の要求で起動し、アプリの中で動くジョブ。起動の応答が ID を返さず、ジョブを止める手段も無いので、起動の前に実行履歴の最大の番号を控え、それより後のこのジョブの行で待つ。`afterEach` で DB を丸ごと戻す:

```ts
// feature: features/coupon-expiry.feature
// scenario: REQ-003-1 有効期限がアプリの日付より前のクーポンが使えなくなる
import { test, expect } from '@playwright/test';
import { spawn } from 'node:child_process';
import { once } from 'node:events';
import { Client } from 'pg';

let db: Client;
let lastRunNo = 0;
let jobRequested = false;
// このジョブの実行履歴のうち、起動の前に控えた番号より後の行
const runsOfThisTest =
  "SELECT run_no, run_state, run_result FROM job_runs WHERE job_code = 'expire-coupons' AND run_no > $1 ORDER BY run_no";

test.beforeEach(async () => {
  jobRequested = false;
  db = new Client({ connectionString: process.env.E2E_DATABASE_URL });
  await db.connect();
  // 起動の応答が番号を返さないので、起動の前に、このジョブの実行履歴の最大の番号を控える
  lastRunNo = (await db.query("SELECT coalesce(max(run_no), 0)::int AS n FROM job_runs WHERE job_code = 'expire-coupons'")).rows[0].n;
});

test.afterEach(async ({}, testInfo) => {
  // このテストが起動したジョブが終わるまで待つ(止める手段が無いため)。探索で、終わりは実行履歴の行で分かり、成功で succeeded、失敗で failed になると確かめた。
  // 実行中の行を書かないアプリでも待てるように、控えた番号より後にこのジョブの行があり、どの行も成功か失敗の終わりの値になるまで待つ
  if (jobRequested) {
    await expect
      .poll(async () => {
        const { rows } = await db.query(runsOfThisTest, [lastRunNo]);
        return rows.length > 0 && rows.every((row) => ['succeeded', 'failed'].includes(row.run_state));
      })
      .toBe(true);
  }
  // 丸ごと戻すと消えるので、このテストで起動したジョブの実行履歴の行を添付する
  const runs = await db.query(runsOfThisTest, [lastRunNo]);
  await testInfo.attach('job-runs', { body: JSON.stringify(runs.rows, null, 2), contentType: 'application/json' });
  await db.end();
  // DB を丸ごとベースラインに戻す
  const reset = spawn('npm run e2e:reset-data', { shell: true, stdio: 'inherit' });
  const [code] = await once(reset, 'close');
  expect(code).toBe(0);
});

test('REQ-003-1 有効期限がアプリの日付より前のクーポンが使えなくなる', { tag: '@REQ-003-1' }, async ({ request }, testInfo) => {
  // Given: アプリの日付が 2026-01-15 である
  const clock = await request.put('/app/api/v1/test-clock', { data: { today: '2026-01-15' } });
  expect(clock.status()).toBe(200);
  // And: 有効期限が 2026-01-14 までの、使えるクーポンが 3 枚ある
  const expiredButValid = "SELECT count(*)::int AS n FROM coupons WHERE valid_until <= DATE '2026-01-14' AND is_valid";
  expect((await db.query(expiredButValid)).rows).toEqual([{ n: 3 }]);
  // When: クーポンの期限切れのジョブを、起動の API(POST /app/api/v1/jobs/expire-coupons/start)で起動する
  jobRequested = true;  // 送る前に控える。要求が上限で切れても、afterEach が待てるようにするため
  const started = await request.post('/app/api/v1/jobs/expire-coupons/start');
  // 探索で、断りの応答は 4xx で、そのときジョブは動かないと確かめた。5xx は、動いたかが分からないので待つ
  if (Math.floor(started.status() / 100) === 4) jobRequested = false;
  // Then: 起動の要求が 202 で受け付けられる
  expect(started.status()).toBe(202);
  // And: その起動の実行履歴の行の状態が succeeded になる
  await expect
    .poll(async () => (await db.query(runsOfThisTest, [lastRunNo])).rows.map((row) => row.run_state))
    .toEqual(['succeeded']);
  // And: その起動の実行履歴の行の結果が changed になる
  expect((await db.query(runsOfThisTest, [lastRunNo])).rows.map((row) => row.run_result)).toEqual(['changed']);
  // And: 有効期限が 2026-01-14 までのクーポンが、すべて使えなくなる
  const { rows } = await db.query(expiredButValid);
  await testInfo.attach('coupons', { body: JSON.stringify(rows, null, 2), contentType: 'application/json' });
  expect(rows).toEqual([{ n: 0 }]);
});
```

## running の読み替え

- 「1. データ初期化」の前に、前の実行のジョブが残っていないことを確かめる。見るのは、プロセスの一覧と、実行履歴の実行中の行など、探索で実行中が分かると確かめた場所。アプリの中で動くジョブにはプロセスが無いので、プロセスの一覧は見ない。残っていれば止めてから初期化する
  - コンテナの中で動くジョブは、コンテナの中のプロセスの一覧を見る(`docker exec <コンテナの名前> ps -eo pid,ppid,args`。`ps` が無ければ `docker top <コンテナの名前>`)。`docker top` の番号はホストの番号で、中の番号とは違うので、`docker top` では番号でなくコマンドの行で探す。中の番号で控えたジョブが無くなったかどうかは、コンテナの中で確かめる。`docker exec <コンテナの名前> sh -c 'kill -0 <番号>'` が失敗すれば、無い
  - コンテナの中のジョブの止め方と待ち方は、「テストコードの決まり」の、子プロセスを止める箇条と同じ
  - プロセスが無いのに実行中のままの行(前に途中で止めたジョブの跡)は、消さずに報告に書いて進める。対象のジョブの行なら、「最後の実行」を読むテストや、実行中の行で待つテストが誤らないかを確かめる
- 常駐プロセスが要る機能があれば、全体実行の前に動いていることを確かめる。止まっていれば、起動をユーザーに依頼するか、決めてある手順で起動する
- 「2. 全体実行」から「5. 報告」はそのまま行う。`--trace on` も付ける(ブラウザが無くても、テストの各ステップと添付が trace に残る)
- `evidence/<実行ID>/summary.md` の対象環境に、バッチの版(コミットか配布物の版)、アプリの「今日」、タイムゾーンを書く。アプリの「今日」は、アプリが自分で持つ日付があればそれ、無ければ DB の今日の日付。テストが時計を進めるときは、[time.md](time.md) の「4. 進めた後」の「今日」の箇条にある場所から読む

## 失敗の診断

playwright-cli の Heal の代わりに、次の順で観察する。処置は SKILL.md の「失敗と不整合の扱い」に従う。失敗したテストを、再実行の繰り返しで通そうとしない。`afterEach` の待ちが切れたテストがあれば、その後のテストは汚れた DB で走っているので、先にそのテストから見る。

1. HTML レポートで、失敗したテストの添付(ジョブのログ、終了コード、テーブルの行)を読む。HTML レポートを開けないときは、同じ実行の `test-results/results.json` の、そのテストの結果の `attachments` を読む。本文で添付したものは `body` に base64 で入り、ファイルで添付したものは `path` にそのパスが入る。`path` のファイルは `test-results/` の下にあり、次の実行で消えるので、その前に読む
2. 実行履歴のテーブルで、そのジョブの状態を読む。DB を丸ごと戻す初期化では行が消えているので、`afterEach` で添付した実行履歴の行を読む
3. `npm run e2e:reset-data` の後、テストと同じ入力を置いてジョブを手で起動し、探索と同じ 5 つを観察する
