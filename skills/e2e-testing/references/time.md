# 時計を進めるテスト(time)

何日もまたぐ流れ(申し込みから 30 日で期限が切れる、など)を、時計を進めて確かめるときの決まり。画面、API、バッチのどの機能でも使う。ここに無いことは、その機能の文書(画面の機能は SKILL.md のルーティングの reference、バッチの機能は [batch.md](batch.md)、API だけの機能は [api.md](api.md))のとおりにする。Given で 1 回アプリの日付を決めるだけのテストには、この文書のうち、「3. シナリオの書き方」の、時刻を固定で書くかの箇条と、期限の境目の行の箇条と、「4. 進めた後」の、定期の処理の箇条と、「5. 戻し方」の、時計を動かすテストを並べない箇条だけを当てる。入口の無い拾う処理があるときは、「4. 進めた後」の、置くのも進めるのと同じに扱う箇条と、日付の来た処理が終わるまで待つ箇条も当てる。

## 1. 時計の一覧

[setup.md](setup.md) の「2. ユーザーへの質問」4 で、流れが時刻を読む所を、次の全部について聞き、探索で確かめる。あわせて、時計を動かしてよい環境か(時計は環境に 1 つのことが多いので、ほかの人や、ほかのテストが同じ環境を使っていないか)を聞く。使っているなら、時計を動かすテストは作らずに疑問点にする。時計を進める設定がテストの環境だけで効く(本番の設定に入らない)ことを確かめ、確かめた手段と一緒に `baseline_data` に書く。

- ブラウザ(画面の中の `Date` とタイマー)
- アプリのサーバー(プロセスの時計、アプリが自分で持つ日付、テスト用の時計)
- DB の時計(`now()`、`current_date`、カラムの既定値)
- OS とコンテナの時計
- ジョブの日付の引数
- アプリの中のスケジューラ
- 外のサービス
- ファイルの日時(更新日時で古い物を選ぶジョブ。アプリの時計を進めても、ファイルは古くならない)
- 外のキャッシュやキューの持ち時間と、遅らせた送り(その機械の時計で切れる)
- DB の中の予定の仕組み
- トークンを出す所の時計(ログインの状態とトークンの有効期間)
- 期限を確かめる所の時計(ブラウザのクッキー、外の認証の入口、TLS の証明書)
- ログの時刻(`docker logs --since` で切る時刻は、本当の時計)

時計ごとに 1 行を `baseline_data` に書く。行には、流れのどの段がその時計を読むか、テストで進めるか進めないかと、次の性質を、確かめた手段と一緒に書く。

- 効く範囲(環境の全体か、テナントや顧客ごとか)
- 置いた後に止まるか、流れ続けるか(間を置いて 2 回読んで比べる。libfaketime も、決まった時刻に止める指定と、ずらして流す指定の両方を持つ)
- 好きな時刻に置けるか、前にだけ進むか
- 戻し方
- 進めた後に、日付の来た処理が終わったことを待つ手段。手段の決め方は「4. 進めた後」に従う

性質は、進める時計にだけ書く。進めない時計と、流れに無い時計は、読む段と、進めないわけだけを書く。行の例:

```text
時計 アプリのテスト用の時計: 流れの全部の段が読む。進める。環境の全体に効く(時計の API の文書で確かめた)。置いた後は止まる(間を置いて 2 回読んで同じ)。好きな時刻に置け、前にも戻せる(前の時刻に置いて読み返した)。戻し方は、時計の API で、ベースラインの時刻の 2026-01-10 の正午に置き直す。待つ手段は、時計の API の pending が 0。テストの環境だけで効く(本番の設定のファイルに時計の API が無いことを確かめた)。幅ごとの所要時間は、1 日で 1 秒、32 日で 3 秒(探索で測った)。ログインは、進めた時計で切れない(32 日進めた後に、ログインの要る画面を開いた)
時計 DB の時計: 流れが読まない(期限は、アプリの時計で作り、比べる。ソースで確かめた)。進めない
```

進めるか進めないかは、次で決める。

