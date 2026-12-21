# テストコード規律(test-code-rules)

E2E テストのコードを書く・直す・レビューするときは、局面(generating、失敗の修復、ユーザーからの直接の依頼)を問わずこの規則に従う。ID・tag・既知バグの書き方は [conventions.md](conventions.md) の「テストファイル」。

バッチ処理(ジョブ)と API のテストでは、1 と 4 をそのまま守り、2 と 3 と seed fixture の部分を [batch.md](batch.md) と [api.md](api.md) の「テストコードの決まり」で読み替える。時計を進めるテストでは、[time.md](time.md) も合わせて読む。

## 1. テストは 1 ファイルで完結させる

操作、アサーション、シナリオ固有のデータ投入と削除は、各テストファイルの中に直接書く。似たコードが複数のファイルに重複してよい。ファイルの外に置いて複数のテストで使うのは、次の 3 つだけ:

1. seed fixture(`tests/fixtures.ts`。中身はナビゲーションと認証状態の適用だけ)。fixture はこれ以外に作らない
2. Playwright 設定と storage-state(`playwright.config.ts`、`playwright/.auth/`)
3. データ初期化の npm script(`e2e:reset-data`)

ヘルパーやユーティリティのファイル(`helpers.ts`、`utils.ts`)、Page Object Model、独自の待機ラッパー・リトライ・アサーション関数・レポータ・ランナーは作らない。

- ファイル先頭の `test.use({ storageState })` によるロール宣言は使ってよい。API の機能では、`test.use({ extraHTTPHeaders })` によるロール宣言も使ってよい。書き方は [api.md](api.md) の「ロール」。`test.use` はロール宣言にだけ使い、timeout や viewport の上書きには使わない
- 同じ値の同じ準備(データの投入)が 3 つ以上のテストファイルにあるときは、ヘルパーを作らず、そのファイルの数、準備の行数、1 回の準備にかかる秒数を示して、その準備をベースラインに入れるかをユーザーに聞く。値の違う準備はベースラインで置き換えられないので、数えない。ベースラインの中身はユーザーが決める
- その準備をベースラインに入れると決まったら、ベースラインを作る手順([setup.md](setup.md) の「2. ユーザーへの質問」3)に足して `baseline_data` を書き直し、全体を実行する。ほかの機能のテストの件数や値が変わることがあるため
- テストがベースラインに入れた行を書き換えるときは、`afterEach` で戻す。戻し方は [batch.md](batch.md) の「テストコードの決まり」の、控えて戻す形か、DB を丸ごと戻す形にする
- 照合ツール `scripts/e2e-trace.mts` はリポジトリ側のツールで、この制限の対象外。テストから import したり、テスト用ヘルパーに転用したりしない

## 2. 待機とタイムアウト

- 待機は Playwright の auto-waiting と web-first assertion(`await expect(locator).toBeVisible()` など)に任せる。`page.waitForTimeout()` と `waitForLoadState('networkidle')` は書かない
- タイムアウトは config の値を使う。`test.setTimeout()` や `{ timeout: ... }` で上書きしない
- タイムアウトが出たら、値を伸ばさずに attach して実際の状態を観察し(playwright-cli スキルの test-generation リファレンス「3. Heal」)、原因を確かめてから直す

## 3. ロケータ

ロケータは playwright-cli の実演で出力されたものを使う。CSS セレクタや XPath(`page.locator('#id')`、`page.locator('div > span')`)を自分で書かない。

## 4. 実行とデータ

- `retries` と `workers` をエージェントは増やさない(新規セットアップの既定は retries 0 / workers 1。既存プロジェクトに設定があればそれに従う)。flaky なテストや失敗したテストを、retry や再実行の繰り返しで通そうとしない
- `npx playwright test` に `--reporter` を付けない。単体や要件を指定した実行でも同じ。付けると config のレポータが置き換わって json レポータが外れ、`test-results/results.json` が前の実行のままになるので、照合ツールが古い結果を読む
- シナリオ固有のデータは同じファイルの `beforeEach` で投入し、`afterEach` で削除する。他のテストが作ったデータに依存しない
- URL は `baseURL` 基準の相対パスで書く(`page.goto('/products')`、`request.post('/api/...')`)。絶対 URL を書かない
- `baseURL` には、スキームとホストとポートだけを書く(`http://localhost:3000`)。パスは、アプリの根元のパスも含めて、`/` で始めてテストに書く。`baseURL` にパスを書くと、テストのパスとつなぐときにそのパスが消える。`baseURL` が `http://localhost:3000/app` のとき、`page.goto('/products')` は `http://localhost:3000/products` を開く。既存のプロジェクトで config の `baseURL` にパスがあるときは、[conventions.md](conventions.md) の冒頭のとおり既存の設定を優先し、既存のテストのパスの書き方にそろえる

## 違反に気づいたら

この規則に反するコードを書いた、または書こうとしていると気づいたら、その変更を捨て、playwright-cli スキルの「3. Heal」の観察(attach → snapshot / console / requests)からやり直す。
