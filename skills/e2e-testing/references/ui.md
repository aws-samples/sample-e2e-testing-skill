# 画面のテスト(ui)

画面の機能(feature-map の `entry` が `ui`)に固有の手順と決まり。共通の手順([setup.md](setup.md)、[defining.md](defining.md)、[generating.md](generating.md)、[running.md](running.md))と合わせて読む。API の機能は [api.md](api.md)、バッチの機能は [batch.md](batch.md) に、同じ見出しの並びで書いてある。

画面のテストは、利用者がブラウザで行う一連の業務の操作を、画面から始めて結果が画面に表れるまで通して確かめる。テストは利用者と同じようにブラウザの画面を操作し、画面に表れた結果で合否を判断する。バックエンドとつながない画面部品のテストは扱わない。

## 対象にする機能

- ブラウザで操作する画面の機能を対象にする
- 時計を進める流れで、画面の句が 1 つでもあるものも、画面の機能にする([time.md](time.md) の「3. シナリオの書き方」)
- 本物の DB をつないだ、壊してよい検証環境で動かす

## 前提条件

画面の機能を扱うときは、SKILL.md の「前提条件」の Node.js に加えて、次を確かめる。

- playwright-cli スキルが使えること。ブラウザ操作、テストのデバッグ実行(`--debug=cli` / attach)、コード生成は playwright-cli スキルの手順で行い、本スキルには書かない
- playwright-cli コマンドが動くこと

```bash
playwright-cli --version               # playwright-cli コマンドが動くか
npx playwright cli --version           # playwright-cli が無いときは、こちらで確かめる
```

- playwright-cli が無ければ導入を案内する。CLI は `npm i -g @playwright/cli@latest`、スキルは `npx skills add microsoft/playwright-cli --skill playwright-cli -g -a kiro-cli claude-code codex -y`。このコマンドは Kiro・Claude Code・Codex にスキルを配置し、使わないエージェントは `-a` から外してよい
- playwright-cli は、既定で Chrome を使う。Chrome が無い機械では、`playwright-cli install-browser chrome` で入れる
- playwright-cli は `file:` の URL を開けない(`Access to "file:" protocol is blocked.` で止まる)。手元の HTML を開くときは、127.0.0.1 で待ち受ける HTTP のサーバーを立て、その URL を開く
- Playwright ワークスペースが無いときの作り方は、[setup.md](setup.md) の「1. 前提条件とワークスペースの確認」にある

## setup

### ユーザーへの質問に足すこと

[setup.md](setup.md) の「2. ユーザーへの質問」のほかに、画面の機能で足す質問は無い。ログインの有無とロールは、その 2 で聞く。

### config

画面の機能は、ブラウザの project(`chromium`)で実行する。新規セットアップでは、`npm init playwright@latest` が生成した config を、次の内容で丸ごと置き換える([conventions.md](conventions.md) の「playwright.config(新規セットアップ時)」)。

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 30_000,
  expect: { timeout: 5_000 },
  fullyParallel: false,
  retries: 0,   // エージェントは増やさない
  workers: 1,   // エージェントは増やさない
  reporter: [
    ['html', { open: 'never' }],
    ['json', { outputFile: 'test-results/results.json' }],  // 照合ツールが読む
  ],
  use: {
    baseURL: 'http://localhost:3000',  // テストのコードの中で、対象のスキーム、ホスト、ポートはここにだけ書く。パスは書かない。2 つ目の入口は time.md に従う
    actionTimeout: 5_000,
    trace: 'retain-on-failure',
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        storageState: 'playwright/.auth/user.json',  // 既定ロール
      },
      dependencies: ['setup'],  // ファイルを絞って実行しても setup が先に走る
    },
  ],
});
```

認証が無いアプリでは `setup` project、`storageState`、`dependencies` を削り、`chromium` project だけにする。

### ロールと資格情報

- ロールごとの認証状態は `playwright/.auth/<ロール>.json` に置く。`tests/auth.setup.ts` が setup project として毎回作り直す
- 既定ロールを 1 つ決め、config の `use.storageState` に指定する。何も宣言しないテストは既定ロールで走る
- 既定以外のロールと未認証は、テストファイルの import の直後に `test.use` で宣言する
- .feature の最初の Given と、テストファイルの宣言は、次のように 1 対 1 に対応させる:

| 最初の Given | テストファイルの宣言 |
|---|---|
| 管理者としてログインしている | `test.use({ storageState: 'playwright/.auth/admin.json' });` |
| ログインしていない | `test.use({ storageState: { cookies: [], origins: [] } });` |
| ロールの記述が無い | 何も書かない(既定ロール) |

ログインが要る場合は、Playwright 標準の setup project 方式で、ロールごとの認証状態を `playwright/.auth/<ロール>.json` に保存する(config 側の設定は上の「config」に含まれる)。ログイン用のヘルパー関数は作らない。

```ts
// tests/auth.setup.ts — ロールごとに 1 つの setup テスト
import { test as setup } from '@playwright/test';

