# API のテスト(api)

画面を通さずに API だけで使う機能を、画面の機能と同じ仕様書で扱うときの読み替え。.feature、要件 ID、シナリオ ID、照合ツール、ビューア、evidence、ユーザーが判断すること(SKILL.md)は、画面の機能と同じ。[setup.md](setup.md)、[defining.md](defining.md)、[generating.md](generating.md)、[running.md](running.md) の手順のうち、ブラウザ、seed、playwright-cli、ロケータに関わる部分だけを、この文書で読み替える。DB の読み方、データ初期化、後片づけなど、バッチと同じ部分は [batch.md](batch.md) を参照する。

API のテストは、API の入口から DB まで本物の構成要素をつないだ検証環境で、API を本物の入口から HTTP で呼び、HTTP の応答と DB に表れた結果で合否を判断する。API のハンドラや部品を単体で呼ぶテスト、DB とつながない部品のテストは扱わない。

## 対象にする API

- 1 つの HTTP の要求で呼べて、応答を返すまでに処理が終わる API を対象にする
- 受け付けだけを返し、後で別に動く処理(ジョブを起動する API など)は、[batch.md](batch.md) の要求で起動するジョブとして扱う
- 画面の機能と同じく、本物の DB をつないだ、壊してよい検証環境で動かす

## 前提条件の読み替え

- API の機能だけを扱うときは、playwright-cli スキルと playwright-cli コマンドは要らない。SKILL.md の「前提条件」のうち、Node.js だけを確かめる
- DB のドライバの足し方と、Playwright ワークスペースの作り方は、[batch.md](batch.md) の「前提条件の読み替え」と同じ

## setup の読み替え

### ユーザーへの質問に足すこと

setup.md の「2. ユーザーへの質問」に、次を足してまとめて聞く。答えは `features/feature-map.json` の `baseline_data` と、その機能の `includes`、`sources` に書く。API の URL は、テストのコードでは config の `baseURL` にだけ書く。その project の `baseURL` とホストかポートが違う 2 つ目の入口は、[time.md](time.md) の「3. シナリオの書き方」に従う。

1. API の URL(スキーム、ホスト、ポートと、アプリの根元のパス)と、API の一覧の置き場(OpenAPI の定義、ルートの定義、API の文書)
2. テストを実行する場所から、その URL に届くか。届かなければ、届く方法(同じホストで実行する、ポートを開ける)をユーザーと決めてから進む
3. 認証の方式(Basic 認証、トークン、API キーのヘッダ、要求の本文の欄やクエリ、ログインの API でもらうトークン。もらうトークンなら、その有効期間も)と、ロールごとのテスト用の資格情報を渡す環境変数の名前
4. すべての要求に要るヘッダ(テナントの ID など)
5. 結果を読む場所(更新されるテーブル)と、ログの出力先
6. API が日付で結果を変えるか(先の日付を断る、期日を過ぎると断る、など)と、そのとき API が「今日」を読む場所。アプリの「今日」の置き場と進め方、タイムゾーン、アプリの中のスケジューラは、setup.md の「2. ユーザーへの質問」4 で聞く

### config

API の機能は、ブラウザを使わない `api` project で実行する。`setup` project と `storageState` は書かない。

```ts
import { defineConfig } from '@playwright/test';

// API の資格情報は環境変数 E2E_API_USER と E2E_API_PASSWORD で受け取り、値を書かない
const basic = Buffer.from(`${process.env.E2E_API_USER}:${process.env.E2E_API_PASSWORD}`).toString('base64');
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
      name: 'api',  // ブラウザを使わない
      use: {
        // スキームとホストとポートだけを書く。アプリの根元のパスは、テストの中でパスの先頭に書く
        baseURL: 'http://localhost:8080',
        // 既定ロールの資格情報と、すべての要求に要るヘッダ
        extraHTTPHeaders: { Authorization: `Basic ${basic}` },
      },
    },
  ],
});
```

