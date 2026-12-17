# 環境準備(setup)

バッチ処理(ジョブ)の機能では、[batch.md](batch.md) の「前提条件の読み替え」と「setup の読み替え」を合わせて読む。API だけの機能では、[api.md](api.md) の同じ 2 つの節を合わせて読む。

## 1. 前提条件とワークスペースの確認

```bash
node --version                         # 22.18 以上か(テストを実行する機械で)
playwright-cli --version               # playwright-cli コマンドが動くか
npx playwright cli --version           # playwright-cli が無いときは、こちらで確かめる

# Playwright ワークスペースか(どちらかが通れば OK)
ls playwright.config.*
npx --no-install playwright --version
```

- playwright-cli が無ければ導入を案内する。CLI は `npm i -g @playwright/cli@latest`、スキルは `npx skills add microsoft/playwright-cli --skill playwright-cli -g -a kiro-cli claude-code codex -y`。このコマンドは Kiro・Claude Code・Codex にスキルを配置し、使わないエージェントは `-a` から外してよい
- Node.js が古いときは SKILL.md の「前提条件」に従う
- Playwright ワークスペースが無ければ `npm init playwright@latest` で作る。選択肢はユーザーに任せる(TypeScript とテストディレクトリ `tests` を勧める)。作ったら次を行う:
  - `playwright.config.ts` を [conventions.md](conventions.md) の「playwright.config 推奨値(新規セットアップ時)」で丸ごと置き換え、`baseURL` を対象環境の URL のスキームとホストとポートにする。アプリの根元のパス(`/app` など)は `baseURL` に含めず、テストのパスに書く
  - 生成されたサンプル(`tests/example.spec.ts`、`tests-examples/`)を消す
  - [conventions.md](conventions.md) の「.gitignore 必須項目」と「.gitattributes 必須項目」を追加する
- 既存の config があるときは [conventions.md](conventions.md) 冒頭の優先関係に従う
- Windows(PowerShell)で実行するときは、スキルの文書にあるコマンドを次のように読み替える:
  - 環境変数を前に置くコマンド(`PLAYWRIGHT_HTML_OPEN=never npx playwright test …`)は、`$env:PLAYWRIGHT_HTML_OPEN='never'; npx playwright test …` のように `$env:名前='値';` を前に置く形にする。同じシェルのセッションでは 1 回設定すればよい
  - `mkdir -p` は `-p` を外す(PowerShell の `mkdir` は親のディレクトリも作る)
  - `npm` / `npx` が「このシステムではスクリプトの実行が無効になっているため…」のエラーで止まるときは、`npm.cmd` / `npx.cmd` を使う。PowerShell の実行ポリシーは変えない(変える必要があるなら、ユーザーの了承を得る)
- テストのファイルを書く機械と、テストを実行する機械が違うときは(リモートの環境で実行する、など)、次のようにする:
  - ファイルの正は、書く機械に 1 つだけ置く。実行する機械には、そこから送る
  - 実行する機械で変わった物(依存を入れて変わった package.json と lock ファイルなど)は、すぐ書く機械に戻す。次に送るときに、古い物で上書きしないため
  - 生成物(`test-results/`、`evidence/`、`features/last-run.json`、`features/viewer/`)は、実行する機械で作って、書く機械に戻す。ビューアは、スキルの `viewer/build.mjs` を実行する機械に送って、そこで作る

## 2. ユーザーへの質問

次をまとめて 1 回で聞く。

1. アプリ名と対象環境
   - アプリ名: 要件文の `the <アプリ名> SHALL …` に使う名前(例: `会員サイト`)。`features/feature-map.json` の `app` に記録する(`features/feature-map.json` は defining で作るので、それまで控えておく)
   - テスト対象の URL、ローカル開発サーバーか専用のテスト環境か、起動方法
   - 探索とデータ初期化で中身を壊してよい環境か。本番データや共用データを含む環境なら作業を進めない
2. アカウントとロール
   - ログインが要るか。テスト用アカウントの資格情報は環境変数名で受け取り、値をチャットや config に書かない
   - ロールが複数あるか(一般/管理者など)。ロールごとにテストすべき挙動の違いがあるか
   - ロールが複数あれば、既定ロール(最も多くのシナリオが使うロール)を 1 つ決める