setup('一般ユーザーとして認証', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('メールアドレス').fill(process.env.E2E_USER_EMAIL!);
  await page.getByLabel('パスワード').fill(process.env.E2E_USER_PASSWORD!);
  await page.getByRole('button', { name: 'ログイン' }).click();
  await page.waitForURL('/dashboard');  // ログイン完了を示す安定した条件で待つ
  await page.context().storageState({ path: 'playwright/.auth/user.json' });
});

setup('管理者として認証', async ({ page }) => {
  // 同様に playwright/.auth/admin.json へ保存
});
```

`fill` で入れた値は、HTML レポートの手順の名前と trace にそのまま残る。資格情報の渡し方と、証跡を人に渡す前の確かめ方は、[setup.md](setup.md) の「5. 資格情報と証跡」に従う。

### データ初期化

[setup.md](setup.md) の「3. データ初期化の npm script」のとおりにする。画面の機能で足すことは無い。

### 動作確認

#### seed の作成

seed は、シナリオの出発点を作る fixture と、ロールごとの空テストからなる。

```ts
// tests/fixtures.ts
import { test as baseTest } from '@playwright/test';
export { expect } from '@playwright/test';

export const test = baseTest.extend({
  page: async ({ page }, use) => {
    await page.goto('/');  // baseURL 基準。認証状態は config または test.use の storageState で適用済み
    await use(page);
  },
});
```

```ts
// tests/seed.spec.ts — ロールごとに 1 つの空テスト
import { test } from './fixtures';

test.describe('一般ユーザー', () => {
  // 既定ロール: config の storageState をそのまま使う
  test('seed', async ({ page }) => {});
});

test.describe('管理者', () => {
  test.use({ storageState: 'playwright/.auth/admin.json' });
  test('seed', async ({ page }) => {});
});

test.describe('未認証', () => {
  test.use({ storageState: { cookies: [], origins: [] } });
  test('seed', async ({ page }) => {});
});
```

- ロールが 1 つで認証機能もテストしないなら、describe を使わずに `test('seed', ...)` を 1 つだけ置く。認証が無いアプリも同じ
- アプリが根元のパスの下にあるとき(`http://localhost:3000/app/` など)は、fixture の `page.goto` にそのパスを書く(`page.goto('/app/')`)
- seed に入れてよいのは、ナビゲーションと認証状態の適用だけ。シナリオ固有のデータ投入は各テストファイルに書く

