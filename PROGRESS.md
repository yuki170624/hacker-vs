# ZERO TRUST 開発進捗記録（PROGRESS.md）

このファイルは、ZERO TRUST の実装進捗・完了条件・テスト結果・品質ループおよび面白さループの結果を記録する引き継ぎ用ドキュメントです。

## 現在のステータス
- **現在地**: **段階 1 完了**（ユーザーの「次へ」待ち）
- **実行環境**:
  - Node.js: `v26.14.0`（ZIP 版：`C:\Users\2409011\node js\node-v26.14.0-win-x64`）
  - npm: `11.21.3`（PowerShell 実行ポリシーのため `npm.cmd` で実行）
  - git: `2.56.0.windows.2`（`D:` ドライブ所有権警告回避のため `-c safe.directory=D:/hacker/zero-trust` を使用）
- **テスト状況**: `npm test`（`node --test tests/*.test.js`） **21 / 21 件 全件通過**（失敗 0 件）
- **次のアクション**: ユーザーの「次へ」を受けて **段階 2**（`/client` の UI 基盤、Practice モード、Mode A、基本ミニゲーム、UI スモークテスト）に着手する。

---

## 段階チェックリストと完了条件

- [x] **事前準備（第 0 章・第 17 章）**
  - [x] Node.js v20 以上を確認（`v26.14.0`）
  - [x] `zero-trust/SPEC.md` を一字一句変えずに保存（SHA256 一致確認済み）
  - [x] `zero-trust/PROGRESS.md` を作成・更新
  - [x] `zero-trust/` 内で `git init` および段階コミットを実施

- [x] **段階 1: `/shared/contracts` と `/shared` の Engine とテスト（`npm test`）**
  - 完了条件:
    - [x] `/shared/contracts` に Command / Event / View / ミニゲームの契約定義が揃っている
    - [x] `/shared` の Engine が DOM 非依存の純粋 ES Modules で実装されている（外部依存ゼロ・DOM 参照ゼロ検証済み）
    - [x] 決定論的 PRNG（seed）、企業ネットワーク生成、4 モード（Mode A/B/C/D）の必須目的と勝敗判定、上限時間（20 分）判定、ノイズ・誤検知・Vulnerability Drift・足場保護・再侵入時進捗保持が動作する
    - [x] `Engine.getViewFor(playerId)` による Fog of War（相手内部状態・本命・隠しホール位置・パズル正解・真値進捗％の非漏洩）がテストで保証されている
    - [x] 両陣営の推定スコア・確定スコア・評価（S/A/B/C）・敗因/勝因・案内（「次にやること」と実行可否の一致・停滞検知・決勝局面優先）が実装されている
    - [x] `CpuController` の基礎インターフェースが `getViewFor` と標準 Command 経由で動作する
    - [x] `npm test` が全件通過し、省略・仮実装がない

- [ ] **段階 2: `/client` の UI 基盤、Practice（1v1、プレイヤー vs CPU）、Mode A、基本ミニゲーム**
  - 完了条件:
    - 専用モード選択画面 → Practice 設定 → 試合開始で仮想 Windows デスクトップへ切替
    - デスクトップ（アイコン、タスクバー、複数ウィンドウ、移動・最小化/最大化/閉じる・8 方向リサイズ/スナップ、Alt+Tab、右クリックメニュー）
    - 左上 MISSION OBJECTIVES パネル、推定スコア HUD、基本アプリ（Terminal, File Explorer, Mail, Network Monitor, Attack Console 等）
    - Mode A（機密データ持ち出し）と基本ミニゲームがブラウザ内 Engine で完走可能
    - UI 操作スモークテスト（ボタンクリック→画面遷移→試合開始）が自動テストで通過

- [ ] **段階 3: 防衛側の UI と CPU ハッカー、残りミニゲーム、Mode B/C/D、ギミック、ランダムイベント**
  - 完了条件:
    - 防衛側専用アプリ群（Vulnerability Scanner, Threat Analyzer, Quarantine, Recovery Center, Honeypot, Trace & Forensics 等）と Clean State / Verification Scan（失敗時 45 秒 CD）
    - 全ミニゲーム群（重複管理・60 問以上の Security Quiz 日本語解説・Command Build 部品フィードバック・Sync Timing ms フィードバック等）
    - Mode B / C / D（本命選択前の情報提示、疑惑レベル 0〜3 と根拠文、コア隔離回数制限、結果画面の答え合わせ）
    - 攻撃 CPU・防衛 CPU 双方の人間らしい判断と行動、BOSS 追加指令・相手の人物感演出
    - UI スモークテスト通過