- 流れが日時を作るか比べるのに読む時計(行の作った日時を入れる列の既定値、期限を作るときに読む時計も)は、全部を同じ時刻に進める。進められない時計が 1 つでもあれば、その時計を読む段は確かめられないので、疑問点にする
- 流れが読まない時計(テストを実行する機械の時計、ログを切る時刻)は進めない
- ブラウザの時計は、画面の日付をブラウザで作るときだけ、アプリの時計と同じ時刻に `page.clock` で置く。どちらで作るかは、探索で、アプリの時計だけを進めて画面を見て決める。止まる時計では `page.clock.setFixedTime` で置き、アプリの時計を動かすたびに置き直す。流れる時計では、ページを開く前(テストの本文の最初の `page.goto` の前)に、ほかの clock の呼び出しより先に `page.clock.install` の `time` で置く。seed の fixture が先に開いたページは、install の後のその `page.goto` で開き直す。その後は、アプリの時計を動かすたびに `page.clock.setSystemTime` で同じ時刻に置き直す

## 2. 進め方の選び方

時計を進める手段は、上から順に見て、使える最初の物にする。選んだ手段と理由は、機能の `decided` に日付と一緒に書く。

1. アプリが自分で持つ日付(業務日付のテーブル、設定の日付)を変える
2. アプリのテスト用の時計(時刻を進める API や設定)で進める
3. どちらも無く、アプリを直せるときは、アプリが時刻を受け取る差し込み口を作る。アプリを直すので、作る前に人に聞く。本番では効かない作りにすることと、どう効かなくするかも、一緒に聞く。作った後は、2 と同じに、その差し込み口で進める
4. アプリを直せないときは、libfaketime(プロセスが時刻を聞く呼び出しを横取りして、偽の時刻を返す)を、時計を読むプロセス(アプリ、ジョブ)に掛ける。DB の時計は、今の時刻を返す関数を、ずれを足して返す関数に差し替える(カラムの既定値の `now()` は、作ったときの関数のままで、差し替えが効かないことがある)。静的リンクのバイナリと setuid のバイナリには効かない。Go のように、時刻のライブラリを自分で読み込むランタイムでは素通りすることがある。Java は `FAKETIME_DONT_FAKE_MONOTONIC=1` が要ることが多い。限りの出典は https://github.com/wolfcw/libfaketime の README。効いたかは、「4. 進めた後」の読み返しで確かめる。4 を選んだときは、次もする
   - テストの途中で進めるのは、時刻のファイル(`FAKETIME_TIMESTAMP_FILE` が指すファイル)を書き換えて行う。既定では 10 秒の間は古い値が残るので、`FAKETIME_NO_CACHE=1` でキャッシュを切る
   - テストが起動するジョブに渡す libfaketime の環境変数は、config の先頭で、`LD_PRELOAD` と別の名前の既定値として `process.env` に書く(`E2E_FAKETIME_PRELOAD`、`E2E_FAKETIME_FILE` など)。`LD_PRELOAD` そのものは `process.env` に入れない。config を読む Playwright の親のプロセスから、worker、ブラウザ、初期化のスクリプトに受け継がれ、テストを実行する機械の時計にも偽の時刻が掛かるため。ジョブを起動するときだけ、`spawn` の `env` で `{ ...process.env, LD_PRELOAD: process.env.E2E_FAKETIME_PRELOAD, FAKETIME_TIMESTAMP_FILE: process.env.E2E_FAKETIME_FILE }` のように名前を替えて渡し、`docker exec` には `-e LD_PRELOAD=…` と `-e FAKETIME_TIMESTAMP_FILE=…` で渡す。上のキャッシュを切る指定も、同じ所で渡す
   - 決まった時刻に止める指定は、時間の経過を測るプログラムを壊すことがあるので、アプリのタイマーと拾う処理が動くかを探索で確かめてから使う
   - DB は、流れが使う書き方の全部(`now()`、`current_date`、列の既定値で入る日時)で読み返す
5. 本当に待つ。この skill では扱わない。1〜4 のどれも使えないときは、その流れを疑問点にする

## 3. シナリオの書き方