- `baseURL` には、スキームとホストとポートだけを書く。アプリの根元のパス(`/shop/api` など)は書かない。パスは、[test-code-rules.md](test-code-rules.md) の「4. 実行とデータ」のとおり、テストの中で根元から書く
- `baseURL` にパスを書くと、テストのパスとつなぐときにパスが消える。`baseURL` が `http://localhost:8080/shop/api` のとき、`request.post('/v1/orders')` は `http://localhost:8080/v1/orders` に送られる。`/` で始めない `v1/orders` でも、最後の `api` が消えて `http://localhost:8080/shop/v1/orders` に送られる
- 資格情報は `use.extraHTTPHeaders` の `Authorization` に、環境変数から作った値で書く。トークンや API キーも、そのヘッダの名前で同じ場所に書く。テナントの ID など、すべての要求に要るヘッダも同じ場所に書く
- 資格情報を要求の本文の欄かクエリで受け取る API と、ログインの API でもらうトークンで呼ぶ API では、資格情報とトークンを config に書かない。読み方と入れ方は、下の「ロール」の表の、その API の行にある
- `httpCredentials` は使わない。既定では、サーバーが `WWW-Authenticate` つきの 401 を返したときにしか資格情報を送らず、`test.use` でも外せないため
- 画面の機能と同じプロジェクトに置くときは、api project の `testMatch` に API の機能のディレクトリ(`tests/e2e/<機能スラッグ>/`)を書き、画面の project の `testIgnore` に同じものを書く
- バッチの機能と同じプロジェクトに置くときも、api project と batch project の `testMatch` に、それぞれの機能のディレクトリを書く。書かないと、どのテストも両方の project で走る

### ロール

API の機能のロールは、storage-state の代わりに `extraHTTPHeaders` で表す。既定ロールの資格情報を config に書き、既定以外のロールと資格情報なしは、テストファイルの import の直後に `test.use` で宣言する。`test.use` の `extraHTTPHeaders` は config の値と混ざらず、まるごと置き換わる。テナントの ID など、ほかに要るヘッダも並べて書く。資格情報を本文の欄かクエリで受け取る API と、ログインの API でもらうトークンで呼ぶ API は、表の、その API の行のとおりにする。

| 最初の Given | テストファイルの宣言 |
|---|---|
| 管理者の資格情報で呼ぶ | 下の例のように、`extraHTTPHeaders` を管理者の資格情報に替える |
| 資格情報なしで呼ぶ | `extraHTTPHeaders` から `Authorization` だけを外す。ほかに要るヘッダが無ければ `test.use({ extraHTTPHeaders: {} });` |
| ロールの記述が無い | 何も書かない(既定ロール) |
| 資格情報を本文の欄かクエリで受け取る API の、どのロールでも | 何も書かない(ロールは `test.use` でなく、テストがどの環境変数から資格情報を読むかで表す)。テストの本文の最初の Given の句の下で、そのロールの環境変数から読み、要求ごとにその欄に入れる。Given の準備の呼び出しも、本文の Given の句の下で、同じ資格情報を入れて送る(`beforeEach` では送らない)。資格情報なしのテストでは、その欄を送らず、Given は表の下の文のとおり DB で確かめる |
| ログインの API でもらうトークンで呼ぶ API の、どのロールでも | 何も書かない。テストの本文の最初の Given の句の下で、そのロールの環境変数の資格情報でログインの API を呼び、返ったトークンを、要求ごとの `headers` に入れる。Given の準備の呼び出しも、同じトークンで、本文の Given の句の下で送る(`beforeEach` と config ではもらわない。テストごとに新しいトークンにすれば、数分で切れるトークンでも 1 つのテストの中では切れないため)。資格情報なしのテストでは、ログインの API を呼ばない |

資格情報なしのテストで、Given を API で決められないとき(資格情報が外れているため)は、ベースラインの値を DB で確かめる形にする。

```ts
// 既定以外のロール(管理者)。資格情報は環境変数 E2E_API_ADMIN_USER と E2E_API_ADMIN_PASSWORD で受け取る
test.use({
  extraHTTPHeaders: {
    Authorization: `Basic ${Buffer.from(`${process.env.E2E_API_ADMIN_USER}:${process.env.E2E_API_ADMIN_PASSWORD}`).toString('base64')}`,
  },
});
```

### データ初期化

`e2e:reset-data` は、DB をベースライン状態に戻す。API がファイルを読み書きするときは、その置き場も戻す。初期化スクリプトの置き場と書き方は、[batch.md](batch.md) の「データ初期化」と同じ。

### seed は作らない

`tests/fixtures.ts`、`tests/seed.spec.ts`、`tests/auth.setup.ts` は、API だけのプロジェクトでは作らない。資格情報は config の `extraHTTPHeaders` か要求の欄で付けるので、storage-state も作らない。setup.md の「7. 動作確認」の代わりに、`npm run e2e:reset-data` の後で API を 1 つ手で呼び(`curl` など。資格情報は環境変数から渡す)、状態のコードと本文が読めること、資格情報が通ること、DB に接続して件数が読めることを確かめる。