3. テストデータの初期化
   - 手段はどれか: 専用 API やシードスクリプトがある / DB を直接リセットできる(コマンド、docker compose など)/ 何も無い。何も無ければ「初期化スクリプトを作る」か「手動リセット運用」かをユーザーが選ぶ
   - 初期化後の状態(ベースライン状態)は空か、代表データ入りか。代表データが無ければ、ベースラインに含める方法(シードスクリプトに足すなど)をユーザーと決める。ベースラインを作る手順を新しく script にするときは、`scripts/e2e-make-baseline.mjs` に置き、npm script `e2e:make-baseline` から呼ぶ
   - テスト単位のデータ投入・削除の手段(テスト用 API / DB 直接 / UI 操作のみ)
4. 時間とアプリの中の定期の起動
   - アプリが「今日」をどこから読むか。アプリが自分で持つ日付(業務日付のテーブル、設定の日付など)か、OS か DB の時計か
   - アプリの「今日」を進める手段(日付を変える API や画面、日付を進めるジョブ、テスト用の時計の設定)と、戻す手段。アプリが自分で持つ日付なら、その日付をベースラインに入れて `e2e:reset-data` で戻し、`baseline_data` に書く。日付が DB の外(設定ファイル、環境変数)にあるときも、初期化で戻す
   - アプリの中のスケジューラが、テストの間にジョブを動かすか(数分ごとに動く定期の起動など)。動かすなら、止める手段。止めるときはベースラインで止め、止めたことを `baseline_data` に書く(本番の設定と違うため)。止め方が複数あるときは、試した止め方で次の箇条の確かめが 2 つとも通れば、その止め方を選んでよい。どちらかが外れたら、ほかの止め方を試す。ソースは裏づけに読む
   - スケジューラを止めた後の確かめ。手で起動するジョブが動くことと、定期の起動を待っても新しい実行が出ないことを確かめる。待つのは、間隔が 10 分以下のジョブのうち、いちばん長い間隔の 1 回分。10 分を超えるジョブは、待つ代わりに、止めた所(設定、状態を返す API など)で止まったことを確かめ、待たない理由を `baseline_data` に書く。待った時間と結果も `baseline_data` に書く。試す起動は、ベースラインを作った後に行い、試した後に `e2e:reset-data` で戻す
   - タイムゾーン。アプリの設定(テナントや利用者ごとの設定も)、アプリやジョブが動く所(OS、コンテナ)、テストを実行する所、DB のタイムゾーンを確かめ、その全部を、確かめた手段と一緒に `baseline_data` に書く。テナントや利用者ごとに値を持てるときは、テストが使うテナントと利用者(ロール)ごとに 1 行ずつ、値と確かめた手段を書き、既定に従うときも、従うと分かった手段を書く(例: 「テストを実行する所: UTC(`date` で確かめた)」「利用者 `<ロール>`: 既定に従う(利用者のテーブルの欄が空であることを DB で確かめた)」)。日付の変わり目を確かめないときも書く。アプリが「今日」を、自分で持つ日付でなく、OS、実行環境、DB の時計から読み、タイムゾーンがそろわないときは、アプリの日付の変わり目がどの時刻になるかを確かめる。確かめないとき(この条件に当たらないときも)は、その理由も `baseline_data` に書く
5. カバレッジ計測(任意)
   - [coverage.md](coverage.md) の工程を使うか
   - 使うなら、アプリの言語(Java / Go / Node / Python)、計測付きの起動方法(ローカルか Docker か)、起動する人(エージェントがバックグラウンドで起動 / ユーザーが起動)、ソースコードとビルド出力の場所を聞き、[coverage.md](coverage.md) の「coverage ブロック」の各項目を決める。決めた内容は `features/feature-map.json` の `coverage` に記録する(それまで控えておく)

## 3. データ初期化の npm script

決まった初期化手段を、npm script `e2e:reset-data` 1 つにまとめる(手動リセット運用なら作らない)。このスクリプトはベースライン状態に戻すもので、データを空にするものではない。ベースラインの中身は `features/feature-map.json` の `baseline_data` に記録する。

```jsonc
// package.json
{
  "scripts": {
    "e2e:reset-data": "<確定した初期化コマンド>"
  }
}
```