- 時刻の句(「アプリの時刻を 30 日進める」)を、画面、API、ジョブの句と 1 つの Scenario に混ぜて書く
- 時刻の句には、何日目かを書く(「起点の 30 日後まで、アプリの時刻を進める」)。期間が月や年で決まるときは、「起点の 1 か月後」のように業務の単位で書き、テストでは暦で日付を作る。30 日のような日数に直さない
- 時計を好きな時刻に置けて、前の時刻に置き直しても壊れない(行や予定が消えない、エラーにならない)ときだけ、Given で決まった時刻に置き(「アプリの時刻を 2026-01-15 の正午に置く」)、期待値の日付を固定で書く。そうでない時計(前にだけ進む、戻すと壊れる)では、テストの始めに読んだ時刻を起点にし、Given と When を「起点の N 日後」で書き、期待値の日付も起点からの相対で確かめる。どちらにしたかと理由を、機能の `decided` に書く
- 何日もまたぐ流れのシナリオだけは、「When(時刻を進める、か、操作する)→ Then(その段の確かめ)」の組を、段の順に繰り返してよい。段ごとに、何日目かを When の句に書く(「When 起点の 30 日後まで、アプリの時刻を進める」)。前の段を全部 Given に入れて最後の段だけを When にする形にはしない。途中の段の確かめが Then に出ず、流れを通して確かめる受け入れテストにならないため
- 画面の句が 1 つでもある流れは、画面の機能にし(feature-map の `entry` を書かない)、ブラウザの project で走らせる。API の句とジョブの句は、そのテストの中で `request` と `spawn` を使い、[api.md](api.md) と [batch.md](batch.md) の「テストコードの決まり」のとおりに書く。画面の句が無い流れは、流れを起動する入口に合わせて、`entry` を `batch` か `api` にする。`entry` に新しい値を足さない(照合ツールが `feature-map の形式` の不整合にするため)
- 探索と実演では、画面の句は seed への attach で実演する。時刻の句、API の句、ジョブの句は、[api.md](api.md) と [batch.md](batch.md) の「generating の読み替え」のとおり、手で送って観測した値を使う。探索と実演で時計かデータを動かしたら、終わりに「5. 戻し方」の 1 から 4 をする
- その project の `baseURL` と、API やジョブの入口(時計を進める API を含む)の、ホストかポートが違うときは、2 つ目の入口の URL を config の中で定数にして書き出す(下の `secondEntry`)。テストにはパスだけを書く。テストは、その定数で `test.beforeAll` の中で `playwright.request.newContext()` を作り、`test.afterAll` で `dispose()` する。資格情報と、すべての要求に要るヘッダは、[api.md](api.md) の「config」のとおり環境変数から作り、同じ定数の `extraHTTPHeaders` に書く。この文脈の要求が trace に残るかは、最初の単体実行に `--trace on` を付けて、その trace で確かめる。どちらでも、応答は `testInfo.attach` で添付する
- 時計を決まった時刻に置くときは、シナリオが時刻を決めていなければ、その日の正午に置く。正午は、アプリが日付を決めるタイムゾーン([setup.md](setup.md) の「2. ユーザーへの質問」4 で確かめた物)で数える。日付だけを持つ時計(業務日付など)では、日付だけを置く。置いた後も流れ続ける時計で、流れの間に日付の変わり目をまたがないため。今の時刻からずらす幅だけを決める時計では、時刻を選べないので、本当の時計の上で、日付の変わり目から流れの所要時間と時計のずれより十分に離れた時刻に実行する
- 期限を短くした設定(10 秒で切れる期限など)で、時計を進める代わりにしない。ベースラインでも、業務の期間(有効期間、猶予の日数など)を縮めず、本番と同じ期間のまま時計で進める。本番と違う設定での確かめになるため
- feature-map には欄を足さない。流れの段(クーポンを受け取る、期限が切れて使えなくなる、など)は、その機能の `includes` に書く。何日目かは .feature の句にだけ書く。時計の一覧は `baseline_data`(「1. 時計の一覧」)、進め方を選んだ理由は `decided`(「2. 進め方の選び方」)に書く
- 期限の境目の前と後の行([batch.md](batch.md) の「探索は、ジョブを手で起動して観察する」の、対象の行の状態ごとの起動)は、時計を好きな時刻に置けるなら、期限を今の時刻から作る代わりに、期限を決めた行を作り、時計を境目の前と後に置いて確かめてよい。境目とちょうど同じ時刻は、置いた後に止まる時計のときだけ確かめられる(表の「ちょうど」の行を「した」にしてよい)。流れ続ける時計では、「しない」のままにする