## defining の読み替え

### 全体調査は、API の一覧から始める

defining.md の「1. 初回のみ: 全体調査と機能マップ」の、seed に attach して一巡する部分は、API の一覧(OpenAPI の定義、ルートの定義、参考資料)を読むことに読み替える。機能の案は、利用者から見て 1 つの業務になる操作(注文を作る、支払いを記録する)を 1 機能にする。同じものを読み書きする API をまとめるかどうかと、画面の機能が同じ操作を持つときに API でも確かめるかどうかは、確認したいことに書いてユーザーに聞く。API が多く、候補が長くなるときは、[batch.md](batch.md) の「全体調査は、ジョブの一覧から始める」と同じく、まとまりごとに 1 つの候補にまとめ、`sources` に中の API を並べてよい。

### 探索は、API を手で呼んで観察する

seed への attach の代わりに、ベースライン状態から API を実際に呼ぶ(`curl` など。資格情報は環境変数から渡し、コマンドに値を書かない)。呼び出すたびに、次の呼び出しの前に下の 4 つを読み、表のように 1 行に記録する。断られる呼び出しが続くときも、まとめて読まない。シナリオ候補の Then には、ここで観測した値だけを書く。

1. 状態のコード
2. 応答の本文の欄(作られたデータの ID、値、エラーのコードと文言)
3. 業務テーブルの変化(件数と、変わった行)
4. ログのエラーの行。「読めない」としてよいのは、ログの出力先に届かないときだけ。そのときは表の全部の行に「読めない」と書き、届かない理由を 1 回だけ書く

| 呼び出し | 状態のコード | 応答の本文の欄 | 業務テーブルの変化 | ログのエラーの行 |
|---|---|---|---|---|
| 正しい要求(`PUT /items/{id}`) | 200 | `id` が 7 | 1 行が変わった(id 7) | 無い |
| 必須の欠け | 400 | `errors[0].code` が `item.qty.required` | 変わらない | `App.*` の WARN が 1 行 |
| 無い ID | 404 | `errors[0].code` が `item.not.found` | 変わらない | 無い |

1 つの機能につき、少なくとも次の呼び出しを試す。試せなかったものは疑問点にする。当てはまらない呼び出しは、理由を記録して飛ばす。

- 正しい要求
- 入力の検査で断られる要求(必須の欠け、形式の誤り、範囲の外の値)
- 業務の決まりで断られる要求(対象の状態や日付が合わない)
- 認証で断られる要求(資格情報なし、権限の無いロール)
- 無い対象への要求(無い ID)
- 同じ要求をもう一度(二重に登録されるか、断られるか)

日付の入った結果(応答の日付の欄、行の日付)は、どの日付と同じかも控える(アプリの「今日」、そこから決まる別の日付、OS や DB の時計)。

状態のコード、本文、データが互いに食い違うとき(成功の状態のコードなのにデータが変わらない、など)は、どれが正しいかを決めずに疑問点にする。食い違った項目は Then に書かない。ユーザーがバグと確定したら、conventions.md の「既知バグ」で記録する。

### シナリオの書き方

- Given に、テーブルの状態、日付、ロールを書く。ロールは最初の Given で表す。書き方は、conventions.md の「ロール(認証状態)の規約」と、上の「ロール」の表に従う
- 日付は、[batch.md](batch.md) の「シナリオの書き方」と同じく、アプリの「今日」を決められて、前の日付に設定し直しても壊れないときは Given で決めて固定で書く
- 準備に API を呼ぶとき(作ってから更新する、など)は、その呼び出しを Given に書く
- When は、API の呼び出しを 1 つだけ書く。何日もまたぐ流れの When は、[time.md](time.md) の「3. シナリオの書き方」に従う。メソッドとパスが分かるように書く
- Then と検証の And に、状態のコード、応答の本文の欄、エラーのコードを 1 つずつ書く。状態のコードだけのシナリオにせず、データ(テーブル)の結果を 1 つ以上入れる。断られる要求では、データが変わっていないことを書く
- Scenario Outline 以外の句に `<…>` を書かない(Examples の引数に見えるため)。パスの中の変数は `{id}` のように書く