アプリを止めずに DB の中身を戻す初期化(テンプレートから作り直す、全部のテーブルを空にして入れ直す、など)では、アプリが DB の値を手元に持っていないか(キャッシュ、アプリの中のスケジューラの状態)と、初期化で DB の接続が切れるときは張り直せるかを、まず外から確かめる。アプリが手元に持ちそうな値の種類ごと(設定、選択肢の一覧、アプリの日付、権限、資格情報など)に 1 つずつ、次の手順で確かめる。

1. ベースラインと違う値を、画面か API で作る
2. その値で動きが変わる操作(業務の操作、ジョブの起動)をして、作った値のとおりに動くことを見る。動きが変わらなければ、まず新しい接続でもう一度する。DB に直に入れた入力を使ったなら、アプリを通して作った入力でもする。どちらかで動きが変われば、操作は替えない。これはその値をアプリが手元に持つ印なので、そのことを控えて 3 から先を続ける。どちらでも変わらなければ、ほかの操作にする
3. `npm run e2e:reset-data` で初期化する
4. 初期化が終わったらすぐに、2 と同じ操作をする。間を空けると、持ち時間のある手元の値が消えて、残っていないように見える
5. 4 で、作った値のとおりに動いた回が 1 回でもあれば、その値は手元に残る。どの回もベースラインの値のとおりなら、残らない
6. 確かめが終わったら、`npm run e2e:reset-data` で戻す

2 と 4 の操作は、次のようにする:

- 値を返すだけの API は、DB を直接読むことがあるので、動きが変わる操作の代わりにしない
- 操作に要る入力が初期化で消えるときは、入力を作る所から操作に含め、2 と 4 で同じ手順にする。入力は、アプリを通らない手段(DB に直に入れる、ファイルを置く)で作れるなら、それで作る。アプリの画面か API で作るときは、そのことを控える(その要求で、アプリが手元の値を読み直すことがあるため)
- 4 では、回ごとに、初期化の終わりから操作の終わりまでの秒を控える。比べる相手(対照)も測る。値を変えていないとき(1 の前か、6 で戻した後)に、3 と同じ初期化をし、終わったらすぐに 2 と同じ操作をして、同じく秒を控える。対照は操作ごとに 1 回でよく、同じ操作を使う値の種類で使い回す。4 の 1 回目の秒が、対照の秒の 2 倍より長いとき(初期化と操作の間に、ほかの処理が入ったとき)は、どの回も作った値のとおりに動かなくても、「残らない」と決めない。間に入った処理を外して、1 からやり直す(作った値は 3 の初期化で消えているため)。外せないときは決められないので、そのことを `baseline_data` に書き、テストでその値を変えない
- 操作の要求に、アプリが複数のプロセスで答えるときは、4 を、そのプロセスの数の 2 倍の回数する。操作が、起動ごとに新しいプロセスで動くジョブのときは、4 を 2 回する。数は、確かめの直前に、そのときに要求に答えるプロセスの数を、プロセスの一覧で数える(要求に合わせて増えることがあるため)。設定の上限が一覧の数より多いときは、両方の数を控える。要求が中継(proxy)を通り、どのプロセスに当たったかが外から分からないときは、そのことも控える。初期化は 1 回にし、終わったらすぐに続けて回す。1 回目が 4 の「すぐに」に当たり、後の回は 5 のとおり「1 回でも」で決める。回ごとに新しいプロセスで要求を送り(`curl` を回ごとに起動する、など)、新しい接続にする。同じ接続を使い回すと、同じプロセスにしか当たらないことがあるため。操作が入力の状態を変えるときは、回ごとに新しい入力を作る
- 権限は、1 でロールに許すことを変え、2 と 4 でそのロールで呼ぶ。資格情報(トークン、ログインの状態)は、1 で新しく作るか、ベースラインの物を無効にして、2 と 4 でその資格情報で呼ぶ。作った資格情報の値も、「2. ユーザーへの質問」2 の資格情報と同じく、控え、報告、コマンドの行に書かず、環境変数で渡す
- 画面も API も無い常駐の処理(キューのワーカーなど)の値は、1 で DB を変え、2 と 4 で、その処理が動かすジョブを起動して、出力(DB、ファイル、ログ)を見る
- スケジューラの状態は、2 と 4 で、「2. ユーザーへの質問」4 の、スケジューラを止めた後の確かめと同じく、定期の起動を待つ。動いていれば、新しい実行が出る。`e2e:reset-data` に再起動の手順を入れたときは、入れた後に、この確かめをもう一度する
- 動きが変わる操作が見つからない値(キャッシュの種類など、値を手元に持つかを決める設定)だけは、2 と 4 で、その値を返す API と DB の両方を読む。4 で、2 つが食い違った回が 1 回でもあれば、手元に残る値とする。食い違わなければ決められないので、そのことを `baseline_data` に書き、テストでその値を変えない