```ts
// playwright.config.ts に足す所。2 つ目の入口の URL は、テストのコードでは、ここにだけ書く
// 資格情報は環境変数 E2E_SECOND_TOKEN で受け取り、値を書かない
export const secondEntry = {
  baseURL: 'http://localhost:8081',  // スキームとホストとポートだけ
  timeout: 20_000,  // この文脈の要求の上限。探索で測った幅ごとの所要時間をユーザーに示して決めた値
  extraHTTPHeaders: { Authorization: `Bearer ${process.env.E2E_SECOND_TOKEN}` },
};
```

画面の句と時刻の句を混ぜたシナリオ(時計は、好きな時刻に置けて、置き直しても壊れない):

```gherkin
Rule: REQ-010 WHEN クーポンの有効期間が過ぎた, the 会員サイト SHALL そのクーポンを期限切れにする

  @REQ-010-1
  Scenario: REQ-010-1 受け取ったクーポンは、有効期間の 30 日が過ぎると期限切れになる
    Given アプリの時刻を 2026-01-15 の正午に置く
    When クーポンの画面で、有効期間 30 日のクーポンを受け取る
    Then クーポンの画面に、そのクーポンの期限が 2026-02-14 と出る
    When 32 日後の 2026-02-16 の正午まで、アプリの時刻を進める
    Then クーポンの画面に、そのクーポンが「期限切れ」と出る
```

前にだけ進む時計で、起点から数える形の句:

```gherkin
    Given テストの始めのアプリの時刻を起点にする
    When クーポンの画面で、有効期間 30 日のクーポンを受け取る
    Then クーポンの画面に、そのクーポンの期限が、起点の 30 日後の日付と出る
    When 起点の 32 日後まで、アプリの時刻を進める
    Then クーポンの画面に、そのクーポンが「期限切れ」と出る
```

## 4. 進めた後