```gherkin
Rule: REQ-007 WHEN 注文の支払いを API で送った, the 受注システム SHALL 注文の残りの額を支払いの額だけ減らす

  @REQ-007-1
  Scenario: REQ-007-1 残りの額と同じ額を支払うと、注文が支払い済みになる
    Given 額 900 の注文が 1 件ある
    When 支払いの API(POST /shop/api/v1/orders/{id}/payments)に額 900 を送る
    Then 応答の状態のコードが 200 になる
    And 応答の本文に、作られた支払いの ID がある
    And 注文テーブルの、その注文の残りの額が 0 になる
    And 注文テーブルの、その注文の状態が PAID になる

Rule: REQ-008 IF 注文の残りの額より多い額の支払いを API で送った, THEN the 受注システム SHALL 支払いを断る

  @REQ-008-1
  Scenario: REQ-008-1 残りの額より多い額の支払いは 422 で断られる
    Given 額 900 の注文が 1 件ある
    When 支払いの API(POST /shop/api/v1/orders/{id}/payments)に額 1000 を送る
    Then 応答の状態のコードが 422 になる
    And 応答の本文のエラーのコードが payment.amount.exceeds.balance になる
    And 注文テーブルの、その注文の残りの額が変わらない
```

### feature-map

API だけの機能には `"entry": "api"` を書く。照合ツールは値が `batch` か `api` かだけを確かめ、集計には使わない。エージェントが、どの読み替えを使うかを決めるために読む。`summary`、`includes`、`excludes` は、画面と操作の言葉の代わりに、API の入口(メソッドとパス)、入力、結果の言葉で書く。

## generating の読み替え

playwright-cli の実演の代わりに、探索と同じように API を実際に呼んで観測した値を使う。観測していない状態のコード、欄、文言、件数をテストに書かない。「シナリオ 1 件の手順」は次のとおり。

1. `npm run e2e:reset-data` でベースライン状態にする
2. Given のとおりにデータを用意し、When の API を手で呼んで、Then の各句の値を観測する(探索で同じ呼び出しを済ませていれば、その記録を使う)
3. テストファイルを `tests/e2e/<機能スラッグ>/<シナリオ ID>-<シナリオスラッグ>.spec.ts` に書き出す
4. 書き出したテストを単体で実行し、green を確かめる。続けて、実行の後にベースライン状態へ戻っていることを、[batch.md](batch.md) の「generating の読み替え」の手順 4 と同じ方法で確かめる

### テストコードの決まり

[test-code-rules.md](test-code-rules.md) の「1. テストは 1 ファイルで完結させる」と「4. 実行とデータ」は、そのまま守る。「2. 待機とタイムアウト」と「3. ロケータ」は、次で読み替える。ヘッダ、句のコメント、test の名前と tag は conventions.md の「テストファイル」と同じ。

- `test` と `expect` は `@playwright/test` から直接 import する(seed fixture は無い)。`page` は受け取らず、`request` を受け取る
- 要求は、準備の呼び出しも含めて `request` で送る。Node の `fetch` や HTTP のライブラリは使わない。`request` の要求と応答は、ヘッダと本文ごと trace に残るため
- パスは根元から書く(`request.post('/shop/api/v1/orders')`)。ホストとポートは config の `baseURL` から付くので、テストに書かない
- 断られる要求も、そのまま呼んで状態のコードを確かめる。`failOnStatusCode: true` を付けない。付けると、4xx と 5xx の応答で例外になり、状態のコードと本文を確かめられない
- 状態のコードは `response.status()`、本文は `await response.json()` で読む。本文は、Then が言う欄だけを確かめる。時刻や作られた ID のように呼ぶたびに変わる欄があるので、本文を丸ごと比べない
- 応答の状態のコードと本文を `testInfo.attach` で添付する。Then で確かめたテーブルの行も添付する
- 作られた行は、応答で返った ID でたどる
- Given の準備の呼び出し(データを作る、アプリの日付を決める)は、`beforeEach` でも、テストの本文の Given の句の下でもよい(資格情報を本文の欄かクエリで受け取る API と、ログインの API でもらうトークンで呼ぶ API は、「ロール」の表の、その API の行のとおり)。作ったデータは `afterEach` で消す。`afterEach` で使う ID は、ファイルの先頭の変数に入れる
- DB の読み方、「変わっていない」の確かめ方、「今日」の読み方、データの投入と後片づけは、[batch.md](batch.md) の「テストコードの決まり」と同じ
- タイムアウトは config の値を使う。`test.setTimeout()` と、要求の `{ timeout: ... }` で上書きしない
- trace と HTML レポートには、要求のヘッダ(認証のヘッダを含む)、URL(クエリを含む)、本文が残る。テスト用の資格情報だけを使う

### 例