#### seed の実行

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/seed.spec.ts
```

setup project が先に走って全ロールの storage-state ができ、全ロールの seed が green なら完了。続けて、下の手順で attach できることを確かめる。カバレッジ計測を使う場合は、[coverage.md](coverage.md) の「初回の動作確認」も行う。

#### seed への attach 定型

探索(defining)と実演(generating)では、ブラウザを必ずこの手順で開く。素の `playwright-cli open` で開くブラウザには storageState も baseURL も適用されず、テストと同じ条件で観察できないので使わない。

1. 対象ロールを `-g` で指定し、バックグラウンドで起動する(ロールが 1 つなら `-g` は要らない):

   ```bash
   PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/seed.spec.ts -g "<ロール名>" --debug=cli
   ```

2. 認証がある場合は、先に setup テスト(auth.setup.ts)がロールごとに順にポーズする。表示されたセッション名に attach して resume し、認証を終わらせる。`-g` でロールを絞っても setup は全ロール分走る
3. 次に seed テストが別のセッション名でポーズするので、そちらに attach し直す
4. ポーズ位置は fixture 適用前(about:blank)。step-over を 1 回行うと seed fixture が走り、出発点(そのロールで認証済み、トップページ表示)に着く
5. 作業が終わったら、バックグラウンドのテストを止める。止めるのは、`playwright test` を動かす親のプロセスで、その子(テストの worker、ブラウザ)ごと止める
   - プロセスのグループに合図を送る(Linux と macOS で、グループの番号に `-` を付けて `kill` に渡す)のは、起動のときに `setsid` で新しいグループにしたときだけにする。ほかのとき(グループの番号が自分の shell のグループと同じときも)は、一覧で親と子の番号を確かめ、番号ごとに送る
   - Windows では、一覧で確かめた親の番号を `taskkill /pid <番号> /T /F` に渡す。子も一緒に止まる
   - 起動したときに控えた番号は親でないことがあるので、プロセスの一覧で親を確かめてから止める。止めた後に、子のプロセスが残っていないかを一覧で見る
   - `afterEach` で初期化するテストのデバッグ実行(Heal の `--debug=cli` など)を止めたときは、初期化が途中で切れていることがあるので、初期化をやり直す。時計を進めるテストでは、[time.md](time.md) の「5. 戻し方」の 1 から 4 を行う。ほかのテストでは、`npm run e2e:reset-data` をやり直す。どちらの場合も、初期化の終了コードが 0 であることと、アプリが要求に応えることを確かめる

## defining

### 全体調査

[defining.md](defining.md) の「1. 初回のみ: 全体調査と機能マップ」の一巡は、既定ロールの seed に attach し(上の「seed への attach 定型」)、主要な画面・ナビゲーション・操作を一巡する。ロールが複数あれば、他のロールの seed でも一巡してロールによる違いを洗い出す。探索が終わったら、バックグラウンドのテストを止める。止め方は、「seed への attach 定型」5 に従う。

### 探索

seed に attach して対象機能を実際に操作する。ロールで挙動が変わる箇所は、そのロールの seed に attach し直して確かめる。ログイン・ログアウトなど認証そのものを調べるときは「未認証」の seed に attach する。attach した後にログアウトするなどして状態を変えてよい(seed から始めるのは、テストと同じ実行条件で観察するため)。

探索で観測できた完了条件(画面遷移、表示文言、要素の出現)は、シナリオ候補の Then まで書く。

### シナリオの書き方

- ロールは最初の Given で表す。書き方は、上の「ロールと資格情報」の表に従う
- 書き方の決まりは [conventions.md](conventions.md) の「Gherkin 規約」。画面の機能の例はその節にある

### feature-map

画面の機能には `"entry": "ui"` を書く。`summary`、`includes`、`excludes` は、画面と操作の言葉で書く。

## generating

確定した .feature のシナリオを、素の Playwright テストにする。CLI での実演、コード生成、アサーション追加の方法は playwright-cli スキルの test-generation リファレンスに従う。

- ステップはすべて playwright-cli で実際に操作し、出力されたコードを使う。snapshot を見ずにロケータを書かない

### シナリオ 1 件の手順

1. 最初の Given からロールを読み、そのロールの seed に attach する(上の「seed への attach 定型」。`-g "<ロール名>"` で指定)
2. Given → When → Then を 1 句ずつ CLI で実演し、生成されたコードを集める
3. テストファイルを `tests/e2e/<機能スラッグ>/<シナリオ ID>-<シナリオスラッグ>.spec.ts` に書き出す(名前の決まりは [conventions.md](conventions.md) の「命名規則」)。既定以外のロールと未認証のシナリオでは、実演に使った seed と同じ storageState を `test.use` で宣言する
4. セッションを閉じ、バックグラウンドのテストを止める。止め方は、上の「seed への attach 定型」5 に従う
5. 書き出したテストを単体で実行し、green を確かめる:

   ```bash
   PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/e2e/<機能スラッグ>/<シナリオ ID>-<シナリオスラッグ>.spec.ts
   ```

   失敗したら、playwright-cli スキルの test-generation リファレンス「3. Heal」の手順でそのテストを `--debug=cli` で起動して attach し、観察してから SKILL.md の「失敗と不整合の扱い」に従う。green になってから次のシナリオに進む

### テストコードの決まり

[test-code-rules.md](test-code-rules.md) の全部の節に加えて、次を守る。

- 待機は Playwright の auto-waiting と web-first assertion(`await expect(locator).toBeVisible()` など)に任せる。`page.waitForTimeout()` と `waitForLoadState('networkidle')` は書かない
- タイムアウトが出たら、値を伸ばさずに attach して実際の状態を観察し(playwright-cli スキルの test-generation リファレンス「3. Heal」)、原因を確かめてから直す
- ロケータは playwright-cli の実演で出力されたものを使う。CSS セレクタや XPath(`page.locator('#id')`、`page.locator('div > span')`)を自分で書かない

### 例

```ts
// feature: features/login.feature
// scenario: REQ-001-1 正しい資格情報でログインできる
// 引用元: docs/requirements.md > 3.2 認証
import { test, expect } from '../../fixtures';

// Given: ログインしていない
test.use({ storageState: { cookies: [], origins: [] } });

test('REQ-001-1 正しい資格情報でログインできる', { tag: '@REQ-001-1' }, async ({ page }) => {
  // And: ログインページを表示している
  await page.goto('/login');
  // When: 正しいメールアドレスとパスワードを入力して送信する
  await page.getByLabel('メールアドレス').fill('user@example.com');
  await page.getByLabel('パスワード').fill('correct-password');
  await page.getByRole('button', { name: 'ログイン' }).click();
  // Then: ダッシュボードに「ようこそ」と表示される
  await expect(page.getByRole('heading', { name: 'ようこそ' })).toBeVisible();
});
```

## running

[running.md](running.md) の手順を、そのまま行う。画面の機能で足すことは無い。

## 失敗の診断

失敗一覧は [running.md](running.md)(データ初期化付き)で取る。診断は 1 件ずつ、playwright-cli スキルの test-generation リファレンス「3. Heal」の手順で attach して行う(Heal の全実行は使わない)。処置は SKILL.md の「失敗と不整合の扱い」に従う。失敗したテストを、再実行の繰り返しで通そうとしない。

## coverage

[coverage.md](coverage.md) の手順のうち、画面の機能で決めること。API の機能は [api.md](api.md)、バッチの機能は [batch.md](batch.md) の「coverage」に、同じ見出しの並びで書いてある。

### 計測するプロセス

画面の要求に応えるアプリのプロセスを、`coverage.start` で計測付きで起動する。

### 到達を数える起点

画面の要求を受けるハンドラ(コントローラ、ビュー、ルートの定義)。`scope` には、このハンドラと、そこから呼ぶ業務のコードを入れる。

### 初回の動作確認で動かすもの

`baseURL` を 1 回開く(curl でよい)。