- 前の時刻から後の時刻に時計を置くのも、進めるのと同じに扱う。この節の決まりは、置いた後にも当てる
- 進めた時計の全部の時刻を読み返し、進めた先の時刻と同じかを確かめる。流れ続ける時計では、読み返した時刻が、進めた先より前でなく、進めた先に、置いてから読むまでの秒の上限(探索で測り、時計の行に書く)を足した時刻より後でないことを見る。日付だけを持つ時計は、日付が同じかを見る。違えば、そこでテストを失敗にする。読み返しは句にしない。時刻の句(Given か When)のコードの中で、待ちと一緒に確かめ、業務の結果だけを Then にする。読み返す所は、アプリがその時計の時刻を返す所(テスト用の時計の API、業務日付のテーブル、時刻を出す画面)にする。そういう所が無い時計(libfaketime を掛けたジョブのプロセスなど)は、進めた後に、その時計で書かれた値(行の作った日時、ログの行の時刻)を読む。それも無いときは、その時計を読む段を疑問点にする
- テストの中で「今日」や「今」が要るとき(起点、期限の行を作る、Then の日付)は、進めた時計のうち、流れのその段が読む時計から、上の読み返しと同じ所で読む。進めていない時計(流れが読まないので進めなかった時計)と、テストを実行する機械の時計(`new Date()`)から作らない。時刻から日付を作るときは、アプリが日付を決めるタイムゾーンで作る(`toISOString()` の日付は UTC なので、そのまま使わない)
- 日付の来た処理が終わるまで待ってから、次の句に進む。アプリが、処理が終わったことを返す手段(状態を返す API、処理の記録の行)を持つなら、それを `expect.poll` で待つ。持たないなら、期待する結果(DB の行、画面の表示)を `expect.poll` か web-first assertion で待つ。待つ時間を数字で書かない
- 探索で、進めてから待つ手段が終わりを示すまでの秒と、流れの全体の秒を測る。その流れが走る project の `timeout` と `expect.timeout` は、[batch.md](batch.md) の「config」と同じく、測った秒をユーザーに示して決め、config のその project にだけ書く。テストの中では上書きしない。画面の機能の中のジョブの句も、batch project でなく、この project の値を使う。画面の流れの上限を、ほかの画面の機能より上げるときは、時計の流れの機能のディレクトリ(`tests/e2e/<機能スラッグ>/`)だけを `testMatch` に書いたブラウザの project を別に作り、上限はその project に書く。ほかの画面の project の `testIgnore` に、同じディレクトリを書く。形は、[api.md](api.md) と [batch.md](batch.md) の「config」の、同じプロジェクトに置くときの形と同じで、`storageState` と `dependencies` は、ほかの画面の project と同じに書く。拾う処理の間隔が、決めた上限より長いときは、その処理をすぐ動かす手段(手で起動するジョブ、管理の要求)を探す。見つけたら、それを手で起動する入口として、下の定期の処理の箇条のとおりに扱う。無いときは疑問点にする
- 「起きない」の Then(進めても期限が来ないので、まだ使える、など)は、日付の来た処理が、進めた後に終わったと分かってから読む。進めた直後に読むと、まだ動いていないだけで通るため。分かる手段は、アプリの待つ手段(上の箇条)か、同じ時に起きるはずの別の結果(Given で、同じ時に日付の来る別の行を作っておき、その行が動いたのを見る)。どちらも無いときは、その「起きない」を Then に書かず、疑問点にする(待つ時間を数字で書けないため)
- 時計を進める要求には、日付の来た処理を全部終えるまで応答しない入口がある。要求が上限で切れても、アプリは処理を続ける。探索で、進める幅ごとに要求の所要時間を測り、`baseline_data` の時計の行に書く。2 つ目の入口の文脈で送るときは、その上限を `secondEntry` の `timeout` に書く。値は、測った所要時間をユーザーに示して決め、[batch.md](batch.md) の「config」の上限と同じ決め方にする。`request` fixture で送るときは、1 回に進める幅を、所要時間が要求の上限(config の `actionTimeout` があればそれと、Playwright の要求の既定の 30 秒の、短い方)の半分より短い幅にし、長い幅は何回かに分けて進める。1 日の幅でも半分を超えるときは、疑問点にする。どちらでも、テストの中では要求の `{ timeout: ... }` を書かない
- 夜間のジョブ(本番で毎晩動くジョブ)が、時計を進めても自分で動かないときは、1 日ずつ進め、そのたびにジョブを起動する。起動は、[batch.md](batch.md) の「テストコードの決まり」に従う。探索で 1 日分(進める、起動する、待つ)の秒を測り、進める日数を掛けた秒が、そのテストの project の `timeout` に入るかを決める。流れの全体の秒から決めた上限に入らないときは、シナリオを段で分けるか(後の段のシナリオは、前の段の終わりの状態を Given で作る)、疑問点にする。日ごとの起動の記録(進めた先の日と、ジョブの終わりの値)を、Then か添付で残す
- アプリの中の定期の処理は、[setup.md](setup.md) の「2. ユーザーへの質問」4 で、壁時計の間隔で動く定期の起動と、アプリの時計で日付が来た物を拾う処理に分けて聞いてある。この箇条は、時計を進めないテストにも当てる。壁時計の間隔の起動と、手で起動する入口(ジョブのコマンド、起動の要求)のある拾う処理は、ベースラインで止める。入口のある拾う処理は、[batch.md](batch.md) の「対象にするジョブ」のとおり、その入口から手で起動して確かめる。時計を進めるテストでは、流れの段ごとに、進めた後に 1 回起動する。1 日ずつ進めて起動するのは、上の夜間のジョブだけにする。ただし、拾った時刻が後の期限の起点になるときは、本番で拾う日ごとに進めて起動する。入口の無い拾う処理は止めず、時計を進めて動かす。止めない拾う処理は、時計を進めなくても日付の来た物を動かすので、ベースラインの行の日付は、ベースラインの時刻で日付の来ていない物にする。テストが Given で日付の来た物を作るときは、その処理が動かすのを待つ形で書く
- 時計を進めると、ログインの状態(storageState のクッキー)とトークンが切れることがある。探索で、進めた後にログインの要る操作をもう一度して、進めた時計で切れるか、本当の時計で切れるかを確かめ、`baseline_data` の時計の行に書く。置いた直後(進める前)から切れるときは、期限を出す時計と確かめる時計が違い、ログインし直してもまた切れるので、疑問点にする。進めた時計で切れるときは、進めた後に、そのテストの中でログインし直す。画面のログインは、手順をテストファイルの中に直に書き、ヘルパー関数にしない。setup.md の「5. 認証状態」の決まりは、そのまま守る。ログインの API でもらうトークンは、[api.md](api.md) の「ロール」の表の、その行のとおりにもらい、進めた後にもらい直す

