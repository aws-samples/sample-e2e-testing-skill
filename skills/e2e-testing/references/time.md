# 時計を進めるテスト(time)

何日もまたぐ流れ(申し込みから 30 日で期限が切れる、など)を、時計を進めて確かめるときの決まり。画面、API、バッチのどの機能でも使う。ここに無いことは、その機能の文書(画面の機能は SKILL.md のルーティングの reference、バッチの機能は [batch.md](batch.md)、API だけの機能は [api.md](api.md))のとおりにする。Given で 1 回アプリの日付を決めるだけのテストには、この文書のうち、「3. シナリオの書き方」の、時刻を固定で書くかの箇条と、期限の境目の行の箇条だけを当てる。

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
- ログの時刻(`docker logs --since` で切る時刻は、本当の時計)

時計ごとに 1 行を `baseline_data` に書く。行には、流れのどの段がその時計を読むか、テストで進めるか進めないかと、次の性質を、確かめた手段と一緒に書く。

- 効く範囲(環境の全体か、テナントや顧客ごとか)
- 置いた後に止まるか、流れ続けるか(間を置いて 2 回読んで比べる。libfaketime も、決まった時刻に止める指定と、ずらして流す指定の両方を持つ)
- 好きな時刻に置けるか、前にだけ進むか
- 戻し方
- 進めた後に、日付の来た処理が終わったことを待つ手段(「4. 進めた後」)

進めるか進めないかは、次で決める。

- 流れが日時を作るか比べるのに読む時計(行の作った日時を入れる列の既定値、期限を作るときに読む時計も)は、全部を同じ時刻に進める。進められない時計が 1 つでもあれば、その時計を読む段は確かめられないので、疑問点にする
- 流れが読まない時計(テストを実行する機械の時計、ログを切る時刻)は進めない
- ブラウザの時計は、画面の日付をブラウザで作るときだけ、アプリの時計と同じ時刻に `page.clock` で置く。どちらで作るかは、探索で、アプリの時計だけを進めて画面を見て決める

## 2. 進め方の選び方

時計を進める手段は、上から順に見て、使える最初の物にする。選んだ手段と理由は、機能の `decided` に日付と一緒に書く。