- [ ] **段階 4: `/server` とオンライン 1v1**
  - 完了条件:
    - Node.js + `ws` のみで動くサーバー権威 WebSocket サーバー（20Hz tick、サーバー時刻基準・遅延許容誤差）
    - ロビー（ニックネーム、6 文字ルームコード作成/参加、席選択、Ready、空席 CPU 埋め、難易度設定）
    - 切断時 60 秒 CPU 代行・復帰引継ぎ・60 秒超過で不戦勝
    - クライアントへの `getViewFor(playerId)` 限定配信（Fog of War）
    - 疑似クライアント 2 人接続の自動テスト通過

- [ ] **段階 5: 2v2（Supporter、Remote Console、Support Card、Research Task、Support Token、CPU Supporter）**
  - 完了条件:
    - 2v2 席配置（Fighter + Supporter）、Supporter 権限制限と読み取り専用ミラー画面（Remote Console）
    - Support Card / Research Task / Support Token（20〜30% 効率向上調整）
    - チームチャットと Quick Signal（CPU 含む実反応）
    - CPU Supporter 動作および自動テスト通過

- [ ] **段階 6: スキンとガチャ、音、README、単一ファイル版（`client/play.html`）ビルド**
  - 完了条件:
    - コイン報酬・ガチャ（約 100 コイン）・最低 8 種のスキン（レア度・排出率・カタログ・重複還元）・戦績/称号の localStorage 保存（try/catch フォールバック付き）
    - Web Audio API の控えめな電子音＋ミュート切替
    - 日本語 `README.md`（ローカル起動、公開手順、静的ホスティング、ミニゲーム/スキン追加方法）
    - 単一ファイル版 `client/play.html` ビルドスクリプトと動作確認

- [ ] **段階 7: 総合チェック（全画面確認、CPU シミュレーションバランス実測、面白さループ）**
  - 完了条件:
    - 全画面・全機能チェック（第 3 章・第 4 章違反ゼロ、既知の失敗パターン 10 項目の全検証）
    - 等格・固定 seed・モード別 10 試合以上の CPU シミュレーション（決着率 80% 以上、中央値 1〜19 分、両陣営勝利存在）
    - 20 人の批評家パネル（18〜23 歳）によるプレイ評価で全員「まあ面白い」以上を達成

---

## 品質チェック記録

### 段階 1 品質チェック（完了）
- **純粋 ES Modules / DOM 非依存**: `shared/` 配下の全 JS ファイルを再帰検索し、`window.` / `document.` / `localStorage` / `console.` / `TODO` / `FIXME` が 0 件であることを確認。
- **フィクション準拠（第 1 章）**: 全コマンド（`zt-link` 等）・脆弱性 ID（`ZT-VULN-xxx`）・企業名（Aegis Logistics Corp.）が完全架空であり、実在攻撃ツール・手順を含まないことを確認。
- **言語ルール準拠（第 3 章）**: 説明・指令・警告・エラー・解説・改善助言はすべて日本語、アクション・モード名には英語ラベル＋日本語併記＋日本語説明を付与。
- **品質ループで発見・修正した不具合**:
  1. `CpuController` の `COMMAND_BUILD` 解法で `--node=mail-01` が `--scope=mail` 除外条件に巻き込まれる可能性を検出し、`t !== '--scope=mail'` に修正。
  2. Mode D の答え合わせ（`bluffReveal.defenderReadCorrect`）で、防衛側が別のコア 2 台を誤隔離したにもかかわらず自動疑惑レベルだけで「読み的中」と誤判定される不具合をテストで検出し、防衛側の実際の隔離・追跡履歴ベースで判定するよう修正。
- **自動テスト**: `npm test` 21/21 件通過（約 378ms）。

## 面白さループ記録
（段階 7 の批評家パネル評価ラウンドごとに追記）