## 5. 戻し方

- 時計を進めたテストの `afterEach` は、次の順にする。進んだ時計のままデータだけを戻すと、戻したデータの中の日付の来た物がすぐ動くため。進めた後の処理が終わる前に戻すと、その処理が、戻した DB に書くため
  1. 進めた後の処理が終わるまで待つ。時計を動かす要求は、[batch.md](batch.md) の「テストコードの決まり」の、要求で起動してアプリの中で動くジョブと同じに扱う。要求を送ったことの控え方と、応答が無いときの待ち方は、その箇条に従い、待つ所は「4. 進めた後」の待つ手段にする。探索と実演の後と、デバッグ実行を止めた後には、控えの変数が無いので、控えによらず、待つ手段が終わりを示すまで待つ
  2. 時計を戻す。テストごとに新しい時計を作れるとき(顧客ごとの時計など)は、テストの始めに作った時計を消す。環境に 1 つで戻せない時計(前にだけ進む)では、`e2e:reset-data` が、ベースラインの日付を、その時計の今の時刻から作るようにしておく。そう作れないときは、その流れを疑問点にする
  3. データを戻す(`e2e:reset-data` か、テストが足した行を消す)。`e2e:reset-data` が時計も戻すときは、2 と 3 は 1 回の初期化でよく、その中でも時計を先に戻す
  4. 時計とデータの両方を読み返す。時計はベースラインの時刻か(戻せない時計では、戻したデータの日付が、その時計の今の時刻から作られたか)を、データはテストが変えた行がベースラインの値に戻ったかを見る。違えば、そこでテストを失敗にする
- 時計は環境に 1 つのことが多く、動かすと同じ環境のほかのテストの時刻も変わるので、時計を動かすテストは並べて走らせない。1 回の実行の中だけでなく、同じ環境で、ほかの実行、デバッグ実行、探索を同時にしない

## 6. 証跡

- テストごとに、時計を動かすたびに読み返したアプリの時刻と、待ちの結果(待つ手段の値)を、`testInfo.attach` で添付する。下の例では、`clock-after-place`、`clock-after-advance`、`clock-after-reset` がそれにあたる
- `evidence/<実行ID>/summary.md` に、全体実行の始めと終わりに読んだアプリの時刻と、終わりに時計をベースラインに戻したことを書く
- 実行 ID([conventions.md](conventions.md) の「命名規則」)と添付の時刻は、テストを実行する機械の本当の時計の物。アプリの時刻と取り違えないよう、summary.md と添付では、どちらの時計かを書き分ける(「アプリの時刻」「本当の時刻」)

## 例

「3. シナリオの書き方」のシナリオのテスト。時計を進める API は、画面とポートが違う 2 つ目の入口にある。探索で、その API の GET が、今の時刻(`now`)と、まだ終わっていない日付の来た物の数(`pending`。処理の途中の物も入れ、時計を動かす要求の応答の時から数える)を返すことと、置いた後は時計が止まることと、32 日の幅の要求の所要時間を測って `secondEntry` の `timeout` を決めたことと、アプリが日付を決めるタイムゾーンは UTC であることを確かめた:

```ts
// feature: features/coupon-lifetime.feature
// scenario: REQ-010-1 受け取ったクーポンは、有効期間の 30 日が過ぎると期限切れになる
import type { APIRequestContext } from '@playwright/test';
import { spawn } from 'node:child_process';
import { once } from 'node:events';
import { Client } from 'pg';
import { secondEntry } from '../../../playwright.config';
import { test, expect } from '../../fixtures';

// ベースラインの時刻(baseline_data の時計の行に書いた値)
const baselineTime = '2026-01-10T12:00:00.000Z';
const allCoupons = 'SELECT count(*)::int AS n FROM coupons';
let clock: APIRequestContext;
let clockMoved = false;
let couponsBefore: unknown;

test.beforeAll(async ({ playwright }) => {
  clock = await playwright.request.newContext(secondEntry);
});

test.afterAll(async () => {
  await clock.dispose();
});

test.beforeEach(async () => {
  clockMoved = false;
  const db = new Client({ connectionString: process.env.E2E_DATABASE_URL });
  await db.connect();
  couponsBefore = (await db.query(allCoupons)).rows;
  await db.end();
});

test.afterEach(async ({}, testInfo) => {
  // 1. 進めた後の処理が終わるまで待つ(時計を動かす要求を送ったなら、応答が無くても)
  if (clockMoved) {
    await expect.poll(async () => (await (await clock.get('/test-api/clock')).json()).pending).toBe(0);
  }
  // 2. 時計を戻す
  const clockReset = await clock.put('/test-api/clock', { data: { now: baselineTime } });
  await testInfo.attach('clock-reset', { body: JSON.stringify({ status: clockReset.status(), body: await clockReset.text() }), contentType: 'application/json' });
  expect(clockReset.status()).toBe(200);
  // 3. データを戻す
  const reset = spawn('npm run e2e:reset-data', { shell: true, stdio: 'inherit' });
  const [code] = await once(reset, 'close');
  expect(code).toBe(0);
  // 4. 時計とデータを読み返す
  const back = await (await clock.get('/test-api/clock')).json();
  await testInfo.attach('clock-after-reset', { body: JSON.stringify(back), contentType: 'application/json' });
  expect(back.now).toBe(baselineTime);
  const db = new Client({ connectionString: process.env.E2E_DATABASE_URL });
  await db.connect();
  expect((await db.query(allCoupons)).rows).toEqual(couponsBefore);
  await db.end();
});

test('REQ-010-1 受け取ったクーポンは、有効期間の 30 日が過ぎると期限切れになる', { tag: '@REQ-010-1' }, async ({ page }, testInfo) => {
  // Given: アプリの時刻を 2026-01-15 の正午に置く
  clockMoved = true;  // 送る前に控える。要求が上限で切れても、afterEach が待つため
  const place = await clock.put('/test-api/clock', { data: { now: '2026-01-15T12:00:00.000Z' } });
  await testInfo.attach('clock-place', { body: JSON.stringify({ status: place.status(), body: await place.text() }), contentType: 'application/json' });
  expect(place.status()).toBe(200);
  // 日付の来た処理が終わるまで待つ(置くのも、進めるのと同じに扱う)
  await expect.poll(async () => (await (await clock.get('/test-api/clock')).json()).pending).toBe(0);
  // 時刻を読み返す(句にせず、時刻の句の中で確かめる)
  const placed = await (await clock.get('/test-api/clock')).json();
  await testInfo.attach('clock-after-place', { body: JSON.stringify(placed), contentType: 'application/json' });
  expect(placed.now).toBe('2026-01-15T12:00:00.000Z');
  // When: クーポンの画面で、有効期間 30 日のクーポンを受け取る
  await page.goto('/coupons');
  await page.getByRole('button', { name: '30 日クーポンを受け取る' }).click();
  // Then: クーポンの画面に、そのクーポンの期限が 2026-02-14 と出る
  await expect(page.getByRole('row', { name: /30 日クーポン/ })).toContainText('2026-02-14');
  // When: 32 日後の 2026-02-16 の正午まで、アプリの時刻を進める
  const advance = await clock.put('/test-api/clock', { data: { now: '2026-02-16T12:00:00.000Z' } });
  await testInfo.attach('clock-advance', { body: JSON.stringify({ status: advance.status(), body: await advance.text() }), contentType: 'application/json' });
  expect(advance.status()).toBe(200);
  // 日付の来た処理が終わるまで待つ
  await expect.poll(async () => (await (await clock.get('/test-api/clock')).json()).pending).toBe(0);
  // 時刻を読み返す(句にせず、時刻の句の中で確かめる)
  const advanced = await (await clock.get('/test-api/clock')).json();
  await testInfo.attach('clock-after-advance', { body: JSON.stringify(advanced), contentType: 'application/json' });
  expect(advanced.now).toBe('2026-02-16T12:00:00.000Z');
  // Then: クーポンの画面に、そのクーポンが「期限切れ」と出る
  await page.reload();
  await expect(page.getByRole('row', { name: /30 日クーポン/ })).toContainText('期限切れ');
});
```