1. アプリが自分で持つ日付(業務日付のテーブル、設定の日付)を変える
2. アプリのテスト用の時計(時刻を進める API や設定)で進める
3. どちらも無く、アプリを直せるときは、アプリが時刻を受け取る差し込み口を作る。アプリを直すので、作る前に人に聞く。本番では効かない作りにすることと、どう効かなくするかも、一緒に聞く
4. アプリを直せないときは、libfaketime(プロセスが時刻を聞く呼び出しを横取りして、偽の時刻を返す)を、時計を読むプロセス(アプリ、ジョブ)に掛ける。DB の時計は、今の時刻を返す関数を、ずれを足して返す関数に差し替える(カラムの既定値の `now()` は、作ったときの関数のままで、差し替えが効かないことがある)。静的リンクのバイナリと setuid のバイナリには効かない。Go のように、時刻のライブラリを自分で読み込むランタイムでは素通りすることがある。Java は `FAKETIME_DONT_FAKE_MONOTONIC=1` が要ることが多い(https://github.com/wolfcw/libfaketime)。効いたかは、「4. 進めた後」の読み返しで確かめる
5. 本当に待つ。この skill では扱わない。1〜4 のどれも使えないときは、その流れを疑問点にする

## 3. シナリオの書き方

- 時刻の句(「アプリの時刻を 30 日進める」)を、画面、API、ジョブの句と 1 つの Scenario に混ぜて書く
- 時刻の句には、何日目かを書く(「起点の 30 日後まで、アプリの時刻を進める」)
- 時計を好きな時刻に置けて、前の時刻に置き直しても壊れない(行や予定が消えない、エラーにならない)ときだけ、Given で決まった時刻に置き(「アプリの時刻を 2026-01-15 の正午に置く」)、期待値の日付を固定で書く。そうでない時計(前にだけ進む、戻すと壊れる)では、テストの始めに読んだ時刻を起点にし、Given と When を「起点の N 日後」で書き、期待値の日付も起点からの相対で確かめる。どちらにしたかと理由を、機能の `decided` に書く
- 何日もまたぐ流れのシナリオだけは、「When(時刻を進める、か、操作する)→ Then(その段の確かめ)」の組を、段の順に繰り返してよい。段ごとに、何日目かを When の句に書く(「When 起点の 30 日後まで、アプリの時刻を進める」)。前の段を全部 Given に入れて最後の段だけを When にする形にはしない。途中の段の確かめが Then に出ず、流れを通して確かめる受け入れテストにならないため
- 画面の句が 1 つでもある流れは、画面の機能にし(feature-map の `entry` を書かない)、ブラウザの project で走らせる。API の句とジョブの句は、そのテストの中で `request` と `spawn` を使い、[api.md](api.md) と [batch.md](batch.md) の「テストコードの決まり」のとおりに書く。画面の句が無い流れは、流れを起動する入口に合わせて、`entry` を `batch` か `api` にする。`entry` に新しい値を足さない(照合ツールが `feature-map の形式` の不整合にするため)
- 画面の入口と、API やジョブの入口(時計を進める API を含む)の、ホストかポートが違うときは、2 つ目の入口の URL を config の中で定数にして書き出す(下の `secondEntry`)。テストにはパスだけを書く。テストは、その定数で `test.beforeAll` の中で `playwright.request.newContext()` を作り、`test.afterAll` で `dispose()` する。資格情報と、すべての要求に要るヘッダは、[api.md](api.md) の「config」のとおり環境変数から作り、同じ定数の `extraHTTPHeaders` に書く。この文脈の要求が trace に残るかは、最初の単体実行の trace で確かめる。どちらでも、応答は `testInfo.attach` で添付する
- 時計を決まった時刻に置くときは、シナリオが時刻を決めていなければ、その日の正午に置く。正午は、アプリが日付を決めるタイムゾーン([setup.md](setup.md) の「2. ユーザーへの質問」4 で確かめた物)で数える。置いた後も流れ続ける時計で、流れの間に日付の変わり目をまたがないため。今の時刻からずらす幅だけを決める時計では、時刻を選べないので、本当の時計の上で、日付の変わり目から流れの所要時間と時計のずれより十分に離れた時刻に実行する
- 期限を短くした設定(10 秒で切れる期限など)で、時計を進める代わりにしない。ベースラインでも、業務の期間(有効期間、猶予の日数など)を縮めず、本番と同じ期間のまま時計で進める。本番と違う設定での確かめになるため
- feature-map には欄を足さない。流れの段(クーポンを受け取る、期限が切れて使えなくなる、など)は、その機能の `includes` に書く。何日目かは .feature の句にだけ書く。時計の一覧は `baseline_data`(「1. 時計の一覧」)、進め方を選んだ理由は `decided`(「2. 進め方の選び方」)に書く
- 期限の境目の前と後の行([batch.md](batch.md) の「探索は、ジョブを手で起動して観察する」の、対象の行の状態ごとの起動)は、時計を好きな時刻に置けるなら、期限を今の時刻から作る代わりに、期限を決めた行を作り、時計を境目の前と後に置いて確かめてよい。境目とちょうど同じ時刻は、置いた後に止まる時計のときだけ確かめられる(表の「ちょうど」の行を「した」にしてよい)。流れ続ける時計では、「しない」のままにする

```ts
// playwright.config.ts に足す所。2 つ目の入口の URL は、テストのコードでは、ここにだけ書く
// 資格情報は環境変数 E2E_SECOND_TOKEN で受け取り、値を書かない
export const secondEntry = {
  baseURL: 'http://localhost:8081',  // スキームとホストとポートだけ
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
    Then アプリの時刻が 2026-02-16 の正午になる
    And クーポンの画面に、そのクーポンが「期限切れ」と出る
```

## 4. 進めた後

- 進めた時計の全部の時刻を読み返し、進めた先の時刻と同じかを確かめる。違えば、そこでテストを失敗にする。読み返す所は、アプリがその時計の時刻を返す所(テスト用の時計の API、業務日付のテーブル、時刻を出す画面)にする。そういう所が無い時計(libfaketime を掛けたジョブのプロセスなど)は、進めた後に、その時計で書かれた値(行の作った日時、ログの行の時刻)を読む。それも無いときは、その時計を読む段を疑問点にする
- テストの中で「今日」や「今」が要るとき(起点、期限の行を作る、Then の日付)は、進めた時計のうち、流れのその段が読む時計から、上の読み返しと同じ所で読む。進めていない時計(流れが読まないので進めなかった時計)と、テストを実行する機械の時計(`new Date()`)から作らない
- 日付の来た処理が終わるまで待ってから、次の句に進む。アプリが、処理が終わったことを返す手段(状態を返す API、処理の記録の行)を持つなら、それを `expect.poll` で待つ。持たないなら、期待する結果(DB の行、画面の表示)を `expect.poll` か web-first assertion で待つ。待つ時間を数字で書かない
- 「起きない」の Then(進めても期限が来ないので、まだ使える、など)は、日付の来た処理が、進めた後に終わったと分かってから読む。進めた直後に読むと、まだ動いていないだけで通るため。分かる手段は、アプリの待つ手段(上の箇条)か、同じ時に起きるはずの別の結果(Given で、同じ時に日付の来る別の行を作っておき、その行が動いたのを見る)。どちらも無いときは、その「起きない」を Then に書かず、疑問点にする(待つ時間を数字で書けないため)
- 時計を進める要求には、日付の来た処理を全部終えるまで応答しない入口がある。要求が上限で切れても、アプリは処理を続ける。探索で、進める幅ごとに要求の所要時間を測り、`baseline_data` の時計の行に書く。1 回に進める幅は、所要時間が要求の上限(config の `actionTimeout` があればそれと、Playwright の要求の既定の 30 秒の、短い方)の半分より短い幅にし、長い幅は何回かに分けて進める。上限は変えない(要求の `{ timeout: ... }` も書かない)。1 日の幅でも半分を超えるときは、疑問点にする
- 夜間のジョブ(本番で毎晩動くジョブ)が、時計を進めても自分で動かないときは、1 日ずつ進め、そのたびにジョブを起動する(起動は [batch.md](batch.md) の「テストコードの決まり」のとおり)。探索で 1 日分(進める、起動する、待つ)の秒を測り、進める日数を掛けた秒が、そのテストの project の `timeout` に入るかを決める。入らないときは、上限を変えずに、シナリオを段で分けるか(後の段のシナリオは、前の段の終わりの状態を Given で作る)、疑問点にする。日ごとの起動の記録(進めた先の日と、ジョブの終わりの値)を、Then か添付で残す
- 時計を進めると、ログインの状態(storageState のクッキー)とトークンが切れることがある。探索で、進めた後にログインの要る操作をもう一度して、進めた時計で切れるか、本当の時計で切れるかを確かめ、`baseline_data` の時計の行に書く。進めた時計で切れるときは、進めた後に、そのテストの中でログインし直す。画面のログインは、手順をテストファイルの中に直に書く(ヘルパー関数にしない。setup.md の「5. 認証状態」の決まりは、そのまま)。ログインの API でもらうトークンは、[api.md](api.md) の「ロール」の表の、その行のとおりにもらい、進めた後にもらい直す
- 時計を進める要求は、[batch.md](batch.md) の「テストコードの決まり」の、要求で起動してアプリの中で動くジョブと同じに扱い、`afterEach` で、進めた後の処理が終わるまで待つ(要求を送ったことの控え方と、応答が無いときも、その箇条のとおり)

## 5. 戻し方

- 時計を進めたテストの `afterEach` は、次の順にする。進んだ時計のままデータだけを戻すと、戻したデータの中の日付の来た物がすぐ動くため。進めた後の処理が終わる前に戻すと、その処理が、戻した DB に書くため
  1. 進めた後の処理が終わるまで待つ(4 の待ち方。テストが起動したジョブと同じ扱い)
  2. 時計を戻す。テストごとに新しい時計を作れるとき(顧客ごとの時計など)は、テストの始めに作った時計を消す。環境に 1 つで戻せない時計(前にだけ進む)では、`e2e:reset-data` が、ベースラインの日付を、その時計の今の時刻から作るようにしておく。そう作れないときは、その流れを疑問点にする
  3. データを戻す(`e2e:reset-data` か、テストが足した行を消す)。時計が DB の中にあり、`e2e:reset-data` がデータと一緒に戻すときは、2 と 3 は 1 回の初期化でよい
  4. 時計とデータの両方を読み返す。時計はベースラインの時刻か(戻せない時計では、戻したデータの日付が、その時計の今の時刻から作られたか)を、データはテストが変えた行がベースラインの値に戻ったかを見る。違えば、そこでテストを失敗にする
- アプリの中の定期の処理は、[setup.md](setup.md) の「2. ユーザーへの質問」4 で、壁時計の間隔で動く定期の起動 (a) と、アプリの時計で日付が来た物を動かす処理 (b) に分けてある。(a) はベースラインで止めたままにし、テストの中で動かさない。(b) は止めず、時計を進めて動かす
- 時計は環境に 1 つのことが多く、動かすと同じ環境のほかのテストの時刻も変わるので、時計を動かすテストは並べて走らせない。1 回の実行の中だけでなく、同じ環境で、ほかの実行、デバッグ実行、探索を同時にしない

## 6. 証跡

- テストごとに、時計を動かすたびに読み返したアプリの時刻と、待ちの結果(待つ手段の値)を、`testInfo.attach` で添付する(下の例の `clock-after-place`、`clock-after-advance`、`clock-after-reset`)
- `evidence/<実行ID>/summary.md` に、全体実行の始めと終わりに読んだアプリの時刻と、終わりに時計をベースラインに戻したことを書く
- 実行 ID([conventions.md](conventions.md) の「命名規則」)と添付の時刻は、テストを実行する機械の本当の時計の物。アプリの時刻と取り違えないよう、summary.md と添付では、どちらの時計かを書き分ける(「アプリの時刻」「本当の時刻」)

## 例

「3. シナリオの書き方」のシナリオのテスト。時計を進める API は、画面とポートが違う 2 つ目の入口にある。探索で、その API の GET が、今の時刻(`now`)と、まだ動かしていない日付の来た物の数(`pending`)を返すことと、置いた後は時計が止まることと、32 日の幅でも要求が上限の半分より短く終わることを確かめた:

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
  expect((await clock.put('/test-api/clock', { data: { now: baselineTime } })).status()).toBe(200);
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
  expect((await clock.put('/test-api/clock', { data: { now: '2026-01-15T12:00:00.000Z' } })).status()).toBe(200);
  const placed = await (await clock.get('/test-api/clock')).json();
  await testInfo.attach('clock-after-place', { body: JSON.stringify(placed), contentType: 'application/json' });
  expect(placed.now).toBe('2026-01-15T12:00:00.000Z');
  // When: クーポンの画面で、有効期間 30 日のクーポンを受け取る
  await page.goto('/coupons');
  await page.getByRole('button', { name: '30 日クーポンを受け取る' }).click();
  // Then: クーポンの画面に、そのクーポンの期限が 2026-02-14 と出る
  await expect(page.getByRole('row', { name: /30 日クーポン/ })).toContainText('2026-02-14');
  // When: 32 日後の 2026-02-16 の正午まで、アプリの時刻を進める
  expect((await clock.put('/test-api/clock', { data: { now: '2026-02-16T12:00:00.000Z' } })).status()).toBe(200);
  // 日付の来た処理が終わるまで待つ
  await expect.poll(async () => (await (await clock.get('/test-api/clock')).json()).pending).toBe(0);
  // Then: アプリの時刻が 2026-02-16 の正午になる
  const advanced = await (await clock.get('/test-api/clock')).json();
  await testInfo.attach('clock-after-advance', { body: JSON.stringify(advanced), contentType: 'application/json' });
  expect(advanced.now).toBe('2026-02-16T12:00:00.000Z');
  // And: クーポンの画面に、そのクーポンが「期限切れ」と出る
  await page.reload();
  await expect(page.getByRole('row', { name: /30 日クーポン/ })).toContainText('期限切れ');
});
```