どれも手元に残らなければ、そこで止めてよい。残る値があるときだけ、設定とソースで手元に持つ所を探し、その値を消す手順か、アプリを再起動する手順を `e2e:reset-data` に入れ、その値の手順をやり直す。`afterEach` で初期化するなら、再起動より、数秒で終わる消す手順を選ぶ。この確かめのためにソースを読むのは、外の結果が出た後の裏づけと、どの操作がその値を使うかが外から分からないときだけにする。外の確かめの前に読んだ物は、SKILL.md の「読んだ物の控え」に書いてある。そのうち、この確かめか初期化の手順に使った物には、控えに、何が外から分からなかったかを書き足す。アプリの設定(キャッシュの種類など、値を手元に持つかに関わるもの)を後で変えたら、この確かめをやり直す。

## 4. 照合ツールの配置

1. スキルの `scripts/e2e-trace.mts` を、プロジェクトの `scripts/e2e-trace.mts` にコピーする(ファイル名を変えない。`tests/` の下に置かない)。ファイルの中の `export const TRACE_TOOL_VERSION = <整数>;` の行が照合ツールの版で、作業の最初に SKILL.md の「照合ツールの版の確認」でスキルの原本と比べる
2. package.json の `scripts` に `"e2e:trace": "node scripts/e2e-trace.mts"` を足す
3. `features/` に、読んだ物の控え(`reading-log.md` と `reading-log/`)のほかの物が無く、`tests/e2e/` が無い状態で次を実行し、終了コードが `0` であることを確かめる(実行に使ったツールが返す終了コードで見る):

   ```bash
   npm run e2e:trace
   ```

   型注釈の位置で `SyntaxError` が出たら Node.js が 22.18 未満なので 1 に戻る。パッケージのインストールは要らない

## 5. 認証状態(storage-state)

ログインが要る場合は、Playwright 標準の setup project 方式で、ロールごとの認証状態を `playwright/.auth/<ロール>.json` に保存する(config 側の設定は conventions.md の推奨 config に含まれる)。ログイン用のヘルパー関数は作らない。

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

資格情報は環境変数で渡す。`.env` に置くなら gitignore 済みかを確かめ、config の先頭で読み込む(`dotenv` など。既存の慣習があればそれに従う)。

## 6. seed の作成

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

## 7. 動作確認

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/seed.spec.ts
```

setup project が先に走って全ロールの storage-state ができ、全ロールの seed が green なら完了。続けて、下の手順で attach できることを確かめる。カバレッジ計測を使う場合は、[coverage.md](coverage.md) の「初回の動作確認」も行う。

### seed への attach 定型

探索(defining)と実演(generating)では、ブラウザを必ずこの手順で開く。素の `playwright-cli open` で開くブラウザには storageState も baseURL も適用されず、テストと同じ条件で観察できないので使わない。

1. 対象ロールを `-g` で指定し、バックグラウンドで起動する(ロールが 1 つなら `-g` は要らない):

   ```bash
   PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/seed.spec.ts -g "<ロール名>" --debug=cli
   ```

2. 認証がある場合は、先に setup テスト(auth.setup.ts)がロールごとに順にポーズする。表示されたセッション名に attach して resume し、認証を終わらせる。`-g` でロールを絞っても setup は全ロール分走る
3. 次に seed テストが別のセッション名でポーズするので、そちらに attach し直す
4. ポーズ位置は fixture 適用前(about:blank)。step-over を 1 回行うと seed fixture が走り、出発点(そのロールで認証済み、トップページ表示)に着く
5. 作業が終わったら、バックグラウンドのテストを止める