```ts
// feature: features/order-payment.feature
// scenario: REQ-007-1 残りの額と同じ額を支払うと、注文が支払い済みになる
import { test, expect } from '@playwright/test';
import { Client } from 'pg';

let db: Client;
let orderId: number | undefined;

test.beforeEach(async () => {
  orderId = undefined;
  db = new Client({ connectionString: process.env.E2E_DATABASE_URL });
  await db.connect();
});

test.afterEach(async () => {
  // テストが作った注文と支払いを消す
  if (orderId !== undefined) {
    await db.query('DELETE FROM payment WHERE order_id = $1', [orderId]);
    await db.query('DELETE FROM orders WHERE id = $1', [orderId]);
  }
  await db.end();
});

test('REQ-007-1 残りの額と同じ額を支払うと、注文が支払い済みになる', { tag: '@REQ-007-1' }, async ({ request }, testInfo) => {
  // Given: 額 900 の注文が 1 件ある
  const created = await request.post('/shop/api/v1/orders', { data: { customerId: 1, amount: 900 } });
  expect(created.status()).toBe(201);
  orderId = (await created.json()).id;
  // When: 支払いの API(POST /shop/api/v1/orders/{id}/payments)に額 900 を送る
  const response = await request.post(`/shop/api/v1/orders/${orderId}/payments`, { data: { amount: 900 } });
  const body = await response.json();
  await testInfo.attach('response', { body: JSON.stringify({ status: response.status(), body }, null, 2), contentType: 'application/json' });
  // Then: 応答の状態のコードが 200 になる
  expect(response.status()).toBe(200);
  // And: 応答の本文に、作られた支払いの ID がある
  expect(body.paymentId).toEqual(expect.any(Number));
  // And: 注文テーブルの、その注文の残りの額が 0 になる
  const { rows } = await db.query('SELECT balance::int AS balance, status FROM orders WHERE id = $1', [orderId]);
  await testInfo.attach('orders', { body: JSON.stringify(rows, null, 2), contentType: 'application/json' });
  expect(rows[0].balance).toBe(0);
  // And: 注文テーブルの、その注文の状態が PAID になる
  expect(rows[0].status).toBe('PAID');
});
```

断られる要求(呼び出しと確認の部分。注文は上と同じように Given で作る):

```ts
  // When: 支払いの API(POST /shop/api/v1/orders/{id}/payments)に額 1000 を送る
  const before = await db.query('SELECT balance::int AS balance FROM orders WHERE id = $1', [orderId]);
  const response = await request.post(`/shop/api/v1/orders/${orderId}/payments`, { data: { amount: 1000 } });
  const body = await response.json();
  await testInfo.attach('response', { body: JSON.stringify({ status: response.status(), body }, null, 2), contentType: 'application/json' });
  // Then: 応答の状態のコードが 422 になる
  expect(response.status()).toBe(422);
  // And: 応答の本文のエラーのコードが payment.amount.exceeds.balance になる
  expect(body.errors.map((e: { code: string }) => e.code)).toEqual(['payment.amount.exceeds.balance']);
  // And: 注文テーブルの、その注文の残りの額が変わらない
  const after = await db.query('SELECT balance::int AS balance FROM orders WHERE id = $1', [orderId]);
  expect(after.rows).toEqual(before.rows);
```

## running の読み替え

- 全体実行の前に、API のアプリが動いていて、config の `baseURL` に届くことを確かめる。止まっていれば、起動をユーザーに依頼するか、決めてある手順で起動する
- 「1. データ初期化」から「5. 報告」はそのまま行う。`--trace on` も付ける(要求と応答が、テストの各ステップと一緒に trace に残る)
- `evidence/<実行ID>/summary.md` の対象環境に、アプリの版(コミットか配布物の版)、API の URL、アプリの「今日」、タイムゾーンを書く。アプリの「今日」は、アプリが自分で持つ日付があればそれ、無ければ DB の今日の日付。テストが時計を進めるときは、[time.md](time.md) の「4. 進めた後」の「今日」の箇条にある場所から読む

## 失敗の診断

playwright-cli の Heal の代わりに、次の順で観察する。処置は SKILL.md の「失敗と不整合の扱い」に従う。失敗したテストを、再実行の繰り返しで通そうとしない。

1. HTML レポートで、失敗したテストの添付(応答、テーブルの行)と、trace の要求と応答を読む。HTML レポートを開けないときの添付の読み方は、[batch.md](batch.md) の「失敗の診断」1 と同じ
2. `npm run e2e:reset-data` の後、テストと同じ Given を用意して同じ要求を手で呼び、探索と同じ 4 つを観察する
