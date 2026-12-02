# ZERO TRUST（ゼロトラスト）

現代の架空企業ネットワーク（Aegis Logistics Corp.）を舞台に、ハッカー（攻撃側 **BLACK**）とホワイトハッカー（防衛側 **WHITE**）が 1 つのネットワークをめぐってリアルタイムで攻防する、PC ブラウザ向けオンライン対戦シミュレーションゲームです。

- **完全実力戦**: キャラクター成長・レベルアップ・課金による強さ変化は一切なし。知識・タイピング・判断・チーム連携のみで勝負します。
- **完全フィクション**: 実在のシステムへの攻撃手順・実コマンド・脆弱性悪用コードは一切含みません。
- **対応形式**: 1v1 ONLINE / 2v2 ONLINE（Fighter + Supporter）/ PRACTICE（CPU 練習戦・サーバー不要）
- **収録モード**: Mode A（機密データ持ち出し）/ Mode B（横展開）/ Mode C（居座りと痕跡消去）/ Mode D（本命隠し）

---

## 1. すぐに遊ぶ方法（単一ファイル版 `play.html`）

サーバーを起動せずに CPU 対戦（Practice）をすぐ試したい場合は、以下の単一 HTML ファイルをブラウザ（Chrome / Edge 等）で直接開くだけで遊べます。

- `client/play.html`

再ビルドする場合（ソース編集後）：
```bash
npm run build:play
```
※ Windows PowerShell で `npm` が制限されている環境では `npm.cmd run build:play` または `node scripts/build-play.js` を使用してください。

---

## 2. ローカル起動と 2 ブラウザでのオンライン対戦確認

Node.js（v20 以上）が必要です。

```bash
cd zero-trust
npm install
npm start
```

起動すると `http://localhost:8080`（WebSocket: `ws://localhost:8080`）でサーバーが立ち上がります。

### 自分の PC で 1v1 オンライン対戦を確認する手順
1. ブラウザのウィンドウ（またはタブ）を **2 つ** 開き、両方で `http://localhost:8080` にアクセスします。
2. ウィンドウ 1 で **「1v1 ONLINE」** → **「サーバーへ接続」** → **「ルーム作成」** を押し、表示された **6 文字のルームコード** をコピーします。
3. ウィンドウ 2 で **「1v1 ONLINE」** → **「サーバーへ接続」** → 6 文字コードを入力して **「参加」** を押します。
4. 両方のウィンドウで **「READY / 準備完了」** を押すと、試合開始と同時に仮想 Windows 11 デスクトップへ切り替わります。

---

## 3. テストの実行方法

```bash
npm test
```
（または `node --test tests/*.test.js`）

以下を自動検証します：
- `/shared` のルールエンジン・決定論性・4 モード勝敗・Fog of War（非公開情報の非漏洩）
- 全 17 種ミニゲームの生成・採点・重複防止・64 問のセキュリティクイズ
- `jsdom` による UI 画面遷移・ボタン操作・仮想デスクトップ起動スモークテスト
- サーバーに 2 人の疑似 WebSocket クライアントを接続した 1v1 / 2v2 / 切断代行・復帰・不戦勝テスト

---

## 4. クライアントを静的ホスティング（GitHub Pages 等）に公開する手順

クライアントはビルド不要の静的ファイル（HTML / CSS / ES Modules）で構成されています。

### 方法 A: `client/play.html` を使う（最も簡単）
1. `npm run build:play` で最新の `client/play.html` を生成します。
2. リポジトリのルートまたは `docs/index.html` に `client/play.html` をコピーして GitHub へプッシュします。
3. GitHub リポジトリの **Settings → Pages** で公開元ブランチ/フォルダを指定します。
   - Practice（CPU 戦）はこのまま即座に動作します。

### 方法 B: `client/` と `shared/` をそのまま配置する
- 静的ホスティングの公開ルートに `client/` と `shared/` を同じ階層構造で配置し、`/client/index.html` を開きます。

---

## 5. オンライン対戦サーバーの公開手順と URL の差し替え

`/server` は Node.js（v20 以上）と `ws` のみで動作します。Render / Railway / Fly.io / VPS 等の Node.js ホスティングサービスへデプロイできます。

1. 公開先にリポジトリ（`package.json`, `server/`, `shared/`, `client/`）をデプロイします。
2. 起動コマンドに `node server/index.js` を設定します（環境変数 `PORT` に自動対応、ヘルスチェックは `GET /health`）。
3. サーバーの公開 URL（例：`wss://your-zero-trust-server.example.com`）が発行されたら、`client/config.js` の `SERVER_URL` を 1 か所だけ書き換えます：

```js
// client/config.js
export const CONFIG = Object.freeze({
  SERVER_URL: 'wss://your-zero-trust-server.example.com',
  APP_VERSION: '1.0.0',
});
```

4. `client/play.html` を使っている場合は `npm run build:play` を再実行して更新します。

---

## 6. ミニゲームやスキンの追加方法

### ミニゲームを追加する
1. `shared/contracts/minigames.js` の `MINIGAME_TYPES` と `MINIGAME_INFO` に新しい種別・日本語名・遊び方を追加します。
2. 同ファイルの `MinigameManager` に生成メソッド（`_genXxx`、`this._claimContentKey(...)` で重複管理）と採点メソッド（`_evalXxx`）を追加し、`ACTION_TYPE_POOL` に紐付けます。
3. `client/src/minigameUi.js` の `switch (challenge.type)` に操作 UI を追加します（第 4 章のフラット演出ルールを厳守）。
4. `shared/cpuController.js` の `_solveMinigameFromPrompt` に公開プロンプトのみを使う解法を追加します。
5. `npm test` で全ミニゲームの生成・採点・レンダリングが通ることを確認します。

### クイズ問題を追加する
- `shared/contracts/quizBank.js` の `SECURITY_QUIZ_BANK` 配列に、一意な `key`・正確な問題文・4 択・`correctIndex`・日本語 1 行解説（`explanationJa`）を追加します。

### スキンを追加する
1. `client/src/skins.js` の `SKINS` 配列に新しいテーマオブジェクトを追加します（`id`, `nameEn`, `nameJa`, `rarity`, `descriptionJa`, `vars`）。
2. 第 4 章の演出ルールに従い、ネオン発光・点滅・過度な装飾を避けた高コントラストなフラット配色（CSS カスタムプロパティ `--zt-*`）のみを設定します。
3. カタログ・ガチャ排出・装備切替・`Settings` アプリには自動で反映されます。

---

## ディレクトリ構成

```text
zero-trust/
  shared/               # DOM 非依存の純粋 ES Modules（ルールエンジン・契約・CPU）
    contracts/          # Command / Event / View / Minigame / 64問クイズ定義
  server/               # Node.js + ws 権威サーバー（1v1 / 2v2 / 切断代行）
  client/               # 静的フロントエンド（仮想 Windows 11 デスクトップ UI）
    config.js           # オンラインサーバー URL の単一設定ファイル
    play.html           # 単一ファイル版（npm run build:play で生成）
  scripts/
    build-play.js       # client/play.html ビルドスクリプト
    sim-balance.js      # CPU 同士の多試合バランス実測スクリプト
  tests/                # 自動テスト（エンジン・Fog of War・UI スモーク・オンライン対戦）
```
