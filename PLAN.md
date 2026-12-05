# ESKit 開発計画

> [← README に戻る](README.md) | [API リファレンス (API.md) →](API.md)

このドキュメントは **ESKit の設計方針・ADR（設計判断記録）・Phase 7 以降の実装計画** をまとめた計画書です。  
概要を本文で把握し、各 Phase の詳細な技術条件・チェックリスト・Phase 1〜6 の実装履歴は `<details>` を開いて参照できる構成にしています。

---

## 目次

- [1. 全体サマリーとコンセプト](#1-全体サマリーとコンセプト)
- [2. 現状棚卸しとコードとのギャップ](#2-現状棚卸しとコードとのギャップ)
- [3. ADR 台帳（設計判断記録）](#3-adr-台帳設計判断記録)
- [4. 改善後のアーキテクチャと移行方針](#4-改善後のアーキテクチャと移行方針)
- [5. 今後のロードマップ（Phase 7〜12）](#5-今後のロードマップphase-712)
  - [Phase 7: 棚卸し・ADR・Boot Recovery](#phase-7-architecture-inventory--adr--棚卸しと契約管理)
  - [Phase 8: Core 分離・AppContext・Scoped Permissions](#phase-8-core--cooperative-permissions--core-分離と-appcontext)
  - [Phase 9: Intent / Lifecycle・kitstrap2 同期・URL 登録・Native テスト](#phase-9-existing-capabilities--quality--既存機能の発展)
  - [Phase 10: System Services](#phase-10-system-services--ブラウザで可能な-os-サービス)
  - [Phase 11: 軽量 eskpt / Store / ESKish 連携](#phase-11-lightweight-eskpt--store--eskish--軽量レジストリ連携)
  - [Phase 12: Developer Experience（Portal・サンプル・AI 資料）](#phase-12-developer-experience--portalサンプルai-向け資料)
- [6. 完了済み履歴（Phase 1〜6 の設計メモ）](#6-完了済み履歴phase-16-の設計メモ)
- [7. リポジトリ境界・Issue 粒度・予定ディレクトリ構成](#7-リポジトリ境界issue-粒度予定ディレクトリ構成)

---

## 1. 全体サマリーとコンセプト

> **状態の読み方:** 本書における「実装済み」は該当コードが存在すること、「部分実装」は契約・処理の一部が不足すること、「未実装」は対象実装が存在しないこと、「提案中」は採用判断前の設計、「採択済み」は方針への合意（実装完了ではない）を指します。静的コード調査に基づく分類であり、ブラウザ実機での全 PASS・オフライン動作確認の完了とは区別します。新規 API・モジュール名は計画上の案であり、現行 API は [API.md](API.md) を正本とします。

### 進捗概要

| Phase | テーマ | 状態 | 備考 |
|-------|--------|------|------|
| Phase 1〜6 | コア基盤・Window・シェル UI・Hamon・マルチユーザー・ESKish・Icon・各種サービス・PWA・サンプルアプリ | ✅ 実装済み | 現行 `develop` ブランチに反映済み（動作検証と改善課題は下記） |
| Phase 7 | 棚卸し・ADR 基盤・Manifest v1 契約・Boot Recovery | 📋 次期最優先 | 7.2 Boot Recovery を Core 分離前に先行導入推奨 |
| Phase 8 | Core / Manager / AppContext 分離・Scoped Permissions & VFS | 📋 計画中 | 隔離 Runtime（Phase 8.3 案）は不採用 |
| Phase 9 | Intent / Lifecycle・kitstrap2 同期・URL 登録/PWA 強化・Browser Native テスト | 📋 計画中 | 9.2 / 9.4 は並行着手可能 |
| Phase 10 | System Services（Storage / Audio / Power / Clipboard 等） | 📋 計画中 | 利用ケースごとに段階導入 |
| Phase 11 | 軽量 `eskpt` レジストリ / Store / ESKish 連携 | 📋 提案中 | 旧アーカイブ配布案を軽量 URL 登録へ更新 |
| Phase 12 | `eskit-docs` ポータル・サンプル・AI 向け資料 | 📋 提案中 | 採択・実装済み契約から順次整備 |

### 基本方針・技術スタック

- **ビルド不要・npm 非依存:** ブラウザネイティブの ES Modules・Import Maps のみ。`package.json` や `node_modules` を持ち込まない。
- **対象ブラウザ:** Evergreen 最新版のみ。最新 Web API（Popover API, View Transitions API, CSS Anchor Positioning, `@starting-style`, CSS Container Queries, Shadow DOM, `ElementInternals`, `scheduler.postTask()`, `crypto.randomUUID()`, Compression Streams 等）を積極採用。
- **永続化:**
  - VFS (`ESKitFileSystem`) → IndexedDB（`eskit-fs` / バージョン **1 固定**、開発中につき破壊的変更を許容）
  - テーマ・言語・外部アプリ登録情報 → VFS（ユーザーごとの `.config/` 等）
  - ユーザー・セッション・権限決定 → `localStorage`
- **実行・信頼モデル:** 組み込み・外部アプリとも **同一 JavaScript Realm** で実行する。権限モデルやマルチユーザー ACL は協調的な制御であり、悪意あるコードに対する隔離やユーザー間データ保護の境界ではない。HTTPS 上の Manifest URL を登録して Native `import()` で起動し、独立した高機能 PackageManager は設けない。
- **UI:** `Hamon` を公式の軽量リアクティブ選択肢としつつ、Vanilla JS・Web Components・外部 UI フレームワークも許容する。
- **ローカルファースト:** ESKit 本体の PWA オフライン対応を維持する。外部ホストのアプリのオフライン起動は保証しない。
- **テスト:** Browser Native のみ（Vanilla JS + Native ESM + ブラウザ標準 API）。Node / npm / Playwright 等は導入しない（ADR-TEST-001）。
- **ドキュメント:** 日本語で記述し、API 仕様は [API.md](API.md) に集約する。
- **エコシステム構成（マルチリポジトリ）:** `eskit`（コア OS 環境）、`kitstrap2`（CSS 正本、配布 CSS のみ同期）、`eskpt`（軽量メタデータレジストリ、Void.cloud / Vite は第一候補で未採択）、`eskit-docs`（開発者ポータル、構成は別 ADR）。

---

## 2. 現状棚卸しとコードとのギャップ

Phase 1〜6 のコードは揃っている一方、Phase 7〜9 に向けた契約整理・未実装箇所が残っています（静的調査に基づく状況であり、実ブラウザでの全 PASS・オフライン確認は未実施）。

| 領域 | 状態 | 根拠・次の改善先 |
|------|------|------------------|
| **Phase 1〜5 基盤・UI・Hamon・ユーザー・テーマ** | 実装済み | 既存コードは動作ベースで存在。契約更新は 8.1・8.2・9.2 で段階的に実施 |
| **起動・Lifecycle** | 部分実装 | `loadApp()` は `initialize()` を `await` せず、`closeApp()` は同期処理。Window のフォーカス・最小化フックも `ESKitApp` へ未接続（→ 8.1 / 9.1） |
| **ファイル配送・関連付け** | 実装済み | `openFile()` → `loadApp()` → `onOpenFile()` の単一配送・完了待機・エラー通知は実装済み（Notepad 側の重複解消済み）。一般 Intent・既定 Handler 選択は未実装（→ 9.1） |
| **起動失敗の Recovery** | 未実装 | `index.html` → `main.js` で静的 `import` 後に直接起動するため、boot 例外時の独立 Recovery 画面とステージ記録がない（→ 7.2） |
| **URL 登録・Manifest 共通契約** | 部分実装 | `registerFromUrl()` は `startsWith()` 簡易判定で `define.json` を取得し、確認ダイアログ不在時は確認省略・ID 衝突は上書き・保存失敗は警告継続。`schemaVersion`・互換性・`window`/`launch`/`intents` 契約は未整備（→ 7.1 / 9.3） |
| **外部 ES Modules 起動** | 実装済み | `loadApp()` の Native `import()`（登録時にコードは実行しない）。CORS・`entry` 検証・起動失敗処理は改善対象（→ 9.3） |
| **権限と VFS ACL** | 部分実装 | 2 段階権限・user/app 別保存・owner/mode は存在するが、`fs.read.all` / `fs.write.all` / `fs.shared` のパススコープ制御が未完成（→ 8.2） |
| **Phase 6 PWA (`sw.js`)** | 部分実装 | `sw.js` / `system/pwa.js` / Web Manifest は存在。全組み込み要素の事前キャッシュ、事前取得失敗の扱い、activate 時の他キャッシュ削除範囲、HTTP エラー時・保存寿命の整理が必要（→ 9.3） |
| **ESKish / サンプルアプリ / 多言語 / Picker** | 実装済み | `apps/eskish/`（`user.info` 宣言、`user.manage` なし）、`notepad` 等、`i18n.js`、`file-picker` が存在。`eskpt` 検索コマンド・Store は未実装（→ 11） |
| **品質保証** | 部分実装 | OS 内 `apps/test/`（SystemVerifier）は存在するが、独立 `tests/index.html` 契約テストハーネスは未実装（→ 9.4） |
| **Core 再編 / 新サービス / Store / Portal** | 未実装 | Manager 分離、追加 System Services、Store / `eskpt` / `eskit-docs` は未着手。独立リポジトリの状況を本ブランチの完了扱いにしない（→ 8 / 10 / 11 / 12） |

<details>
<summary>コード調査の詳細差異・シェルモード仕様・Phase 1〜6 履歴と依存リスク表</summary>

### 調査対象コードと仕様の細部ギャップ（静的確認メモ）

- **起動と終了:** `loadApp()` は `initialize()` を `await` せず `running` 扱いになる。`closeApp()` は同期処理で、非同期失敗・終了取消・初期化途中の cleanup を統一していない。Window のフォーカス等と `ESKitApp` フックの接続も 8.1・9.1 で整理する。
- **ファイル配送:** `system/system.js` の `loadApp()` と `apps/notepad/main.js` の見直しにより、起動時の `onOpenFile()` は `System` が一度だけ呼び出して完了を待つ形へ整理済み。9.1 の `IntentService` 移行時はこの単一配送挙動を維持する。
- **Registry:** ID 衝突を上書きし、VFS 保存エラーを警告のみで処理する経路がある。`window.System?.dialog` 不在時の確認省略、保存済み定義の無検証復元、文字列 `startsWith()` のみの URL 判定も 9.3 で改善する。
- **権限:** `fs.read.all` / `fs.write.all` / `fs.shared` は Manifest で受け付けるが、アプリ用 `fs` ラッパーのスコープ制御として完成していない。`network` / `clipboard` 宣言も Native API を強制的に遮断するものではない。
- **設定保存・ESKish:** テーマ・言語は現在ユーザーの VFS 設定（旧 Phase 5 の `localStorage` 案は履歴）。ESKish の現行 `define.json` は `user.info` を宣言し `user.manage` は宣言していない。
- **Service Worker (`sw.js`):** 事前取得の失敗を許容（`Promise.allSettled`）し、`activate` で自分以外の Origin 内キャッシュを削除する。HTTP エラー時と通信例外時の扱い、動的キャッシュ保存の寿命も 9.3 の整理対象。
- **`system/kitstrap2.css`:** 配布 CSS の取り込み先だが、現行ファイルの版と上流成果物との同一性は未確定（→ 9.2）。

### シェルモード (`ESKitShellMode`)

- `window.matchMedia("(max-width: 768px)")` で自動検出
- `globalThis.System.setShellMode("mobile")` で手動上書き可能、`.shellMode.unlock()` で自動復帰
- モード変更時 → `"shell:mode-changed"` イベント → 全 Web Components が `mode` 属性を参照して自律的にレイアウト切替

| | desktop モード | mobile モード |
|--|---------------|--------------|
| ウィンドウ | ドラッグ・リサイズ可能な複数ウィンドウ | アクティブのみ全画面 |
| 別アプリ切替 | タスクバーから選択 | ドロワーから選択 |
| アプリを閉じる | カード消去 | ドロワーが自動で開く |
| タスクバー / ランチャー | 下部固定タスクバー / オーバーレイランチャー | 非表示 |
| ホームバー / ドロワー | 非表示 | 下部固定ホームバー / ホームボタンで開閉 |

### Phase 履歴と新ロードマップの対応・依存リスク

旧 Phase 7・8 は将来構想であり、Phase 9 より先に完了した基盤ではないため、依存順に新 Phase 11・12 へ再編しています。

| 当初の Phase | 新ロードマップ | 扱い・主な依存とリスク |
|-------------|--------------|------------------------|
| Phase 1 基盤 | Phase 1 | 依存: ブラウザ標準 API / リスク: グローバル `System` 依存、ACL とアプリ権限の混同 → 8.1 / 8.2 |
| Phase 2 ウィンドウ | Phase 2 | 依存: 1 / WindowSystem / リスク: Window 状態と Lifecycle の接続 → 9.1 |
| Phase 3 シェル | Phase 3 | 依存: 2 / EventBus / リスク: フォーカス・モバイル切替・a11y → 9.1 / 9.2 |
| Phase 3.5 Hamon | Phase 3.5 | 依存: 1 / ESKitApp / リスク: `effect`・`list`・イベントの cleanup と再接続 → 8.1 / 9.4 |
| Phase 4 ユーザー | Phase 4 | 依存: 1 / VFS / リスク: Origin 内部の通常操作限定 ACL、開発 DB 破壊 → 8.2 |
| Phase 4.5 ESKish | Phase 4.5 | 依存: 1 / 4 / Hamon / リスク: `eval`・直接 System アクセスと CSP 整合 → 9.3 / 11 |
| Phase 4.8 アイコン | Phase 4.8 | 依存: 1 / CSS 共有 / リスク: 外部画像 URL・取得失敗・代替表示 → 9.2 / 9.4 |
| Phase 5 サービス | Phase 5 | 依存: 3 / 4 / リスク: テーマ値検証・ユーザー切替・非同期失敗 → 8.1 / 9.2 |
| Phase 6 PWA・拡張 | Phase 6 | 依存: 1〜5 / SW / リスク: 本体オフライン不足と登録・起動契約差異 → 9.3 / 9.4 |
| 旧 Phase 7 `eskpt` | Phase 11 | 軽量 Manifest URL 登録モデルへ更新（旧オフライン保証・多種パッケージ案は当初構想） |
| 旧 Phase 8 Blume Portal | Phase 12 | API・URL 配布・同一 Realm 信頼モデルを反映（埋め込み UI 案は隔離 Runtime ではない） |
| 新規基盤・改善 | Phase 7〜10 | 棚卸し・ADR・Boot Recovery、Core / Permissions、既存機能発展、System Services |

</details>

---

## 3. ADR 台帳（設計判断記録）

ADR は **「背景 / 決定 / 理由 / 代替案 / 制約・リスク / 影響 Issue / 移行 / 検証」** を持ちます。**全アーキテクチャ判断を一括完了するゲートは置かず**、各 Issue で直接必要な ADR と成果物が揃い次第着手します。

### 一覧

| ADR ID | 状態 | 要旨・影響範囲 |
|--------|------|----------------|
| **ADR-INSTALL-001** | ✅ **採択済み** | 軽量 URL 登録方式。高機能 PackageManager 非採用、既存 Registry を再利用（→ 9.3 / 11 / 12） |
| **ADR-RUNTIME-001** | ✅ **採択済み** | 同一 Realm 実行・隔離 Runtime 非採用。協調的 Permissions と信頼済み外部コード前提（→ 8.1 / 8.2 / 9.3 / 12） |
| **ADR-TEST-001** | ✅ **採択済み** | Browser Native のみ。Node / npm / Playwright 非採用（→ 9.4 / 全 Phase） |
| **ADR-RECOVERY-001** | ✅ **採択済み（基本方針）** | OS 非依存の Boot Recovery、読み取り診断、確認付き修復、Core 分離前の導入（→ 7.2 / 8.1 / 9.3 / 9.4） |
| ADR-CORE-001 | 提案中 | Service 依存、主体情報、AppContext 最小契約、Facade 移行（→ 8.1） |
| ADR-FS-001 | 提案中 | スコープ形式、共有・特権、許可取消、アプリ専用保存領域（→ 8.2） |
| ADR-MANIFEST-001 | 提案中 | v1 正規化、互換性表記、未知フィールド・権限、Handler 宣言（→ 7.1 / 9.1 / 9.3） |
| ADR-LIFECYCLE-001 | 提案中 | 状態遷移・終了取消・`singleInstance`・起動引数（→ 8.1 後半 / 9.1） |
| ADR-CSS-001 | 提案中 | CSS 契約刷新、Layers、Reset、tokens、Modifier 移行（→ 9.2） |
| ADR-URL-001 | 提案中 | Manifest URL / ディレクトリ互換、entry・redirect・URL 範囲、衝突・更新・復元（→ 9.3） |
| ADR-CSP-001 | 提案中 | 信頼ソース許可方針、`eval` / `blob` CLI との共存、XSS 対策（→ 9.3） |
| ADR-ESKPT-001 | 提案中 | 軽量 Registry の技術構成、認証・データ・公開 API（→ 11） |
| ADR-DOCS-001 | 提案中 | Blume 実現性・Portal 構成・信頼コード Playground（→ 12） |
| 旧固定資産配布・Integrity・署名案 | 🔄 **置換済み** | ADR-INSTALL-001 で置換（実装依存・試験・受入条件から除外） |
| 旧隔離 Runtime 案 | ❌ **不採用** | ADR-RUNTIME-001 で置換（`sandbox` iframe / 別 Origin / RPC / Service Broker による隔離は対象外） |

### 採択済み ADR の要点

- **ADR-INSTALL-001（軽量 URL 登録）:** HTTPS 上の `define.json` と ES Modules を登録・基本検証・保存する。独立 `System.packages.*`、依存解決、アーカイブ展開、ハッシュ/署名検証、原子的ロールバック、独自 Module Loader は実装しない。
- **ADR-RUNTIME-001（同一 Realm 実行）:** 組み込み・外部アプリとも同一 JS Realm で実行する。`AppContext` は API 統一・DX の境界でありセキュリティ境界ではない（信頼できるソースのみ登録する）。
- **ADR-TEST-001（Browser Native テスト）:** `apps/test/`（対話的診断）とは別に `tests/index.html`（反復契約テスト）を Vanilla JS で整備し、Node / npm / Playwright を追加しない。
- **ADR-RECOVERY-001（独立 Boot Recovery）:** 独立 HTML / JS / CSS だけで動作し、VFS 初期化や認証に依存しない読み取り診断と確認付き修復を提供する。

<details>
<summary>採択済み ADR の詳細制約・背景 と 未決定 ADR の運用ルール</summary>

- **ADR-INSTALL-001 — 背景・理由・制約:** 初代 kpt の外部ホスト・中央インデックス思想を Native ESM で動く軽量 OS に合わせる。開発者が HTTPS で `define.json` と Modules をホストし、インストールは URL 登録・基本検証・登録情報保存とする。`version` は表示・変更確認用。自動依存解決、複雑な版選択、自動更新、アーカイブ展開、アプリ資産のハッシュ・署名管理、Verified Asset Store、固定資産 Snapshot、原子的更新・ロールバック、独自 Module Loader・VFS Modules 配信は実装しない。ホストの内容変更、停止、ブラウザ Module キャッシュによる更新遅延を受け入れ、外部オフライン起動・コード安全性・固定版実行を保証しない。
- **ADR-RUNTIME-001 — 背景・理由・制約:** ビルド不要・Native ESM・小さい実装を優先し、組み込み・外部アプリとも同一 JS Realm で実行する。Facade を `freeze` しても Native API や `System` へのアクセスは防げない。外部コードは ESKit System と同一 Origin のブラウザ API・ストレージへアクセスでき、Origin 内データの読み書き・UI 変更・他アプリへの影響が可能。通常操作でのマルチユーザー ACL・ローカル認証はホスト OS・Origin から独立した保護境界ではない。信頼できるソースのみ登録し、登録確認と起動時の説明・再確認条件を設計する。一般的な CSP・URL 検証・入力検証・XSS 対策は維持するが隔離保証にはしない。強制終了でも任意コードの全副作用・データ変更は戻せない。
- **ADR-TEST-001 — 背景・理由・制約:** ビルド不要と自動テスト不要を分け、標準ブラウザだけで再現できるテストを採用する。`package.json` / `node_modules` を追加しない。CI は将来検討し Node 系ツールを前提としない。ブラウザ起動・権限操作・Service Worker 更新等の完全自動化を現段階の条件にせず、必要な手動手順と記録を持つ。
- **ADR-RECOVERY-001 — 背景・理由・制約:** スキーマ不整合・ストレージアクセス失敗・ブート例外から、通常 OS を起動せず診断・修復できる入口を設ける。診断は読み取りを基本とし、削除・初期化は範囲表示と明示確認を必須にする。認証・ユーザー隔離の新たな境界ではなく、同一 Origin のデータを扱う保守機能である。ブラウザ自体のストレージ故障や未キャッシュの初回オフラインでは復旧を保証せず、診断不能・修復途中・部分失敗を表示する。Core 分離前に入口を用意し、詳細契約だけを対象 Issue で確定する。
- **未決定 ADR の扱い:** 選択肢・影響・判断者・必要時期を記載してユーザーへ質問する。採択済み基本方針の再承認は要求しない。未決定の `eskpt` 構成や CSS Layers を理由に Core 最小契約・テストハーネスを止めない。

</details>

---

## 4. 改善後のアーキテクチャと移行方針

### 改善後の責務と依存方向

```mermaid
flowchart TD
  Kernel["Kernel / System Facade"] --> Session["SessionManager"]
  Kernel --> Apps["AppManager"]
  Kernel --> Registry["ESKitRegistry / App Registry"]
  Kernel --> Intents["IntentService"]
  Apps --> Registry
  Apps --> Process["ProcessManager"]
  Apps --> Runtime["同一Realm Runtime / Window Adapter"]
  Registry --> Manifest["Manifest基本検証"]
  Registry --> Records["ユーザー別登録情報 / VFS"]
  Intents --> Registry
  Intents --> Apps
  Store["Store"] --> Registry
  CLI["ESKish"] --> Registry
  Store --> Catalog["eskpt：メタデータ・検索・Manifest URL"]
  CLI --> Catalog
  App["組み込み・外部アプリ"] --> Context["AppContext"]
  Context --> Services["アプリ別Service Facades"]
```

### `AppContext` 最小契約と段階移行

- アプリには起動時の `userId` / `appId` / `uuid` を捕捉した `AppContext` を渡し、セッション変更後に進行中の非同期処理が別ユーザーの権限や保存先を使わないようにします。
- `Store` / `ESKish` は登録を `Registry`、起動・終了を `AppManager` へ依頼し、既存の `ESKitApp` メソッドや `System.*` API は互換 Adapter として段階的に移行します。

<details>
<summary>Service / Manager 責務・初期化順・エラー契約・AppContext 詳細・移行ルール</summary>

#### Service / Manager の所有責務

| Service / Manager | 所有する責務 | 依存・公開窓口案 |
|-------------------|--------------|----------------|
| **Kernel / System Facade** | boot・初期化順・サービス組み立て・旧 API 委譲 | サービスの注入。アプリ・登録処理自体を追加し続けない |
| **SessionManager** | 現在ユーザー・ログイン・ログアウト・切替 | 既存 `Users` を利用。`System.session` |
| **AppManager** | `launch` / `close` / 再利用・引数配送 | `Registry`、`ProcessManager`、実行・Window Adapter。`System.apps` |
| **ProcessManager** | `uuid`・`appId`・`userId`・状態・インスタンス・管理資源 | プロセス状態の唯一の所有者。`System.process`。Window や Registry を逆呼出ししない |
| **ESKitRegistry** | 定義参照・検索・軽量 URL 登録・明示更新・解除・保存復元 | Manifest 検証、主体付き VFS、確認 UI Adapter。`System.registry`。アプリを起動しない |
| **IntentService** | Handler 解決・既定選択・アクション配送 | `Registry`、`AppManager`。`System.intents` |
| **Permissions / Filesystem** | アプリ同意・パススコープとユーザー ACL | 捕捉した `user/app` 主体を渡す。グローバル現在ユーザーへの暗黙依存を減らす |
| **その他 Services** | テーマ・通知・IPC・Storage・Audio 等 | 個別 Facade と管理資源の cleanup。必要時に追加 |

- Registry の参照側と登録操作側は同じ Service 内の契約として区別し、別の `PackageManager` を必須にしない。
- `AppManager` が起動／再利用の方針を決め、`ProcessManager` が状態／インスタンス情報を保持する（重複プロセス Map を作らない）。

#### 初期化順案・Bootstrap 境界

1. 基本 `EventBus`・エラー型 → `VFS`・`Users` → `Session` 確立・ユーザーディレクトリ → ユーザー設定・`Permissions` → `Registry` の組み込み登録と保存情報検証・復元 → `ProcessManager` → `Window Adapter`・`AppManager` → `IntentService` → シェル UI → `PWA`・任意 Service。
2. VFS・セッション等の必須障害はブート失敗を表示し、テーマ CSS・PWA 等の任意障害は縮退・再試行する。
3. この OS 初期化の外側に 7.2 の最小 Bootstrap を置き、`entry` の動的 `import`・`System` 生成・`ready` 待機を捕捉して独立 Recovery へ案内する（Recovery から Kernel や通常 Service を初期化しない）。

#### 通知・エラー契約

- コマンドは `Promise` で結果を返し、イベントは状態確定後に既存 `EventBus` へ発行する（イベントでコマンド結果を代用しない）。
- 通知には `appId / uuid / userId / operationId` と最小データを渡し、生のアプリインスタンス・ファイル内容は渡さない。購読は解除関数 / `AbortSignal` で寿命を管理し、listener の失敗を状態変更の失敗と混同しない。
- 安定した error code（`validation` / `denied` / `cancelled` / `not-found` / `conflict` / `network` / `persistence` / `initialization`）と `cause` を持ち、UI が日本語化する。再試行可能性と到達状態（例: メモリ登録のみ成功・保存失敗）を示し、成功通知を誤発行しない。

#### 目標 API 案と `AppContext` 公開範囲

```js
await System.registry.registerFromUrl(manifestUrl);
await System.apps.launch(appId, { args: {}, resource: null });
System.process.list();
await System.intents.open(resource);

class SampleApp extends ESKitApp {
  async initialize(context) {
    this.context = context;
    const text = await context.fs.readFile(selectedPath);
  }
}
```

| Context | アプリに公開する範囲案 |
|---------|------------------------|
| `context.app` | `appId`・正規化 Manifest・起動引数・自分の終了要求 |
| `context.process` | 自分の `uuid`・状態・`AbortSignal`・資源の登録／解放 |
| `context.fs` | 宣言・同意スコープと VFS ACL を評価する操作 |
| `context.storage` | `user/app` 専用 Key-Value。任意パスや他アプリ領域は公開しない |
| `context.permissions` | 自分の権限照会・要求・取消通知。全体の grant 管理は内部 API |
| `context.notifications` | アプリ情報を付けた通知 |
| `context.ipc` | 明示的な宛先・メッセージ契約。旧 `onMessage` を Adapter で維持 |
| `context.intents` | アクションの委譲・結果・キャンセル |
| `context.audio` | 自分の Audio Session。未提供時の明示エラー／能力照会 |

ログアウト／終了で管理 `Signal` を `abort` し、権限・イベント・タイマー・Hamon Scope・Audio 等を共通 `disposable` 登録で解放する。Native API の直接利用は防げないためアプリ開発ガイドにも自主的 cleanup を要求する。複数インスタンスはプロセス資源を分離し、アプリ保存領域・ユーザー許可は共有する。

#### 既存 API / データの段階移行

| 既存 API / データ | 段階移行 |
|------------------|----------|
| `System.loadApp(dir, options)` | `Registry` で `dir → id` 解決後 `AppManager` へ委譲。新 API 安定後に非推奨化し、組み込みアプリ・ESKish を順次更新 |
| `System.closeApp(uuid)` / `listProcesses()` | Manager へ委譲。`close` の非同期化・取消の戻り値は移行期に明記し、呼出元を `await` へ更新 |
| `System.openFile(path)` / `this.onOpenFile` | 起動時の単一配送・完了待機（`loadApp` / Notepad で対応済み）を維持・回帰テストしつつ、`IntentService` (`open`) の Adapter へ移行 |
| `ESKitApp.initialize()` / `close()` / `this.fs` 等 | 引数なし `initialize` を許容し、既存ラッパーを `Context` へ委譲。`close` は旧フック Adapter |
| `System.registry.registerFromUrl(dir)` / `uninstall(id)` | 旧ディレクトリ受付・名称を互換入口として残し、Manifest URL 直接受付と解除の契約を明文化 |
| 生の `window.System`・内部 Map・VFS | 信頼コードから利用可能だがアプリ向け安定 API ではないことを文書化。推奨 API を `Context` に統一 |
| 保存済み登録情報・許可・VFS | 読込検証、旧 `dir` から Manifest URL への正規化、保存形式版と移行失敗を表示。安全に解釈できないデータは勝手に上書きしない |

- 開発中の破壊的変更は許容するが、変更 Issue ごとに対象 API・代替・移行期限・影響アプリ・必要なデータ移行を示す。DB リセットが必要なら対象・理由・バックアップ／再登録手順とユーザー確認を明記する。`README.md` / `API.md` は該当契約の実装・検証完了後に更新する。

</details>

---

## 5. 今後のロードマップ（Phase 7〜12）

### 優先順位と並行作業

```mermaid
flowchart TD
  Audit["7.0 棚卸し"] --> ADR["7.1 ADR基盤・必要契約"]
  ADR --> Core["8.1 Core / AppContext"]
  ADR --> Recovery["7.2 Boot Recovery / Diagnostics"]
  Recovery -.->|推奨先行| Core
  ADR --> CSS["9.2 kitstrap2 / Theme"]
  ADR --> Tests["9.4 Nativeテスト"]
  Core --> FS["8.2 Permissions / VFS"]
  Core --> Intent["9.1 Intent / Lifecycle"]
  Core --> Registration["9.3 軽量URL登録 / 本体PWA"]
  Registration --> Ecosystem["11 eskpt / Store / ESKish"]
  Core --> Services["10 System Services"]
  Intent --> Services
  Ecosystem --> Portal["12 Portal統合"]
```

- **推奨着手順:** `7.0 棚卸し`・`7.1 必要 ADR` → **`7.2 Boot Recovery`（先行導入推奨）** → `8.1 Core 分離` → `8.2 / 9.1 / 9.3` → `10 System Services` → `11 eskpt / Store` → `12 Portal 統合`（`9.2` / `9.4` は必要契約が揃い次第 `7.2`・`8.1` と並行着手可。統合ショーケース以外のガイド整備や `11.1` API 設計も先行可）。

---

### Phase 7: Architecture Inventory & ADR — 棚卸しと契約管理

**目的:** 実コードの再利用箇所と不足を明らかにし、判断と実装 Issue を結びつける（7.2 により Core 分離に先行する保守環境を用意する）。

#### 7.0 現行実装の棚卸し（最優先）
- **目的・設計方針:** コードの存在と動作保証を分け、既存機能の再実装を避ける。
- **作業・対象:** 調査対象モジュール（`system/` 全体・Window Elements・Hamon・Users・SystemVerifier・PWA・ESKish）の公開 API・内部 API・イベント payload・VFS/許可/登録情報の保存形式と呼出元を一覧化し、初期化失敗・保存失敗・ユーザー切替・ファイル配送・PWA 冷起動を再現手順付きで Issue 化する（`README`/`API` の修正候補も Issue 管理）。
- **依存・リスク・完了条件:** 調査対象 commit の固定のみ（実行検証は未完了）。通常ユーザーデータを検証で壊さないよう専用ブラウザプロファイル／fixture 領域を用いる。実装済み・部分実装・未実装・提案中と根拠を区別し、重複実装を避けたバックログを完了条件とする。

#### 7.1 ADR 基盤・Manifest v1 最小契約（最優先）
- **目的・設計方針:** 必要な契約から決定し、ADR で未決定事項と後続 Issue を追跡する。
- **作業・対象・依存:** 本書・将来の ADR・Manifest リファレンス・`system/manifest.js` 仕様を対象に、台帳を維持して ADR ごとに採択理由・選択肢・必要時期と Issue を紐付ける。依存は 7.0 の根拠と採択済み基本 ADR。**7.1 の全判断完了を 8.1・9.2・9.4 の前提にしない。**
- **リスク・完了条件:** 仕様例を確定スキーマと誤認しないこと（未決定部分は対応 ADR を明記）。現行 `define.json` を legacy として `schemaVersion: 1` へ正規化し未知 `schemaVersion` は明示エラーとする方針のもと、台帳・初期 ADR・Issue の対応が揃い Core 最小契約・CSS 単独契約・テスト ADR に基づく並行着手が可能な状態を完了条件とする。

<details>
<summary>Manifest v1 設計案（JSON 例・全 9 項目の契約表・検証範囲）</summary>

```json
{
  "schemaVersion": 1,
  "id": "com.example.app",
  "name": { "ja": "サンプルアプリ", "en": "Sample App" },
  "description": { "ja": "説明", "en": "Description" },
  "version": "1.0.0",
  "entry": "main.js",
  "icon": { "type": "set", "set": "lucide", "name": "app-window" },
  "i18n": "./i18n/",
  "compatibility": { "eskit": ">=0.1.0" },
  "permissions": [],
  "window": { "defaultWidth": 640, "defaultHeight": 480, "resizable": true },
  "launch": { "singleInstance": false },
  "fileAssociations": [".txt"],
  "intents": []
}
```

例の互換バージョンは実際のリリース番号を示さない。範囲表記の対応範囲は小さい実装に限定し、npm 型 semver 依存解決は追加しない。

| 契約 | 方針・Issue の完了条件 |
|------|----------------------|
| `schemaVersion` | 未指定の現行 `define.json` を legacy として受理し v1 へ正規化。未知の `schemaVersion` は明示エラー。未知フィールドの警告／保存範囲は ADR で決定 |
| `id` / `name` / `description` | 既存の短い ID を維持（新規は衝突回避のため逆ドメイン推奨）。文字列・多言語オブジェクトとフォールバックを維持し、無制限の文字列強制変換を避ける |
| `entry` / `icon` / `i18n` | Native URL 解決・相対パスと型を検証。既存 `icon` set/image・辞書ディレクトリを壊さない。URL ポリシーは 9.3 と共通 |
| `permissions` | 既存文字列配列を受理。スコープ表現・未知権限・特権の扱いは 8.2 と共有し、未実装能力を許可済みと扱わない |
| `window` / `launch` | 既存 `640×480` 等の既定値を継承。範囲・型検証と `singleInstance` の再利用時引数契約を定義 |
| `fileAssociations` / `intents` | 拡張子文字列配列は維持。MIME・action・URI scheme は別 `intents` 宣言へ拡張し、既存配列を別構造に強制変更しない |
| `version` / `compatibility` | アプリ `version` は表示・変更確認。ESKit 互換性は起動可否／警告の規則を定義し、複雑な版選択・アプリ依存解決は行わない |
| **定義と登録情報** | **Manifest** はアプリ定義。**Manifest URL・基準 URL・`userId`・登録/再取得日時・保存形式版** は登録レコード。外部配布アーカイブ・独立 Package ID は導入しない |
| **migration / validation** | 初回取得・明示更新・保存情報復元・組み込み登録で共通検証。正常 legacy、多言語、欠落・型違い・URL 逸脱・未知 version の fixture を Native テストで確認 |

Manifest 検証は入力の妥当性確認であり、コードの安全性・発行元の真正性・ホストの将来変更への保護を保証しない。ハッシュ・署名・依存リストの契約は追加しない。

</details>

#### 7.2 Boot Recovery & Diagnostics — 起動失敗時の診断・修復環境（最優先・Core 分離前推奨）
- **目的・状態:** `eskit-fs` 不整合・ストレージ失敗・ブート例外で通常 OS が起動できない場合でも、独立した `recovery.html` から診断・バックアップ・確認付き修復・再試行を行えるようにする（未実装）。
- **依存・対象:** 7.0 の調査、ADR-RECOVERY-001 / ADR-TEST-001（Phase 8 / Manifest v1 / 9.4 全体の完成を待たない）。対象は `index.html` 最小 Bootstrap、`main.js` / `system.js` ステージ通知、`recovery.html` / `recovery.js` / `recovery.css`、`sw.js` 事前キャッシュと専用 route。
- **基本原則:**
  - `recovery.*` は ESKitSystem・Hamon・通常 VFS 初期化・認証・テーマ・kitstrap2・CDN に依存せず、通常 OS を `import` しない。
  - 読み取り診断では IndexedDB の新規作成や自動 upgrade を行わない（`onupgradeneeded` は必ず abort）。
  - 削除・初期化は対象・保持データ・喪失範囲を示した明示確認を必須とし、自動修復や無関係な Origin 内データの削除を行わない。
  - 結果状態（正常／異常／不存在／非対応／アクセス拒否／未確認／待機中）と、部分失敗・`blocked` 遅延完了を正確に表示する。

<details>
<summary>7.2 Boot Recovery 詳細仕様（作業 Issue・ブートステージ・診断表・修復操作・遅延完了/部分失敗・PWA 経路・テストシナリオ・完了条件）</summary>

#### 1. 作業 Issue（1〜5）

1. **Bootstrap・失敗記録:** `index.html` に OS モジュールの静的 `import` を持たない小さい Bootstrap を設け、動的 `import()` の取得・解析・依存モジュール評価失敗、System 生成の同期例外、OS 初期化 Promise の reject を捕捉する。`import` 完了だけを起動成功とせず、`System.ready` 相当の Promise を `await` する。
2. **独立 Recovery 画面:** `recovery.html` / `recovery.js` / 専用 CSS だけで表示・診断・確認 UI を提供。Recovery の JS/CSS 自体が失敗しても静的 HTML に手動リンクと最低限の案内を残す。
3. **読み取り診断 Adapter:** IndexedDB・Storage・localStorage・CacheStorage・Service Worker を項目ごとに独立診断（1 つの API 例外で画面全体を停止しない）。`正常 / 異常 / 不存在 / 非対応 / アクセス拒否 / 未確認 / 待機中` を区別し、調査時刻と対象を表示する。
4. **バックアップ・修復操作:** 下表の操作別に対象一覧・影響・確認・実行結果を実装。通常 VFS の `init()` を呼ばず Native API で保守し、スキーマの自動 upgrade・store 再作成を診断経路に入れず、未知の保存形式を推測して書き換えない。
5. **PWA・再試行・検証:** Recovery 一式を最小事前キャッシュへ追加し専用 URL でオフライン表示。手動起動・再試行・再失敗・複数タブ・部分失敗を専用 fixture とブラウザ手順で検証する。

#### 2. ブートステージと失敗情報・再試行条件

- **ステージ案:** `bootstrap → entry-import → system-create → vfs-open → users/session → base/user-dirs → settings → registry → ui → ready`。ステージ名・開始/完了・起動試行 ID・時刻・最後に完了したステージ・`error name/code/message`・必要時 `stack` を小さい独立記録経路へ通知する（8.1 でも維持）。
- **秘密情報・保存失敗:** 記録は上限を設けファイル内容・パスワード・トークン等を含めない。例外文字列・URL は安全なテキストとして表示。`sessionStorage` 等への保存が失敗しても元の失敗を失わず、Bootstrap のメモリ上の最低限表示と手動 Recovery 案内を残す（引渡し形式・保持期間・バックアップ形式は実装前に該当 Issue で確定）。
- **診断と記録保存の分離:** Recovery の読み取り診断自体は記録保存を理由にストレージを書き換えない。失敗記録を保存できなければ「未記録」と示し、診断結果の表示・任意ダウンロードは続行する。
- **障害の切り分け:** boot 中の fatal 例外と任意 Service の縮退、ready 後のアプリ起動失敗を区別する。ログイン入力待ちをタイムアウトだけでブート失敗と判定しない。`error` / `unhandledrejection` はブート期間の補助情報として扱い、無関係なアプリ例外で Recovery へ遷移させない。
- **再試行条件:** 明示的な「起動を再試行」は通常 entry へ戻して新しい試行 ID を発行する。`ready` 確認まで前回失敗情報を保持し、再失敗時は再び Recovery を提示する。**自動再読み込み・自動修復・無限リダイレクトを行わない**。URL 直接指定／Bootstrap 常設リンクによる手動起動は正常時にも利用可能。

#### 3. 読み取り診断とデータ保護

| 対象 | 診断内容・変更を避ける条件 | 失敗時の動作 |
|------|--------------------------|--------------|
| **IndexedDB `eskit-fs`** | 対応時は `indexedDB.databases()` で存在・version を調べ、存在確認後に version 指定せず open して実 version を表示。競合に備え `onupgradeneeded` は必ず abort し新規 DB・schema 変更を永続化しない。列挙不能で安全に確認できない場合は open せず「未確認」とする | `SecurityError`・列挙/open 失敗・`blocked` を「不存在」と混同しない。現行期待 version 1 と異なっても診断のために upgrade/downgrade しない |
| **schema・読み取り** | `objectStoreNames`、`files` の `keyPath: "path"`、`parent` index の `keyPath: "parent"` / `unique: false` を確認。readonly transaction で count・cursor 等の読み取りを試し、内容の一覧表示は最小限にする | store/index 欠落・期待と異なる定義・transaction 失敗を個別表示。index 欠落でも `files` から読めるデータは診断／backup 可能と区別し、store 削除で「修復」しない |
| **Storage API** | 機能検出後に `navigator.storage.estimate()` / `persisted()` 等で容量目安・永続化状態を表示。診断で `persist()` や容量消費テストを自動実行しない | 非対応・secure context 制限・拒否を表示。Origin 合計の見積りを ESKit 単独の使用量と表現しない |
| **localStorage** | 利用可否と既知 ESKit キーの存在・JSON 解析可否を読み取りだけで確認。設定値や認証情報を無条件に画面へ展開しない | `getItem`・列挙・解析の例外を個別表示。読み取り成功だけで書込み可能とは保証せず、診断でテスト用キーを作らない |
| **ESKit 専用 CacheStorage** | 所有が確認できる cache 名と Recovery/core 資産の存在を `keys()` / `match()` 等で確認。診断で `caches.open()` による新規 cache 作成をしない | アクセス拒否・欠落・非対応を表示。同一 Origin の無関係な cache は対象外 |
| **Service Worker** | 対応時は controller、既存 registration の scope/scriptURL、active/waiting/installing 状態を照会。ESKit 配信 base と scriptURL で所有判定 | 非対応・registration なし・照会失敗を表示。診断で register/update/skipWaiting/unregister を実行しない |

- DB 列挙結果は時点情報であり open までの別タブ変更を考慮する。取得した接続は診断後に `close()` し、`versionchange` でも解放する。長時間待機は画面全体を止めず表示し、後続成功時も不要接続を閉じる（参照: [IndexedDB 仕様](https://w3c.github.io/IndexedDB/#dom-idbfactory-databases) / [Storage Standard](https://storage.spec.whatwg.org/#storagemanager)）。
- backup は可能な範囲で readonly transaction 内の一貫した読み取りを行うが、DB・localStorage 等をまたいだ同時点 Snapshot とは保証しない。他タブを閉じて取得する手順と対象別の取得時刻を記録する。SW 解除後の使用中ページへの影響は [SW unregister 契約](https://w3c.github.io/ServiceWorker/#navigator-service-worker-unregister) に沿って案内する。

#### 4. 修復操作の範囲・部分失敗・遅延完了の扱い

**共通規則:** 削除・初期化はボタンを押した後に対象 DB/cache/key/VFS パス・保持されるデータ・失われるデータ・元に戻せない範囲を示して明示確認する。開いただけ・診断結果・URL パラメータから実行しない。バックアップを先に案内し、取得失敗・部分取得時はその事実を表示して確認を取り直す。操作を直列化し、成功／失敗／部分完了／`blocked` 待機を項目別に記録する。

| 操作 | 対象・保持するもの | 失敗・取消・完了の扱い |
|------|--------------------|----------------------|
| **データのバックアップ** | 読める DB の schema 情報・レコード・バイナリを保持できる形式でダウンロード。選択した ESKit 設定も別項目として取得。元データを変更せず対象・件数・形式版・未取得項目を付与 | read/cursor/変換・容量・ダウンロード失敗や中断を表示。破損 store・読めない DB の完全 backup を約束しない。全件取得と部分 export を区別し、ダウンロード開始だけで端末保存完了を断定しない |
| **ESKit 専用キャッシュ削除** | 確認画面に列挙した既知 ESKit cache のみ削除（VFS・ユーザー・設定は保持）。表示中 Recovery も次回オフライン資産を失う可能性を示す | cache ごとの結果と失敗 cache を明示。SW が再作成し得ること、オフラインでは再取得できないことを説明。自動 reload しない |
| **VFS 初期化** | 明示確認後に `eskit-fs` のみ削除し、次回起動で新規作成。全ユーザーの VFS ファイル・設定・登録情報が消失。localStorage のユーザー/セッション/許可は保持され参照が残る可能性を表示 | `deleteDatabase` の `success` まで削除成功としない。`blocked` 時は接続中の別タブ・PWA ウィンドウを閉じる案内を表示。再起動後の再作成確認と DB 削除完了を分ける |
| **設定初期化** | 選択ユーザーの `.config/theme.json` / `i18n.json`・明示選択した許可キー等、既知設定だけを列挙して削除。文書・アプリデータ・登録情報・ユーザー認証情報は保持 | Native API で対象限定操作。schema 不整合で安全に指定できなければ実行不可を表示。DB transaction abort と localStorage 各キーの結果を分け、途中失敗を全成功と表示しない |
| **完全リセット** | `eskit-fs`、ESKit 所有の localStorage/sessionStorage キー、既知 ESKit cache、所有確認した SW registration を個別列挙して削除。無関係な Origin 内 DB/cache/key/registration は保持 | Origin 全体の storage clear・`localStorage.clear()` は使わない。複数 API の原子的削除を保証せず**部分完了と残対象を表示**。SW unregister は現在タブの controller を即解除しないためタブ終了後の再起動条件を案内 |

- backup／設定初期化は通常 VFS・認証を経由しない（通常ユーザー ACL を強制する環境ではなく、データ所有者による端末・Origin の保守として扱う）。
- 確認前なら取消可能。**送信済みの DB 削除要求は取り消せると保証せず、`blocked` や待機時間超過を「取消・未実行」と表示しない**。重複要求・別修復・起動再試行を重ねず、**別タブが閉じた後に遅れて完了する可能性**も案内する。複数 API にまたがる操作が途中失敗しても、別の強いリセットへ自動移行しない。

#### 5. PWA 経路と障害時の表示

- `recovery.html` / `recovery.js` / `recovery.css` を本体最小事前キャッシュ対象にし、通常 OS モジュール不能でも表示可能にする（取得失敗時はオフライン修復可能と誤認させない）。
- Recovery URL は専用 route で返却し、通常 navigation の `index.html` オフライン fallback と分離（Recovery 欠落時に index 置換で起動ループを作らず、JS/CSS にも index HTML を返さない）。root / subpath 配信の両方を確認。
- キャッシュ削除／完全リセット後、初回オフライン、ブラウザによるキャッシュ削除、SW 未登録では Recovery 再取得を保証できないため、画面が残る間は診断結果・手動案内を保持しオンライン再取得が必要と表示する（壊れた SW による遮断はブラウザ側解除手順を案内）。
- 7.2 の経路を 9.3 で統合する際も、Recovery を Kernel 依存へ戻さない。

#### 6. テストシナリオ・リスク・完了条件

| シナリオ | 検証する結果 |
|----------|--------------|
| `import` 通信失敗・syntax/module 例外・System 生成例外・`ready` reject | OS 未表示でも Bootstrap がステージ・失敗を表示し Recovery へ到達（任意 Service 縮退や ready 後アプリ例外と区別） |
| DB 不存在・期待 version 差異・`files` 欠落・`parent` 欠落/定義違い | 原因個別表示、診断前後で DB 存在・version・schema・レコード非変更（列挙後の削除競合でも新規 DB 永続化なし） |
| IDB/Storage/localStorage/Cache/SW の拒否・非対応・解析失敗 | 「未確認」と「不存在」を区別し他診断と確認 UI が継続。ログ保存失敗でも最低限案内が残る |
| 読める VFS・バイナリ・大きい backup・途中 read/export 失敗 | 件数・バイナリ・未取得範囲を検証。元データ非変更、部分 export を完全 backup と表示しない |
| 各削除操作の確認取消・成功・途中失敗 | 確認前/取消時は変更ゼロ。操作別の対象限定、完全リセットでも無関係データを保持 |
| 別タブ DB 保持・`delete` `blocked`・後から close | 待機案内、重複操作防止、遅延完了の正しい表示。時間超過だけで成功/取消にしない |
| 手動 Recovery・起動再試行・連続失敗・ログイン入力待ち | 直接起動可、再試行は明示操作のみ、再失敗は再表示、無限遷移・自動初期化・入力待ち誤判定なし |
| cache 済み offline Recovery・資産欠落・cache 削除後・root/subpath・複数ブラウザ | OS 不具合と独立表示、index fallback しない、再取得不能時の限界・案内確認 |

- **テスト方針・リスク:** 専用 DB 名・fixture・注入可能失敗 Adapter でテストし実データを消さない（後で 9.4 へ統合、PWA/`blocked`/保存制限/複数ブラウザは専用プロファイルで手動検証）。リスクは Recovery 自体の取得失敗、保存拒否、他タブ変更、backup 容量・未知形式、遅延完了、部分失敗、同一 Realm 干渉。
- **完了条件:** (1) OS 非依存の Recovery を手動・ブート失敗から開ける、(2) 起動ステージ・例外と各 storage 診断を表示できる、(3) 読み取り診断が DB/データを作成・変更しない、(4) backup・cache 削除・VFS/設定初期化・完全リセットの対象と結果を区別できる、(5) 削除は影響表示と明示確認が必須で `blocked`・部分失敗を安全に表示する、(6) 再試行・再失敗・cache 済み offline 経路と fallback 分離を検証できる、(7) Native ケース・手動手順・未検証条件と 8.1/9.3 への引継ぎ契約がある。

</details>

---

### Phase 8: Core & Cooperative Permissions — Core 分離と AppContext

**目的・設計方針:** `ESKitSystem` を統合窓口に絞り、同一 Realm・`ESKitApp` を維持したまま動作を移してから Facade を公開する。**Phase 8.3「隔離 Runtime」は不採用（ADR-RUNTIME-001）。**
- **対象・依存・リスク・完了条件:** `system/system.js` / `app.js` / `registry.js` / `permissions.js` / `filesystem.js` / `users.js` / `window.js` と新規 Manager・Context が対象。直接必要な Core・主体・権限 ADR のみに依存し、7.2 の先行導入を推奨（Core 変更時は Bootstrap・ステージ・`ready`・失敗通知の契約を維持）。初期化順・既存 API 互換・ユーザー切替中の操作をリスクとし、起動・終了・定義・主体・ACL の所有者が明確で既存アプリが移行できる状態を完了条件とする。

#### 8.1 Core・AppContext・Manager 分離（最優先）
- **対象・依存:** `system.js` / `app.js` / `registry.js` / `users.js` / `window.js` と新規 Managers / `AppContext`。直接必要な ADR-CORE-001・ADR-RUNTIME-001 に依存（7.2 先行推奨、Registry 参照側は既存実装を利用し 9.3 URL 更新や全 System Services 完成を待たない）。
- **主な作業:** `AppManager` / `ProcessManager` / `SessionManager` 分離、Kernel 注入、`user`/`app`/`uuid` 束縛 `AppContext`、非同期 `initialize()` の `await` と失敗時資源解放、セッション切替時の中断。

<details>
<summary>8.1 詳細（作業 Issue 1〜5・設計条件・リスク・完了条件）</summary>

- **作業 Issue:** (1) `AppManager` / `ProcessManager` の状態所有・最小 `launch`/`close`/`list` 契約、(2) Kernel の注入・boot 依存、(3) `user`/`app`/`uuid` を束縛した `AppContext` と既存 API Adapter、(4) 非同期 `initialize` 失敗時の管理資源解放、(5) `Session` 切替時の中断と Registry 復元を順次実装。7.2 の Bootstrap・起動ステージ・失敗通知を新 Kernel でも維持し、Recovery が Core を `import` しないことを回帰確認する。
- **設計:** Constructor は軽い準備に限定。`Context` を付与して `initialize` を `await` し、完了後に `running` へ移行。`import`・`constructor`・`initialize` の失敗で登録した Window・権限・購読・Scope を可能な限り解放する。既存の `ready` を尊重する。
- **リスク:** 非同期化の呼出元、起動・Intent 移行時の `onOpenFile` 回帰、複数インスタンスの共有設定、任意コードの停止不能。
- **完了条件:** 既存 `ESKitApp` が起動し `Context` を使うサンプルも動く。各プロセスの `user`/`app`/`uuid` が一意に追跡でき、失敗・二重終了・セッション切替で管理資源が残らず `ProcessManager` から照会できる。直接 `System` 依存を段階移行する一覧がある。

</details>

#### 8.2 Scoped Permissions・VFS（最優先〜次点）
- **保存領域モデル:**
  - `/home/{userId}/.local/share/{appId}/` — アプリ専用保存領域（`user/app` 単位で共有）
  - `/home/{userId}/documents/` 等 — ユーザー所有ファイル（ファイルピッカー選択による許可）
  - `/shared/` — 共有領域（ユーザー ACL + `fs.shared` 同意）
- **許可判定と管理:** `宣言・能力の存在 × アプリ同意/スコープ × 捕捉したユーザーの VFS ACL` で評価し、パス正規化・`rename`/再帰操作検証・権限取消時の通知と操作停止を設計する。

<details>
<summary>8.2 詳細（作業 Issue 1〜5・専用領域・選択ファイル/再帰検証・共有/特権・取消・リスク・受入条件）</summary>

- **作業 Issue:** (1) `app/user` 主体とスコープ判定、(2) 専用領域作成・Storage 連携、(3) ファイル picker による読み書き許可、(4) 共有／特権、(5) 許可保存・取消・移行。
- **設計:** 許可判定は **宣言・能力の存在 × アプリ同意/スコープ × 捕捉したユーザーの VFS ACL**。アプリ許可はユーザーの `owner/mode` を昇格しない。Filesystem 内部のユーザー操作とアプリ向け Facade を区別し、boot 時特権をアプリへ漏らさない。
- **専用領域:** `user/app` 単位で共有（`process` 単位ではない）。専用領域の宣言に対する通常操作は追加の Runtime 確認を省く案とし、ユーザーファイルの汎用アクセスとは分離する。別アプリ領域は Facade から許可しない。
- **選択ファイル:** 読み／書き、正規化パス、ファイル単位／明示したディレクトリ範囲、寿命を記録する。単なる文字列 prefix 判定を避け、**`..`・境界・`rename` の source/destination・親ディレクトリ・再帰操作**も検証する。
- **共有・特権:** 現行の共有 read・管理者 write というユーザー ACL を尊重した上で、アプリの `fs.shared` 同意とスコープを評価。`fs.read.all` / `fs.write.all` は信頼済みシステムアプリ＋管理者セッションに限定する案とし、URL 由来アプリに管理者役割だけで付与しない。
- **保存・取消:** `user/app/permission/scope` を保存し、`uuid` は一時資源に使う。**取消は全該当インスタンスへ通知し、新規操作・未完了の管理操作・継続購読を停止／再評価する**（完了済み書込みや Native API を通じた操作は元に戻せない）。
- **依存・リスク:** 主体最小契約、ADR-FS-001、ADR-RUNTIME-001（9.1 Intent `pick`/`save` と共用するが基礎判定は先行可能）。リスクは管理者 bypass、`async` 途中のユーザー変更、ACL と同意の二重管理、`readdir` や `rename` での情報漏れ（ローカル認証・マルチユーザーは悪意ある同一 Origin コードからの隔離ではない）。
- **完了条件:** `own/data`、ユーザー選択、非選択、他ユーザー、他アプリ、`shared`、特権、取消、`rename`・再帰のケースを ESKit API 経由で検証できる（直接 IndexedDB 等による迂回を防げるとは説明しない）。

</details>

---

### Phase 9: Existing Capabilities & Quality — 既存機能の発展

**目的・方針・リスク・完了条件:** Intent・Lifecycle・CSS・URL 登録・PWA・Browser Native 品質保証を共通契約へ移し、既存機能を再利用しながら 9.1〜9.4 を直接依存する成果物ごとに並行する（CSS 正本は `kitstrap2`）。全項目を 1 つの巨大変更にすることや履歴のオフライン保証等を持ち込むことを避け、各サブフェーズの受入条件と移行記録を揃える（9.4 は他の実装に合わせてケースを追加する）。

#### 9.1 IntentService・Lifecycle（次点）
- **現状と移行方針:** 現行の `system/system.js`（`loadApp()`）および `apps/notepad/main.js` において、**起動時の `onOpenFile()` 単一配送・完了待機・エラー通知は既に対応済み**です。Phase 9.1 ではこれを未実装タスクとして扱うのではなく、`IntentService`（`open`）および互換 Adapter への移行時に**既存の単一配送・待機挙動を維持し、`singleInstance` 再利用時を含めた回帰テスト対象**として整理します。
- **主な作業:** `open / view / edit / share / pick / save` の一般 Intent 解決と既定 Handler 選択 UI、`onLaunch / onActivate / onDeactivate / onSuspend / onResume / onBeforeClose / onTerminate / onCrash` と `<eskit-window>` イベントの接続（`onBeforeClose` 終了キャンセル対応）。

<details>
<summary>9.1 詳細（作業 Issue・Intent/Lifecycle 契約・状態遷移・終了制御・依存・リスク・完了条件）</summary>

- **対象:** `registry.js` / `system.js` / `app.js` / `window.js` / Window Elements / `file-picker`、Notepad 等の Handler、新規 `IntentService`。
- **作業 Issue:** (1) 既存 `openFile()` の `IntentService` Adapter 化（既に対応済みの単一配送・完了待機・エラー通知の維持と回帰確認）、(2) Handler 解決とユーザー別既定・選択 UI、(3) 非同期結果／取消、(4) Window と Lifecycle 連携、(5) `suspend`・終了・`crash` の管理。
- **Intent 案:** `open / view / edit / share / pick / save`。resource は VFS path・MIME・URL 等を型付きで扱い、action・`appId` 指定・拡張子・MIME・許可した独自 URI scheme で候補を解決する（scheme 登録は ESKit 内部解決でありホスト OS プロトコル登録を保証しない）。優先順位・複数候補・既定不在は ADR で確定。
- **結果:** `pick` / `save` は権限付きリソース参照を返し、キャンセルを失敗と区別。**任意パスを受け取っただけで `fs` 許可を付与しない**。既存 `onOpenFile(path)` は互換配送先として維持する。
- **Lifecycle / 状態案:** `onLaunch / onActivate / onDeactivate / onSuspend / onResume / onBeforeClose / onTerminate / onCrash` を既存フック・Window フックと Adapter 接続（初期化前の `focus` 通知は保留）。状態遷移は `created → initializing → running ↔ suspended → closing → terminated`。初期化／管理対象 hook 失敗は `failed` を記録して cleanup、終了拒否時は `running` へ戻す（`crash` は管理側観測失敗であり OS プロセス隔離を意味しない）。
- **終了・状態通知:** 通常 `close` は `onBeforeClose` の非同期結果で取消可能。再入・二重 `close` をまとめ、初期化中終了は `Signal` で中断要求。強制 `close` でも管理資源解放を試み各 cleanup 失敗を集約継続（任意 JS 停止・全副作用取消は保証しない）。Page Visibility・Window 最小化・フォーカス非アクティブを区別し、最小化のみで自動 `suspend` せず明示的協調 `suspend` のみ提供（タイマー制限を説明）。
- **依存・リスク・完了条件:** 8.1 起動/状態契約、必要 Manifest 契約、ファイル許可部分は 8.2。リスクは Handler 競合・権限迂回・初期化と終了の競合・非協調コード。完了条件は既存 `openFile` の単一配送維持（回帰なし）、複数候補・既定・不在・MIME・明示 `appId`・キャンセル・再利用・複数インスタンス、終了拒否・初期化失敗・cleanup 失敗・Visibility と最小化の区別を検証できること。

</details>

#### 9.2 kitstrap2 同期・CSS 契約刷新・Theme 統合（次点・並行可）
- **目的:** 上流 `mtsgi/kitstrap2` の配布 CSS を固定版・checksum 付きで取り込み、Shadow DOM 共有 CSS・`--kit-*` / `--eskit-*` トークン契約・テーマ統合・アクセシビリティを整備する（**本タスクでは上流ソースを変更しない**）。

<details>
<summary>9.2 詳細（調査根拠・配布/共有/tokens/Theme/上流契約/a11y Issue・依存・リスク・完了条件）</summary>

- **調査根拠:** [kitstrap2 の正本](https://github.com/mtsgi/kitstrap2)（commit `8b6e782dd860ca8d1c5b9a87d45e108a653ea37c` の [README](https://github.com/mtsgi/kitstrap2/blob/8b6e782dd860ca8d1c5b9a87d45e108a653ea37c/README.md) / SCSS / Vite / release workflow。`package.json` 上の version は 2.0.0 だが、ESKit 内現行 CSS との同一性は未確定）。
- **配布 Issue:** 上流生成配布 CSS を版・commit・checksum・MIT ライセンス由来付きで取り込む（GitHub Actions は同期 PR まで担当し npm build / CDN を不要化。checksum は CSS 同期検証用でありアプリ資産検証とは別）。
- **CSS 共有 Issue:** Singleton `CSSStyleSheet` の取得失敗時ローカル最小 fallback・診断・再試行、component sheet との採用順固定。host 経由の Custom Properties 継承を前提とし、外側 selector や `:root` ルールの Shadow 内直接作用を前提にしない。
- **tokens / Theme Issue:** `--kit-*`（汎用 UI）と `--eskit-*`（シェル・ウィンドウ・OS 公開 API）を Primitive / Semantic / Component に分類し一方向マッピングで循環回避（名前色 legacy と意味色を分離）。Dark Mode と hardcoded 色競合を整理し、テーマ値・URL・CSS 構文を検証する（component token は両 namespace の責務に沿って公開）。
- **上流 CSS 契約・a11y Issue:** `.-primary` / `.-rounded` 等 Modifier 互換または移行表、Component 原則 `!important` 禁止（Utility は限定規則）、CSS Layers と `important` 逆転確認、Shadow 内フォーム・箱モデルに必要な範囲での Reset（アプリ文書のリスト・意味構造を一律に壊さない）。`reduced-motion`・`forced-colors`・`focus-visible`・コントラスト・キーボード操作、および `Toggle/Switch` の label 付き checkbox 基礎化と `display: none` 廃止（ARIA だけで native 操作を置換しない）。
- **依存・リスク・完了条件:** ADR-CSS-001 の直接部分（Core・URL 登録非依存、上流変更は `kitstrap2` 側 Issue/PR に分離）。リスクは Modifier・important・Reset 変更による UI 崩れ、未固定成果物、テーマ反映漏れ。完了条件は同期 PR と公開 token 表・移行表、Shadow テーマ/Dark 切替・CSS 失敗・キーボード/`forced-colors`/`reduced-motion` 確認。

</details>

#### 9.3 軽量アプリ登録・配布連携と PWA（次点）
- **目的:** URL 登録の厳格な入力検証・確認 UX・明示更新と、本体 PWA のオフライン信頼性を整える（隔離 Runtime・PackageManager・資産検証は対象外）。

<details>
<summary>9.3 詳細（登録・URL 検証・確認・更新/解除・Native import/キャッシュ契約・CSP・本体 PWA・依存/リスク/完了条件）</summary>

- **登録 Issue:** `registerFromUrl()` に Manifest URL 直接受付を追加し、旧ディレクトリ URL は互換入口で `define.json` へ解決。正規 URL・基準 URL・検証済み定義・`userId`・登録/再取得日時・保存形式版を管理。現在の global/admin 保存をユーザー別標準へ移行し、旧全体登録は別扱いで可視化（新規全体共有は必須にしない）。
- **URL 検証 Issue:** `new URL()` による正規化、HTTPS 原則・明示した同一 Origin/localhost 開発例外、`credentials`/`scheme`/`host`/`redirect`/`entry` 許可範囲を定義し、文字列 `startsWith` だけの判定を廃止。`entry` は相対パスから基準 URL 内へ解決し逸脱・encoded traversal 等を拒否。CORS / Module MIME / 推移的 `import` 制約も案内。
- **確認 Issue:** 取得・検証後、登録前に Manifest URL・実基準 URL・提供元 host・要求権限・同一 Realm の System/Origin API/ストレージアクセスを表示。**確認 UI が使えない場合は自動承認しない**。未知 ID 衝突・提供元変更・権限増加・起動時再確認の条件を定める（ホスト名表示は発行元認証ではない）。
- **更新・解除 Issue:** 明示操作で Manifest 再取得・検証・比較・確認・保存（ID 変更・衝突の黙殺上書き禁止、`version` は表示用で版選択なし）。解除は登録情報を消し、実行中終了・専用データ削除は別操作。取消・取得・検証・保存・起動の失敗と到達状態を表示。
- **Native import & キャッシュ契約:** AppManager は解決済み `entry` URL を Native `import()` で実行（独自 Module Loader・VFS→URL 配信は作らない。ESKish blob CLI は信頼済み開発機能のまま分離）。[HTML Standard Module map](https://html.spec.whatwg.org/multipage/webappapis.html#module-map) により同一 Module URL は再利用されるため、再起動・Manifest 更新だけでコード即時再読込は保証しない（無制限 cache-busting や固定版管理は導入しない）。
- **Web セキュリティ Issue:** CSP 許可ソースと ESKish `eval`/`blob` 共存トレードオフを ADR に記録し、Manifest/Theme/CLI の XSS 対策・安全な描画を維持（CSP/Manifest 検証は隔離・安全性保証ではない）。
- **本体 PWA Issue:** 事前取得対象整理と失敗診断、7.2 Recovery 最小キャッシュ・route 分離の維持、ESKit 名キャッシュのみ削除（他キャッシュ巻き込み禁止）、`skipWaiting`/reload・複数タブ・HTTP エラー fallback・寿命・容量・scope・インストール表示確認（外部アプリ資産キャッシュ・オフライン保証は作らない）。
- **依存・リスク・完了条件:** 依存は ADR-INSTALL-001 / ADR-RUNTIME-001・必要 Manifest/Core 契約・ADR-URL-001 / CSP 直接部分。リスクは外部ホスト内容変更/停止、CORS/CSP、同一 URL コード再利用、保存途中失敗、共有 Origin の信頼コード。完了条件は HTTPS Manifest URL から確認・基本検証を経て登録でき、ユーザー別保存/復元、Native import 起動、明示更新/解除、各種失敗、本体 PWA オフライン範囲を検証できること（登録解除で副作用が戻ると案内せず、固定資産・ハッシュ・署名・ロールバック・外部オフライン起動は受入条件外）。

</details>

#### 9.4 Browser Native 品質保証（次点・早期着手可）
- **目的:** OS 内対話診断 (`apps/test/`) とは別に、HTTP 配信した `tests/index.html` / `tests/harness.js` から Vanilla JS のみで反復実行できる契約テストスイートと手動手順書を整備する（**ADR-TEST-001 採択済み、Core 完了待ち不要**）。

<details>
<summary>9.4 詳細（ハーネス・fixture 分離・対象ケース・手動手順・SystemVerifier 境界・将来 CI・リスク/完了条件）</summary>

- **ハーネス / fixture:** `assert`、同期／非同期順次実行、PASS/FAIL/SKIP 集計、`textContent` 安全描画、再実行、失敗後も他ケース継続、`finally` teardown。アダプタ注入・専用 DB 名・専用 user/app ID で通常 `eskit-fs` や実ユーザー設定と分離し、`Context` の Signal・listener・timer・Scope の後始末を確認。
- **対象ケース:** Manifest legacy/v1・URL/path、VFS テキスト/バイナリ/ACL/ユーザー分離、Permissions スコープ/取消、Lifecycle 失敗/取消/再入、Hamon `signal`/`effect`/`list`/`dispose`、Intent 候補/配送（`openFile` 単一配送の回帰含む）、Theme tokens/Shadow、URL 登録/復元/更新/解除/起動失敗/確認 UI、および 7.2 Boot Recovery ケース。
- **手動手順 & 境界:** PWA 初回オンライン→offline cold 起動、SW 更新・複数タブ・キャッシュ干渉、外部 ESM の CORS/CSP、複数ブラウザの手順・条件・結果を記録（隔離 Runtime・署名・ロールバック等の試験は作らない）。OS 内の `apps/test/`（SystemVerifier）とは共有できる純粋ケースのみ共通化し、起動時診断を契約テスト全 PASS の代用にしない。将来 CI も Node/npm/Playwright 前提にしない。
- **リスク・完了条件:** リスクはブラウザ差異・gesture 要求・時間依存・fixture 汚染（`timeout` は診断用であり同一 Realm の無限ループを停止できない）。完了条件は HTTP(S) 静的配信した `tests/index.html` で外部依存なしに実行・集計・失敗詳細・再実行・cleanup ができ、結果にブラウザ・条件・未実行を記録し、Node 系依存（`package.json` / `node_modules`）を追加しないこと。

</details>

---

### Phase 10: System Services — ブラウザで可能な OS サービス

利用ケースごとに優先度順で `AppContext` 配下のサービスとして段階導入し、能力照会・許可拒否・利用不可・cleanup を統一契約化します（権限名・API 名は案であり、既存宣言との移行は個別 ADR で確定。Power は ESKit セッション操作、Display はブラウザ表示状態として定義）。

| 優先度 | サービス | API 案・概要 | Web API 依存 |
|--------|----------|-------------|--------------|
| **P1** | **Storage / Audio / Power / Clipboard** | `context.storage.*`, `audio.createSession()`, `power.lock/restart/requestWakeLock`, `clipboard.readText/writeText` | IndexedDB/VFS, Web Audio, Visibility/Wake Lock, Async Clipboard |
| **P2** | **Network / Input / Display** | `network.status/fetch/diagnose`, `input.registerShortcut/requestFocus`, `display.getInfo/subscribe` | `fetch`/`online`, Keyboard/Pointer Events, `Screen`/`matchMedia` |
| **P3** | **Device / Background** | `devices.request/connect`, `background.schedule/cancel` | Gamepad/MIDI/USB/Bluetooth, SW/Background Sync |

<details>
<summary>Phase 10 全 9 サービスの権限案・制約/リスク・作業/完了条件・Phase 方針一覧</summary>

- **設計方針・依存・リスク・完了条件:** 一度に全 Service を作らず利用ケースごとに導入し、能力照会・許可拒否・利用不可・cleanup を契約化する。依存は 8.1 と該当 8.2 / 9.1 契約（Store 完成に依存しない）。リスクは OS 操作と Web 操作の混同、非対応 API、ブラウザ権限と ESKit 同意の混同。実装した Service ごとに正常・拒否・非対応・セッション切替・終了 cleanup を検証し利用可能性をアプリが判断できる状態を完了条件とする。

| Service・優先度 | 目的・API 案 | ESKit 権限案・Web API 依存 | 制約・リスク | 作業・完了条件 |
|-----------------|-------------|--------------------------|---------------|----------------|
| **Storage / P1** | user/app 別 KV (`context.storage.get/set/delete/keys`) | own storage 宣言、IndexedDB / VFS | 容量・quota・Origin 削除、同一 Realm 直接迂回 | 8.2 専用領域を利用し、型・名前・容量・保存失敗・ユーザー切替を確認（永続性はブラウザ条件内） |
| **Audio / P1** | アプリ別 Session・音量/mute (`audio.createSession()`) | `audio.play` 案、Web Audio / HTMLMediaElement | autoplay・gesture、バックグラウンド停止、直接 Audio 迂回 | Session 登録・gain/mute・明示 resume・終了解放・拒否を確認（マイクは別権限） |
| **Power / P1** | lock、協調 suspend/resume、ESKit 再起動、wake lock (`power.lock/restart/requestWakeLock`) | `power.control / power.wakeLock` 案、Session / Visibility / Screen Wake Lock | ホスト OS の shutdown/reboot/sleep 不可。wake lock は可視性・ブラウザ都合で解除 | lock→認証復帰、未保存終了確認、ESKit 再読込、wake lock 解放を検証（ハードウェア電源操作と表現しない） |
| **Clipboard / P1** | 権限付き read/write (`clipboard.readText/writeText`) | 既存 `clipboard` を read/write 整理、Async Clipboard API | secure context・gesture・ブラウザ許可・対応差 | 許可・拒否・非対応と安全な代替案を表示し、データを不要に保存しない |
| **Network / P2** | 接続状態・要求方針・診断 (`network.status/fetch/diagnose`) | 既存 `network` を URL/host スコープへ、`fetch` / `online`/`offline` | `navigator.onLine` は到達性保証でない。CORS・CSP、Native fetch 迂回 | timeout・abort・HTTP 失敗・offline を区別（通信許可は Facade 経由の協調制御） |
| **Input / P2** | ショートカット・入力 focus (`input.registerShortcut/requestFocus`) | system shortcut 宣言案、Keyboard/Pointer/Focus Events | ブラウザ予約キー・IME・入力欄・ユーザー操作優先 | 衝突解決・入力欄保護・`focus-visible`・終了時解除を検証（全 OS 入力監視は行わない） |
| **Display / P2** | 表示情報・画面状態・shell 連携 (`display.getInfo/subscribe`) | 表示情報、高度操作は別同意案、`Screen` / `matchMedia` / Fullscreen 等 | 複数画面・fullscreen の対応/gesture 差。ハードウェア画面制御でない | desktop/mobile・サイズ・visibility 更新と非対応確認（Window 配置責務と重複させない） |
| **Device / P3** | Gamepad / MIDI / USB / Bluetooth (`devices.request/connect`) | デバイス種別ごとの権限、対応 Native API | secure context・chooser・gesture・実装差・許可撤回 | 必要種別から個別 Issue。機能検出・拒否・切断・resource close 検証（非対応を通常結果扱い） |
| **Background / P3** | 協調的バックグラウンド仕事 (`background.schedule/cancel`) | background task 宣言案、SW / 対応時 Background Sync | SW 短命、timer 抑制、常駐・定時実行・任意アプリ ESM 実行非保証 | 仕事範囲・取消・再試行・保存・寿命を定義（9.3 本体 SW と整合、外部オフライン用 Loader 不採用） |

- 各 Service Issue には API・権限・Web API・非対応時動作・error code・資源所有者・受入 case を添える。

</details>

---

### Phase 11: Lightweight eskpt / Store / ESKish — 軽量レジストリ連携

- **目的・設計方針:** 独立レジストリ `eskpt` と ESKit の `apps/store/`・`apps/eskish/`・`?install=<Manifest URL>` を共通 Registry API で接続する（旧 Phase 7 継承）。`eskpt` はアプリ実体を必須ホストせず、メタデータ・検索・Manifest URL のみ管理し、Store / ESKish の `update` はユーザー操作による Manifest 再取得とする。
- **対象・依存・リスク・完了条件:** 9.3 の登録・Manifest・信頼表示契約と 8.1 起動に依存（隔離 Runtime・検証済み資産 Store・固定版配布に依存しない）。不正メタデータ・なりすまし・外部 URL 停止・検索濫用・信頼表示の過大解釈をリスクとし、検索から Manifest URL 解決・確認付き登録・一覧・起動・明示更新・解除まで共通 API で動作することを完了条件とする（外部オフライン起動やコード安全性は約束しない）。

<details>
<summary>11.1 データモデル/SSRF/技術選定比較・11.2 クライアント連携詳細・旧 Phase 7 履歴</summary>

#### 11.1 `eskpt` データ・公開 API・技術選定（未決定・Void 第一候補）

- **データ・登録:** `appId`、公開者アカウント、名前・説明・カテゴリ・タグ、紹介 URL、Manifest URL、表示 `version`、公開/変更日時、公開状態。重複 ID・所有権・公開/削除・検索・pagination・rate limit・入力制限・監査を定義（「確認済み」表示がコード安全性を意味しないことを明記）。
- **公開 API / SSRF 対策:** 旧 `/api/v1/packages` / `search` からの移行要否を ADR-ESKPT-001 で決定し OpenAPI + CORS 整備。サーバーが Manifest URL を取得する場合は HTTPS・redirect・サイズ・timeout に加え **SSRF（private/local 宛て等）を制限**し、登録のためにアプリコードを実行しない（9.3 完成前でも並行可）。

| 選定対象 | 既存案・新候補 | 判断に必要な比較 |
|----------|---------------|------------------|
| API フレームワーク | Void server routes / Hono | 軽量 CRUD・検索に必要な機能、認証 middleware、validation・OpenAPI、保守・移植性 |
| 実行環境・デプロイ | Void deploy / Cloudflare Workers 直接 | 開発環境、deploy・secret・preview・監視、実行制限、運用責任、移行手順 |
| DB | Void DB/KV / Cloudflare D1 | 所有者・公開状態・検索・一意制約・transaction、schema migration・backup、容量・費用 |
| Object Storage | Void storage / Cloudflare R2 (optional) | スクリーンショット等が必要な場合のみ検討（外部アプリ資産保管場所として必須にしない） |
| CLI・local tooling | 既存開発環境 / Bun | `eskpt` 側の開発・検証利便性（ESKit 本体に Bun/Node 依存を持ち込まない） |
| validation | Zod 等 / 小さい検証実装 | 検証重複・エラー形式・OpenAPI 連携・サイズ（サーバー依存を ESKit 実装へ転用しない） |
| フロントエンド | 既存 Vite 案 / 最小構成 | カタログ・登録 UI の SSR/SSG/認証、開発工数・運用 |

[Void 公式ガイド](https://void.cloud/guide/) は Vite による Cloudflare Workers 向けフルスタック構成を説明しており、「Void 対 Workers」は統合ツールと直接構築の比較も含む。Hono・D1・R2・Bun・Zod・OpenAPI を一括採用する案にせず、公式資料で料金・制限とリクエスト数・DB 読書量・保存量・管理工数を見積る。

#### 11.2 Store・ESKish・Web リンク連携

- **Store (`apps/store/`):** Hamon を選択肢としてカタログ・検索・詳細・要求権限・Manifest URL・信頼説明を表示し、Registry で登録/明示更新/解除、AppManager で起動（おすすめ・カテゴリ等は最小フロー成立後に追加）。
- **ESKish (`apps/eskish/`):** 既存 `installApp` / `uninstallApp` 等を再利用して `eskpt search / info / install / list / update / uninstall` を共通 API へ接続（CLI でも確認・保存失敗を省略しない）。
- **リンク (`?install=<Manifest URL>`):** 自動実行ではなく確認 UI への入力として扱い、外部ページから Registry を直接変更しない（起動中インスタンスへの接続方法と許可 URL は別 Issue で定義）。旧テーマ・CLI 配布構想はアプリ登録 v1 の完了条件に含めない。
- **完了条件:** URL 直接指定とカタログ経由が同じ確認・登録結果となり、キャンセル・衝突・通信/保存/起動失敗を表示し、既存ユーザー登録情報を一覧・更新・解除できる。

---

**履歴注記:** 以下の旧 Phase 7 は削除せず保存する。「パッケージ」「最新バージョン」「検証ステータス」は軽量アプリ情報として再定義する。PWA による外部アプリのオフライン起動保証は撤回。theme/cli の汎用配布、即時コード再読込み、Void 採用、旧 API 名は現在の確定要件ではない。`registerFromUrl` は登録を行い、コード実行は AppManager 側の Native import で行う。

### 旧Phase 7: eskpt Registry Service & Client Integration — 当初構想

**目的:** Void.cloud (`https://void.cloud/`) を活用して ESKit 専用の分散型パッケージレジストリサービス「eskpt」を開発し、ESKit クライアント（ESKish / GUI Store / Web連携）と統合する。  
**完了条件:** 開発者が外部ホスティングしたアプリ/テーマ/CLIを eskpt にインデックス登録でき、ESKish や GUI App Store から検索・1クリックインストールできる。

### 設計方針・決定事項
- **リポジトリ:** `eskpt` (独立リポジトリ, Void.cloud / Vite ベース)
- **インデックス型レジストリ (分散ホスティング):**
  - パッケージ実体（コード・画像・スタイル）は開発者自身の GitHub Pages / Cloudflare Pages / Vercel 等にホスト。
  - eskpt サービスはパッケージのメタデータ（`define.json` / `theme.json`）、バージョン、カテゴリ、検証ステータス、URL をインデックス（Void DB/KV）として管理・検索APIを提供。
  - ホスティングのストレージ負荷や著作権・バイナリ管理の負担を抑え、極めて軽量かつ堅牢なエコシステムを実現。
- **パッケージ種別:** 1. `app`: ESKit アプリケーション / 2. `theme`: ESKit テーマ / 3. `cli`: ESKish 拡張コマンド
- **ロード方式 (ハイブリッド):** 基本はホスティング URL を `registerFromUrl` で動的 `import()`、PWA Service Worker によりキャッシュ（旧構想）

### `eskpt` サービス仕様 (Void.cloud)
- **API エンドポイント:** `GET /api/v1/packages`, `GET /api/v1/packages/:id`, `GET /api/v1/search?q=...`, `POST /api/v1/packages`
- **Web UI (Void フロントエンド):** パッケージカタログ・検索画面、パッケージ詳細ページ（README, スクリーンショット, 要求権限一覧, 「Install to ESKit」ボタン）、パッケージ登録フォーム

### ESKit クライアント統合
1. **ESKish 組み込みコマンド `eskpt`:** `search <query>`, `info <pkgId>`, `install <pkgId|url>`, `uninstall <pkgId>`, `list`, `update [pkgId]`
2. **GUI パッケージマネージャーアプリ (`apps/store/`):** Hamon テンプレート、おすすめ、カテゴリ別一覧 (アプリ / テーマ / ツール)、検索バー、パッケージカード、詳細モーダル、1 クリック「インストール」「開く」「アンインストール」ボタン
3. **URL プロトコル・インストール連携:** `https://eskit.local/?install=<url>` パラメータにより、開いた瞬間にインストール確認ダイアログを自動ポップアップ

**関連ファイル (ESKit 側):** `apps/eskish/` (eskpt コマンド追加), `apps/store/` (新規 GUI アプリ), `system/system.js` (起動時 install パラメータハンドリング)

</details>

---

### Phase 12: Developer Experience — Portal・サンプル・AI 向け資料

- **12.1 ガイド・API・サンプル:** `eskit-docs` 上で `AppContext`、Manifest v1、同一 Realm 信頼モデル、kitstrap2 トークン、Hamon / Vanilla / 外部フレームワーク境界のサンプル、AI 向け `llms.txt` / `llms-full.txt` を整備する（Hamon は公式選択肢として扱い必須依存にはしない）。
- **12.2 Portal・Playground:** 実現性・維持コストを ADR-DOCS-001 で評価したうえで、コンポーネントギャラリーと「信頼済みコード向け開発 Playground」を段階導入する（第三者コードの安全サンドボックスとしては扱わず、通常データを置かない専用プロファイル手順を示す）。

<details>
<summary>Phase 12 詳細要件・リスク/完了条件 と 旧 Phase 8（Blume Developer Portal 当初構想）履歴</summary>

- **方針・対象・依存・リスク・完了条件:** 採択・実装・検証済み契約から資料を整備し、全エコシステム完成を待たない（統合ショーケースのみ Phase 11 依存）。対象は独立 `eskit-docs`、ESKit の将来 `README`/`API`/サンプル、kitstrap2 公開契約・`eskpt` 配布ガイド。提案 API を現行 API として公開することや、ライブ編集を安全な実行・権限/ローカル認証を隔離保証と説明してしまうことを避け、バージョン対応資料・ブラウザ再現サンプル・AI 向け参照一覧が API 資料と一致する状態を完了条件とする。
- **12.1 詳細:** 取得・初期化失敗、終了 cleanup、選択ファイルアクセス、複数インスタンス、同意取消を体験できるサンプルを整備（ESKit 本体にビルド依存を追加しない。`README.md`/`API.md` の更新も該当実装 Issue に含める）。AI 資料では System 内部 API を公開 Facade と混同せず、禁止した前提と ADR リンクを整える（AI 機能自体の採用は別選定）。
- **12.2 詳細:** Blume の特定機能や AI アシスタント存在を未確認のまま前提にしない。旧 `iframe` 連携は表示埋め込み案の履歴であり、セキュリティ境界として採用しない。

---

**履歴注記:** 以下は当初の Blume・Astro Islands・iframe・AI 機能の構想を保存したもの。「サンドボックス」は安全な第三者アプリ隔離の意味では採用しない。具体的機能の利用可否は ADR-DOCS-001 で確認し、隔離 Runtime 実装を依存条件にしない。

### 旧Phase 8: Blume Developer Portal & Live Playground — 当初構想

**目的:** Blume (`https://useblume.dev/`) を用いて、ドキュメント・チュートリアル・コンポーネントカタログ・Live Playground・eskpt ショーケースを統合した総合開発者ポータルを構築する。  
**完了条件:** ブラウザ上で ESKit / Hamon アプリをライブ編集・検証できる Playground、および AI 向け `llms.txt`、API リファレンスが完備されたポータルが公開される。

- **リポジトリ:** `eskit-docs` (独立リポジトリ, Blume / Astro + Vite ベース)
- **対象読者:** ESKit を使ってアプリ・テーマを開発したいエンジニア & AI コーディングエージェント
- **構成:**
  1. **開発者ガイド & チュートリアル:** 入門、アプリ開発ガイド、Hamon ガイド、テーマ・外観ガイド、配布・公開ガイド
  2. **API リファレンス:** コア API、Web Components 仕様
  3. **コンポーネントギャラリー (kitstrap2 & Elements)**
  4. **Live Playground / サンドボックス:** Astro Islands / iframe 連携によるライブ編集・リアルタイムプレビュー
  5. **AI アシスタント & エージェント最適化:** `llms.txt` / `llms-full.txt`、Ask AI
  6. **eskpt ショーケース & 1 クリックインストール連携:** 「Install to ESKit」ボタン

</details>

---

## 6. 完了済み履歴（Phase 1〜6 の設計メモ）

Phase 1〜6 は実装済みです。当時の設計判断やファイル別の経緯は、以下の折りたたみ内に記録として保持しています（現行の正確な API 仕様は [API.md](API.md) を参照してください）。

- **イベント一覧 / 権限一覧:** 重複を避けるため [API.md — システムイベント一覧](API.md#36-systemevents--イベントバス--システムイベント一覧) と [API.md — 権限モデル](API.md#15-権限モデル) を正本としています。

<details>
<summary>Phase 2: Window Management — ウィンドウ管理 ✅（詳細実装メモ）</summary>

**調査注記:** 以下は当初の実装記録。Windowの操作実装は存在するが、ESKitAppのfocus/blur/minimize等へのLifecycle配送は9.1で整理・検証する。

**目的:** デスクトップ OS らしいウィンドウ操作を実現する。  
**完了条件:** 複数ウィンドウのドラッグ・リサイズ・最小化・最大化・復元・スナップ・Z-order が動作する。  
**ステータス:** 実装済み

### `system/elements/window/main.js` — ESKitWindowElement 強化

**状態機械:**
```
normal ↔ minimized
normal ↔ maximized
(snapped は normal の一種、_prevRect で復元)
```

**追加メソッド:**
```js
class ESKitWindowElement extends HTMLElement {
  _state:    "normal" | "minimized" | "maximized"
  _prevRect: { left, top, width, height } | null

  focus(): void        // z-index 最前面 + .focused クラス
  minimize(): void
  maximize(): void
  restore(): void
  snap(side: "left" | "right"): void
}
```

**タイトルバー構造:**
```html
<div class="app-header">
  <span class="app-title">…</span>
  <div class="app-controls">
    <button class="btn-minimize">–</button>
    <button class="btn-maximize">□</button>
    <button class="btn-close">✕</button>
  </div>
</div>
```

**ドラッグ:** `.app-header` の `pointerdown/pointermove/pointerup` + `setPointerCapture`

**リサイズ:** 8 方向ハンドル (`.resize-n/s/e/w/ne/nw/se/sw`) + pointer events。`MIN_W=220, MIN_H=120`

**スナップ:** `pointerup` 時の `clientX/Y` で判定:
- `y <= 8` → `maximize()`
- `x <= 8` → `snap("left")`
- `x >= innerWidth - 8` → `snap("right")`

### `system/window.js` — ESKitWindowSystem 変更

- `open(uuid)`: カスケード配置 (offset `30 + 28 * n`)、`appElement.focus()` で前面に
- `getAllElements()`: 全ウィンドウ要素取得 (タスクバーから利用)

**関連ファイル:** `system/elements/window/main.js`, `system/elements/window/style.js`, `system/window.js`

---

</details>

<details>
<summary>Phase 3: Desktop Shell — シェル UI ✅（詳細実装メモ）</summary>

**目的:** コンテキストメニュー・スポットライト検索・クイック設定・ウィンドウアニメーションを追加し、モダン OS らしいシェル体験を実現する。  
**完了条件:** 右クリックメニュー・Ctrl+Space 検索・クイック設定パネル・ウィンドウ開閉アニメーションが動作する。  
**ステータス:** 実装済み

> **Note:** タスクバー (`eskit-taskbar`) とランチャー UI 刷新 (`eskit-launcher`) は Phase 1 で実装済み。

### `system/elements/context-menu/` (新規)

**ESKitContextMenuElement:**
```js
show(x: number, y: number, items: MenuItem[]): void
hide(): void
// MenuItem: { label: string, action: () => void } | { separator: true }
```
- デスクトップ右クリックでデフォルトメニューを表示:
  - 「ランチャーを開く」→ `launcher:toggle` 発行
  - 「シェルモード切替」→ `System.setShellMode()`
  - 区切り線 + 将来の拡張 (壁紙変更・設定を開く 等)
- `contextmenu` イベントを `window.js` の `#initContextMenu()` でハンドル
- Popover API で表示 (`popover="manual"`)、画面端でポジション自動補正
- 他クリック (`pointerdown` outside) / Escape キーで `hide()`

### `system/elements/beacon/` (新規)

**ESKitBeaconElement** — グローバル検索オーバーレイ:
```js
show(): void
hide(): void
// Ctrl+Space / Cmd+Space でトグル
```
- `position: fixed; inset: 0; z-index: 20000` のオーバーレイ
- 上部中央に検索バー (`<input>`) を配置。フォーカス自動付与
- `System.registry.search(query)` でアプリ候補をリアルタイム表示
- 候補クリック → `System.loadApp(manifest._dir)` → `hide()`
- Enter キーで最上位候補を起動
- `keydown` を `window` でキャプチャ: `Ctrl+Space` でトグル、`Escape` で閉じる
- 将来的に VFS ファイル検索も統合 (Phase 6)

### `system/elements/quick-settings/` (新規)

**ESKitQuickSettingsElement** — タスクバーのシステムトレイから展開するパネル:
```js
show(anchorEl: HTMLElement): void
hide(): void
toggle(anchorEl: HTMLElement): void
```
- CSS Anchor Positioning で時計ボタンの直上に `position-area: top span-right` 配置
- パネル内容:
  - **シェルモード:** desktop / mobile の切替トグル
  - **明暗テーマ:** OS に連動 (`prefers-color-scheme`) / ライト / ダーク の 3 択 (Phase 5 テーマ実装後に有効化)
  - **システム情報:** 起動中プロセス数、FS 使用量 (Phase 5 連携)
- `ESKitTaskbarElement` が時計要素 (`#clock`) のクリックイベントで `toggle()` を呼ぶ
- 外側クリック / Escape で `hide()`

### ウィンドウ開閉アニメーション

**`system/elements/window/style.js` 追加:**
- `@starting-style` + `transition` でウィンドウのスケール・フェードイン (`scale(0.92)` → `scale(1)`)
- `prefers-reduced-motion: reduce` でアニメーション無効化 (アクセシビリティ)

### `system/system.js` — `initUI()` 実装

- コンテキストメニュー・スポットライト・クイック設定の初期化
- グローバルキーバインド (`Ctrl+Space`) の登録
- `system:ready` イベント後に実行

**関連ファイル:** `system/elements/context-menu/main.js`, `style.js` (新規), `system/elements/beacon/main.js`, `style.js` (新規), `system/elements/quick-settings/main.js`, `style.js` (新規), `system/elements/window/style.js` (変更), `system/elements/desktop/main.js` (変更), `system/elements/taskbar/main.js` (変更), `system/system.js` (変更)

---

</details>

<details>
<summary>Phase 3.5: Hamon — リアクティブテンプレートエンジン ✅（詳細実装メモ）</summary>

**目的:** ESKit アプリ開発における以下の課題を解決するリアクティブテンプレートエンジン「Hamon」を導入する。  
**完了条件:** Hamon テンプレートで記述したアプリが、シグナル変更で自動 DOM 更新・イベント自動登録/解除・条件分岐のリアクティブ切替を行える。既存の文字列テンプレートアプリも変更なしで動作する (後方互換)。  
**ステータス:** 実装済み

### 解決する課題

1. **イベントリスナーの手動 add / remove** — `@click` 属性構文で自動登録、スコープ dispose で自動解除
2. **状態変化に合わせた手動 DOM 更新** — シグナルに依存する DOM ノードを直接・最小限に更新
3. **条件分岐・リスト描画の煩雑な命令的記述** — `kit-if` / `kit-else` ディレクティブ、`list()` ヘルパー

### 設計方針・決定事項

- **リアクティビティ:** シグナル方式 (VDOM なし)。各シグナルに依存する DOM ノードを直接更新する (SolidJS に近い方式)
- **テンプレート:** タグ付きテンプレートリテラル `hamon` + `kit-` ディレクティブ
- **イベント:** `@click` 形式 (属性構文)
- **属性バインド:** `:value` 形式
- **条件分岐:** `kit-if` / `kit-else` 属性ディレクティブ
- **リスト描画:** `list(itemsFn, renderFn)` ヘルパー関数
- **単一ファイル:** `system/hamon.js` に全実装を収める (ビルド不要哲学)
- **後方互換:** 文字列テンプレートは従来どおり `innerHTML` でマウント

### `system/hamon.js` — リアクティブプリミティブ (新規)

**signal(initial):**
```js
const count = signal(0);
count.value;      // 0 (get — 実行中 effect があれば依存登録)
count.value = 1;  // set — 依存する effect を再実行
count.peek();     // 依存追跡なしで値を読む
```

**computed(fn):**
```js
const double = computed(() => count.value * 2);
double.value; // 2 (読み取り専用、依存元が変われば自動再計算)
```

**effect(fn):**
```js
const dispose = effect(() => {
  console.log(count.value); // count が変わるたびに再実行
  return () => { /* クリーンアップ */ };
});
dispose(); // 手動解除
```

**HamonScope:**
```js
const scope = new HamonScope();
const s = scope.signal(0);
scope.effect(() => console.log(s.value));
scope.onDispose(() => { /* 任意のクリーンアップ */ });
scope.dispose(); // スコープ内の全 effect を一括解除
```

### `system/hamon.js` — テンプレートエンジン

**`hamon` タグ付きテンプレートリテラル:**
```js
import hamon, { signal } from "system/hamon.js";

const count = signal(0);
const fragment = hamon`
  <button @click=${() => count.value++}>
    Count: ${() => count.value}
  </button>
  <input :value=${() => count.value} :disabled=${() => count.value > 10}>
  <p kit-if=${() => count.value > 5}>High!</p>
  <p kit-else>Low</p>
`;
// fragment: リアクティブな DocumentFragment
// fragment._scope: HamonScope (dispose で全バインディング解除)
```

**テキスト補間:**
- `${value}` — 静的値をそのまま挿入
- `${() => expr}` — 関数: effect で自動更新される Text ノード (戻り値が Node/Fragment なら DOM 挿入)
- `${signal}` — Signal の `.value` をバインド

**イベントバインディング `@event`:**
- `@click=${handler}` → `addEventListener("click", handler)`
- scope dispose 時に自動 `removeEventListener`

**属性バインディング `:attr`:**
- `:value=${signal}` / `:disabled=${() => bool}` / `:class=${() => str}`
- `value`, `checked`, `selected`, `disabled` は DOM プロパティ直接設定
- その他は `setAttribute` / `removeAttribute`

### `system/hamon.js` — ディレクティブ

**`kit-if` / `kit-else`:**
```html
<div kit-if=${() => show.value}>表示</div>
<div kit-else>非表示</div>
```
- Comment ノードをアンカーとして位置を記憶
- 条件の真偽で DOM 挿入/除去 (ノード実体は保持し再生成しない)
- `kit-else` は直前の `kit-if` 要素の兄弟要素として連動

**`list()` リスト描画ヘルパー:**
```js
const items = signal(["A", "B", "C"]);
hamon`
  <ul>
    ${list(() => items.value, (item, i) => hamon`<li>${item}</li>`)}
  </ul>
`;
```
- 配列シグナルの変化に応じてリスト部を再レンダー（現状は全体再構築）
- 将来的には各アイテムの Fragment `_scope` を追跡し、除去時に dispose する差分更新に対応予定

### ESKitApp 統合

**`system/app.js` 変更:**
- `this.hamon` プロパティ: `HamonScope` の遅延生成ゲッター
- テンプレートに `hamon` タグ関数の戻り値 (DocumentFragment) を設定可能

**`system/window.js` 変更:**
- `open()` メソッド内でテンプレートの型判定:
  - `DocumentFragment` → `templateEl.appendChild(fragment)` (Hamon パス)
  - `string` → `templateEl.innerHTML = template` (後方互換パス)
- Hamon テンプレートの `_scope` をアプリインスタンスに紐付け

**`system/system.js` 変更:**
- `closeApp()` 内で `app._hamonScope?.dispose()` を呼び出し、全 effect を一括解除

### Hamon を使ったアプリの例 (before / after)

**Before (手動 DOM 操作):**
```js
export default class CounterApp extends ESKitApp {
  static template = html`<button id="btn">Count: 0</button>`;
  initialize() {
    let count = 0;
    const btn = this.querySelector("#btn");
    btn.addEventListener("click", () => {
      count++;
      btn.textContent = `Count: ${count}`;
    });
  }
}
```

**After (Hamon):**
```js
import hamon, { signal } from "system/hamon.js";
export default class CounterApp extends ESKitApp {
  constructor() {
    super();
    const count = signal(0);
    this.template = hamon`
      <button @click=${() => count.value++}>
        Count: ${() => count.value}
      </button>
    `;
  }
}
```

※ `WindowSystem.open()` は `initialize()` より前に `template` をマウントするため、Hamon テンプレートは constructor（または static `template`）で設定する。`initialize()` はマウント後のイベント購読・初期データ取得などに引き続き利用する。

### 将来の拡張 (Phase 3.5 スコープ外)

- **`kit-model` 双方向バインド:** `:value` + `@input` の頻出パターン用ショートハンド
- **テンプレートキャッシュ:** tagged template の `strings` 参照同一性を利用した WeakMap キャッシュ
- **既存システム要素の Hamon 化:** taskbar, launcher 等の段階的移行 (オプトイン)

**関連ファイル:** `system/hamon.js` (新規), `system/app.js` (変更), `system/window.js` (変更), `system/system.js` (変更)

---

</details>

<details>
<summary>Phase 4: Multi-User Foundation — ユーザー概念導入 ✅（詳細実装メモ）</summary>

**調査注記:** 以下の「分離」はESKit API経由の通常操作におけるACLを指す。同一Realm・Originの悪意あるコードからの隔離ではない。現行コードには空パスワードの既定管理者を自動作成・ログインする経路があり、当初の初回ログイン案とは異なる。

**目的:** ユーザー概念を導入し、ログインセッション・ホームディレクトリ分離・所有者/モードに基づくアクセス制御を実現する。  
**完了条件:** 管理者作成・ログイン・ユーザー切替・ユーザーごとの権限分離・`/home/{userId}` 分離が動作し、`/home/user` 依存が除去される。  
**ステータス:** 完了

### 決定事項

- **パス規約:** `/home/user` は廃止し、`/home/{userId}` に統一
- **認証:** ローカル完結のパスワードハッシュ (Web Crypto / PBKDF2)
- **ロール:** 管理者 1 名 + 一般ユーザー
- **共有領域:** `/shared` を導入し、アクセス制御対象に含める
- **権限分離:** 同一アプリでもユーザーごとに runtime 権限を独立管理
- **カーネル API とアプリファサードの分離:** `System.fs` 等の直接呼出しはカーネル・システム内部専用とし、アプリからは `this.fs` (FS), `this.sendMessage` (IPC), `this.listProcesses` (System Info) 等の権限検証ファサードの利用を規約化
- **特権保護:** 管理者作成 (`isAdmin: true`) およびユーザー削除は管理者セッションを必須化
- **ディレクトリ階層整合性:** ディレクトリの `rename` 時に配下の子孫エントリを同一トランザクションで再帰的更新

### `system/users.js` (新規)

**ESKitUsers** — ユーザー管理・セッション管理:
```js
class ESKitUsers {
  async init(): Promise<void>
  list(): User[]
  getCurrent(): User | null
  async create({ id, name, password, isAdmin }): Promise<User>
  async delete(id: string): Promise<void>
  async login(id: string, password: string): Promise<User>
  logout(): void
}
```

**User モデル:**
```ts
type User = {
  id: string;
  name: string;
  isAdmin: boolean;
  passwordHash: string;
  salt: string;
  createdAt: number;
  disabled?: boolean;
};
```

- ストレージ: `localStorage` (ユーザー一覧 / 現在セッション)
- ハッシュ: PBKDF2 (SHA-256) + ランダム salt
- 初回起動時は管理者ユーザー（パスワードなし）を自動作成して自動ログイン
- ユーザー ID: 1〜31 文字の英小文字開始文字列 (`/^[a-z][a-z0-9_-]{0,30}$/`)
- 管理者保護: 初回以降の `isAdmin: true` 作成および `delete()` は管理者セッションを必須化

### `system/system.js` — 起動シーケンス変更

```text
ESKitSystem.constructor()
  └─ #boot() [async]
       ├─ fs.init()
       ├─ users.init()
       ├─ #initBaseDirs()         /home, /shared, /system, /apps
       ├─ #ensureDefaultAdmin()   デフォルト管理者自動作成（自動ログイン）
       ├─ #ensureLogin()          ログイン（初回は自動ログインで通過）
       ├─ #initCurrentUserDirs()  /home/{userId}/desktop など
       ├─ new ESKitWindowSystem
       ├─ #registerBuiltinApps()
       ├─ initUI()
       └─ events.emit("system:ready")
```

### `system/filesystem.js` — owner/mode 導入

**エントリ形式拡張:**
```js
{ path, parent, type, content, owner, mode, createdAt, modifiedAt }
```

- デフォルト mode: ESKit 独自の可読オブジェクト形式
  - file: `{ owner: {read:true, write:true}, others: {read:false, write:false} }`
  - dir:  `{ owner: {read:true, write:true}, others: {read:true, write:false} }`
- `stat()` 返却に `owner`, `mode` を追加
- `read/write/readdir/remove/rename` でアクセス制御を実施
  - 一般ユーザー: 自身のホーム中心
  - 管理者: システムポリシー上許可された範囲で横断アクセス可
- ディレクトリ `rename()` は子孫エントリを再帰的にパス更新

### ログイン UI / 切替 UI

- `system/elements/login-screen/` (新規): ログイン画面
- `system/elements/quick-settings/` (変更): 現在ユーザー表示 / ログアウト / 切替
- `system/elements/drawer/` (変更): モバイル導線の追加

### マイグレーションと互換

- 旧 `/home/user` 依存コードは段階的に `/home/{userId}` へ置換
- 旧権限キーはユーザー単位キーへ移行 (`userId` を含む)
- 破壊的変更を許容する開発方針に従い、必要時は初期化リセットを許容

**関連ファイル:** `system/users.js` (新規), `system/system.js` (変更), `system/filesystem.js` (変更), `system/permissions.js` (変更), `system/app.js` (変更), `system/elements/login-screen/` (新規), `system/elements/quick-settings/` (変更), `system/elements/drawer/` (変更), `apps/test/` (変更)

---

</details>

<details>
<summary>Phase 4.5: ESKish — ターミナルアプリ ✅（詳細実装メモ）</summary>

**調査注記:** 以下の権限一覧は当初案。現行define.jsonは `user.info` を含み、`user.manage` は含まない。evalとVFS内CLI拡張は信頼済みコードを実行する開発機能。既存install/uninstall連携をPhase 11で再利用する。

**目的:** ESKit のマルチユーザー・権限モデル・ファイルシステム・プロセス管理をコマンドラインから操作・検証できる標準ターミナルアプリ「ESKish」を導入する。  
**完了条件:** ターミナルウィンドウからファイル操作・プロセス管理・ユーザー確認・JS式評価を実行でき、コマンド履歴・カレントディレクトリ表示が動作する。  
**ステータス:** 完了

> 詳細は [API.md](API.md#41-eskish--標準ターミナル環境) を参照

### 設計方針・決定事項

- **実行モデル:** Unix 風シェル体系に特化しつつ、コマンド名は **EcmaScript / ESKit API 風の独自命名** (`readFile`, `writeFile`, `readDir`, `makeDir`, `remove`, `rename`, `changeDir`, `listProcesses`, `loadApp`, `closeApp`, `currentUser`, `eval` 等) を採用
- **JavaScript 実行:** `eval <code...>` コマンドに限定し、現在ログイン中のユーザー権限（`this`, `this.fs`, `System`）で実行
- **CWD (作業ディレクトリ):** 初期値は `/home/{userId}`。相対パスおよび `~` (ホーム展開) をサポート
- **プロンプト形式:** `{userId}@eskit:{path}$ ` (ホーム配下は `~` で短縮表示)
- **UI 構造:** プレーンテキスト主体の軽量ターミナル (テキストログ、`↑`/`↓` コマンド履歴、自動スクロール)
- **組み込み登録:** `system/system.js` の `#registerBuiltinApps()` に `"apps/eskish/"` として常備

### `apps/eskish/` (新規)

- `define.json`: マニフェスト (要求権限: `fs.read`, `fs.write`, `system.info`, `notifications`, `ipc`, `user.info`, `user.manage`)
- `main.js`: `ESKishApp` クラス (CWD 管理、パス解決、コマンドパーサー、履歴管理)
- `style.js`: ターミナル UI スタイル (ダークモノスペーステーマ)

**関連ファイル:** `apps/eskish/define.json` (新規), `apps/eskish/main.js` (新規), `apps/eskish/style.js` (新規), `system/system.js` (変更)

---

</details>

<details>
<summary>Phase 4.8: Icon System — アイコンセットと Lucide Icons 統合（詳細実装メモ）</summary>

**目的:** 絵文字や記号文字に依存していたシステム UI（ウィンドウ操作、コンテキストメニュー、Beacon、タスクバー、ランチャー、ドロワー、クイック設定、ログイン画面等）およびアプリのアイコン表示を刷新し、**アイコンセット (Icon Set)** の概念に基づいた一貫性のある Lucide Icons 基盤を導入する。  
**完了条件:** `<eskit-icon set="..." name="...">` Web Component および `icon(set, name, options)` ヘルパーが動作し、`System.icons` レジストリによりセット単位でアイコンが管理・描画され、`define.json` マニフェストの `icon` オブジェクト指定が解釈・表示される。  
**ステータス:** 完了

### 設計方針・決定事項

- **アイコンセット (Icon Set) モデル:** アイコンは単一の `name` ではなく、**`set` (アイコンセット名) と `name` (アイコン名)** の 2 つのキーで常に明示的に解決する（`<eskit-icon set="lucide" name="search">`）。
- **ビルド不要・完全ローカル自己完結:** 外部 CDN や npm ビルドに一切依存せず、`system/icons.js` に標準の `"lucide"` アイコンセットの SVG 定義を同期マップとして保持する。
- **Web Component `<eskit-icon>`:**
  - 属性: `set`, `name`, `size`, `stroke-width`, `color`
  - スタイル: `display: inline-flex`, `vertical-align: middle`, `color: currentColor`, デフォルトサイズ `1em`。CSS 変数 `--eskit-icon-size`, `--eskit-icon-stroke-width` によるオーバーライドに対応。
- **ヘルパー関数 `icon(set, name, options)`:**
  - Hamon テンプレートや動的 DOM 生成向けに、`<eskit-icon>` 要素または SVG ノードを返す関数を提供。
- **マニフェスト (`define.json`) 形式:**
  - `icon` フィールドはオブジェクト形式 `{ type: "set" | "image", ... }` で統一:
    - アイコンセット: `{ "type": "set", "set": "lucide", "name": "terminal" }`
    - 画像ファイル: `{ "type": "image", "src": "icon.png" }`

### `system/icons.js` — アイコンレジストリ (新規)

**ESKitIcons:**
```js
class ESKitIcons {
  registerSet(setId: string, icons: Record<string, string>): void
  get(setId: string, name: string): string | null
  has(setId: string, name?: string): boolean
  listSets(): string[]
  listIcons(setId: string): string[]
}
```

- **組み込みセット (`lucide`):**
  - OS 起動時に `system/icons.js` 内の主要 Lucide アイコン（約50〜100種: ウィンドウ制御、検索、設定、ファイル、ターミナル、電源、ユーザー、テーマ、各種状態表示等）を `"lucide"` セットとして同期登録。
- **アプリによる拡張:**
  - アプリやプラグインは `System.icons.registerSet("my-app-set", { icon1: "<svg...>...", ... })` により独自のアイコンセットを登録可能。

### `system/elements/icon/` (新規)

**ESKitIconElement (`eskit-icon`):**
```html
<eskit-icon set="lucide" name="search" size="18"></eskit-icon>
```
- Shadow DOM 内で SVG を描画。`currentColor` に追従。
- `observedAttributes`: `["set", "name", "size", "stroke-width", "color"]`
- `set` または `name` 変更時に `System.icons.get(set, name)` を再取得して描画。存在しない場合はフォールバック表示。

### 既存 UI / アプリの Lucide アイコン置換スコープ

| コンポーネント | 対象箇所 | 置換前 | 置換後 (`set="lucide"`) |
|--------------|---------|-------|------------------------|
| `eskit-window` | タイトルバー操作ボタン | `–`, `□`, `✕` | `minus`, `square` / `maximize-2`, `x` |
| `eskit-context-menu` | デフォルトメニュー項目 | `💠`, `🔍`, `🔄` | `monitor-smartphone`, `search`, `refresh-cw` |
| `eskit-beacon` | 検索バー・結果フォールバック | `🔍`, `🪄` | `search`, `sparkles` |
| `eskit-launcher` | ランチャーボタン・アプリアイコン | `🪄` | マニフェストの `icon` または `sparkles` |
| `eskit-drawer` | ドロワーアプリアイコン | `🪄` | マニフェストの `icon` または `sparkles` |
| `eskit-quick-settings` | モード、テーマ、システム項目 | 文字/記号 | `monitor-smartphone`, `sun`, `moon`, `cpu`, `hard-drive` |
| `eskit-login-screen` | 入力欄・ボタン | 文字 | `user`, `lock`, `arrow-right` |
| `apps/eskish/` | マニフェスト `icon` | `"icon.png"` | `{ "type": "set", "set": "lucide", "name": "terminal" }` |
| `apps/welcome/` | マニフェスト `icon` | `"icon.png"` | `{ "type": "set", "set": "lucide", "name": "sparkles" }` |
| `apps/test/` | 検証状態アイコン | `⏳`, `✅`, `❌` | `clock`, `check-circle-2`, `x-circle` |

**関連ファイル:** `system/icons.js` (新規), `system/elements/icon/main.js` (新規), `system/elements/icon/style.js` (新規), `system/manifest.js` (変更), `system/window.js` (変更), `system/system.js` (変更), 各種既存要素・アプリ (変更)

---

</details>

<details>
<summary>Phase 5: System Services — システムサービス ✅（詳細実装メモ）</summary>

**調査注記:** 以下は当初設計の履歴。テーマと言語設定の現在の保存先は `/home/{userId}/.config/theme.json` / `i18n.json` のVFSであり、localStorage案を置換している。組み込みテーマ・壁紙は `system/themes/presets.js`。旧light/darkファイル案とAPI例の差異は9.2と将来のAPI資料更新で整理する。

**目的:** テーマシステム、通知、i18n、設定アプリの基盤サービスを実装する。  
**完了条件:** 組み込み・外部テーマの切替で OS 全体の見た目が即座に変わり、通知が表示・自動消去され、言語切替が反映される。  
**ステータス:** 完了

### `system/theme.js` — テーマエンジン (新規)

**設計基盤:** kitstrap2 の CSS 変数システム上に構築する。`system/main.css` で `--eskit-*` 変数を `var(--kit-*)` にブリッジ済みのため、`--kit-*` 変数を上書きするだけで Shadow DOM を含む全要素に即時反映される。

**テーマオブジェクト形式:**

```json
{
  "id": "catppuccin-mocha",
  "name": "Catppuccin Mocha",
  "dark": true,
  "vars": {
    "--kit-color-primary": "#cba6f7",
    "--kit-fg":            "#cdd6f4",
    "--kit-bg":            "#1e1e2e",
    "--kit-bg-secondary":  "#181825"
  },
  "wallpaper": "linear-gradient(135deg, #1e1e2e, #181825)"
}
```

**API:**

```js
class ESKitTheme {
  get current(): string                // 現在のテーマ ID
  get list(): ThemeMeta[]              // 利用可能なテーマ一覧
  apply(id: string): void              // 組み込みテーマを適用
  applyVars(
    vars: Record<string, string>,
    dark?: boolean
  ): void                              // 変数セットを直接適用 (カスタムテーマ)
  async load(url: string): Promise<ThemeMeta>  // 外部 URL から theme.json を fetch・登録
  reset(): void                        // システムデフォルトに戻す
  setWallpaper(value: string): void    // 壁紙 CSS 値 (url() / gradient)
  export(): string                     // 現在のテーマを JSON 文字列でエクスポート
}
```

- 組み込みテーマ: `system/themes/light.js`, `system/themes/dark.js` という静的 JS モジュールとして定義し、ES Modules の `import` で読み込む（ブート時の fetch を抑え、キャッシュを最大活用）。
- `localStorage` にテーマ ID とカスタム vars を永続化。起動時に自動復元
- 適用時に `system:theme-changed` イベントを発行
- 壁紙: `--eskit-wallpaper` CSS 変数 → `eskit-desktop` の `background` に反映

**外部テーマのインポートフロー (`System.theme.load(url)`):**

1. URL を受け取り `theme.json` を fetch
2. JSON スキーマバリデーション (必須: `id`, `name`, `vars`)
3. ユーザー確認ダイアログ: テーマ名・作者・変更変数数を提示（新設する汎用確認ダイアログ `eskit-dialog` を利用）
4. `applyVars()` で即時適用 → `localStorage` に保存
5. `ThemeMeta` を返却 (リストに追加)

**セキュリティ:**
- HTTPS URL のみ許可 (`http://` は即拒否)
- `vars` のキーは `--kit-*` または `--eskit-*` のみ許可 (任意プロパティ注入を防止)
- 外部テーマ読み込みには設定アプリ経由のユーザー操作を必須とする

### `system/elements/dialog/` (新規)

**ESKitDialogElement (`eskit-dialog`):**
- システム全体で利用できる汎用的な確認・メッセージ用ダイアログ要素。
- Popover API を用いて表示し、テーマのインポート確認やその他のシステム確認処理で再利用する。

### `system/i18n.js` — 多言語対応 (新規)

```js
class ESKitI18n {
  locale: Signal<string>                   // 現在の言語コード（Hamon シグナル）
  async load(lang: string): Promise<void>  // system/i18n/{lang}.json を fetch
  t(key: string, vars?: Record<string, string>): string  // テンプレート補間対応
  get current(): string                    // 現在の言語コード
  get available(): string[]
  extend(appId: string, lang: string, dict: Record<string, string>): void  // アプリ独自辞書マージ
  async loadAppDictionary(appDir: string, appId: string, i18nPath?: string): Promise<void>  // アプリ個別辞書の動的ロード
  getAppName(manifest: Manifest): string   // 多相型マニフェスト名解決
  getAppDescription(manifest: Manifest): string
  getPermissionDescription(permCode: string): string
  formatTime(dateOrTimestamp?: Date|number, options?: Intl.DateTimeFormatOptions): string
  formatDate(dateOrTimestamp?: Date|number, options?: Intl.DateTimeFormatOptions): string
}
```
- コア言語パック: `system/i18n/ja.json`, `system/i18n/en.json` (システム共通・OSメッセージ)
- アプリ個別言語パック: 各アプリの `i18n/{lang}.json` から起動時および言語切替時に動的オンデマンド取得
- `navigator.language` で起動時自動選択 → `localStorage` (`/home/{userId}/.config/i18n.json`) で永続化
- **リアクティブ UI 更新:** `locale` を Hamon のシグナルとして実装し、Hamon テンプレート内の `${() => System.i18n.t('key')}` のように参照することで、言語切替時に依存関係の自動追跡により UI が即座に自動更新される。
- 言語変更完了時には `system:locale-changed` イベントも発行する。

### `system/elements/notification/` (新規)

**ESKitNotificationContainerElement (`eskit-notification-container`):**
- 画面右上固定の通知用コンテナ要素。

**ESKitNotificationElement (`eskit-notification`):**
- `System.events.on("notification:show", handler)` で自動表示され、`eskit-notification-container` 内に順次追加される。
- トーストが縦に積み重なる（スタックする）設計。
- `@starting-style` + `transition` でスライドイン/アウト。
- クリックまたは `duration` 経過で自動的にコンテナから消去される。

### `apps/settings/` — 設定アプリ (新規)

**実装方針:** 新規の Hamon テンプレートエンジンを全面的に使用し、宣言的かつリアクティブに実装する。

タブ構成:
- **外観:** 組み込みテーマ選択グリッド・URL からテーマをインポート (`System.theme.load`)・壁紙グリッド (プリセット + VFS 画像選択 + カスタム壁紙サムネイル)・現在のテーマを JSON でエクスポート
- **言語:** `System.i18n.available` からドロップダウン選択
- **システム:** 実行中プロセス数・登録アプリ数
- **権限:** インストール済みアプリの権限一覧 + 個別取り消し UI

**関連ファイル:** `system/theme.js`, `system/themes/light.js`, `system/themes/dark.js`, `system/i18n.js`, `system/i18n/ja.json`, `system/i18n/en.json`, `system/elements/dialog/`, `system/elements/notification/`, `system/system.js`, `apps/settings/`

---

</details>

<details>
<summary>Phase 6: PWA & Sample Apps & Base Extensibility — PWA化と拡張基盤 ✅（詳細実装メモ）</summary>

**調査注記:** ✅・「完了」は当初の記録。コードは存在するが、本体PWAの事前キャッシュ範囲は部分実装で、今回はインストール・冷起動オフライン・SystemVerifier全PASSを確認していない。現行アイコンはSVGであり、下記の192/512画像は当初仕様。外部アプリのオフライン起動は保証しない。9.3・9.4で本体の受入条件を検証する。

**目的:** ESKit 本体を PWA 化してオフライン対応・アプリ化を実現し、外部アプリ/テーマのインストール基盤を完成させ、標準サンプルアプリ 4 種を整備し、全システムおよびアプリの完全な多言語対応 (i18n) 基盤を確立する。  
**完了条件:**
1. PWA としてブラウザにインストール可能でオフラインでも動作する。
2. 外部 URL からのアプリ/テーマ登録 (`registerFromUrl`, `theme.load`) が動作し、確認ダイアログが多言語表示される。
3. マニフェスト (`define.json`) が多相型多言語 (`string | { ja, en }`) および辞書パス宣言 (`i18n`) に対応している。
4. 全サンプルアプリ（Notepad, Calculator, Clock, FileManager）が個別辞書 (`apps/*/i18n/`) を備え、ハードコード文字列なしで動作する。
5. 言語切替時にウィンドウタイトル・タスクバー・アプリ内表示が即座に連動更新される。
6. SystemVerifier (`apps/test`) に Phase 6 テストスイートが追加され、全自動検証が PASS する。  
**ステータス:** 完了

### PWA 化仕様
- **キャッシュ戦略:** Network-First (フォールバックで Cache)
  - オンライン時は常に最新リソースを直接取得（開発時の即時反映・キャッシュ事故防止）
  - 通信不可時は Service Worker のキャッシュからレスポンス
- **構成ファイル:**
  - `manifest.webmanifest`: アプリ名、アイコン定義、`display: "standalone"`, `theme_color`, `background_color`
  - `sw.js`: Service Worker (コアシステム、CSS、アイコン、組み込みアプリ、アプリ個別辞書の事前キャッシュ + 動的フェッチキャッシュ)
  - `system/pwa.js`: Service Worker 登録 & 更新監視
  - `icons/`: PWA 用マニフェストアイコン (192x192, 512x512, maskable)

### マニフェスト (`define.json`) 多言語仕様
- **多相型 (Polymorphic) プロパティ:**
  - `name`: `string` または `{ "en": "...", "ja": "..." }`
  - `description`: `string` または `{ "en": "...", "ja": "..." }`
- **辞書パス宣言 (オプション):**
  - `"i18n": "./i18n/"` (未指定時は `./i18n/` をデフォルト探索)

### アプリ個別辞書 & 動的ローダー (`System.i18n.loadAppDictionary`)
- 各アプリディレクトリ配下に `i18n/ja.json`, `i18n/en.json` を配置。
- `System.loadApp()` 時に自動ロードし `System.i18n.extend()` にマージ。
- 言語切替 (`System.i18n.setLocale()`) 時に登録済み・実行中アプリの該当言語辞書を遅延取得・自動マージし、UI を即座にリアクティブ更新。

### `ESKitApp` ウィンドウタイトル自動同期
- アプリが個別タイトル（編集中ファイル名など）を設定しない限り、`ESKitApp` 基底クラスがマニフェストの多言語名（`System.i18n.getAppName`）を自動追従。
- `setTitle(title)` は文字列に加えて Signal や関数・i18n キーを受け入れ可能。
- `app:opened` イベントに `manifest: app._manifest` を含め、タスクバー側でも言語切替時にアプリ表示名を同期更新。

### サンプルアプリ (新規 4 アプリ)

| アプリ | 機能 | 利用 API | 宣言権限 | i18n 辞書 |
|--------|------|---------|---------|----------|
| `apps/notepad/` | テキストエディタ、仮想 FS へ保存/読込 | `this.fs.writeFile/readFile`, `this.showNotification` | `fs.read`, `fs.write`, `notifications` | `apps/notepad/i18n/{ja,en}.json` |
| `apps/calculator/` | 四則演算電卓 (キーボード入力対応) | `this.querySelector` | (なし) | `apps/calculator/i18n/{ja,en}.json` |
| `apps/clock/` | 時計 / ストップウォッチ / タイマー | `this.showNotification`, `System.i18n.formatDate/formatTime` | `notifications` | `apps/clock/i18n/{ja,en}.json` |
| `apps/filemanager/` | 仮想 FS ブラウザ、ファイル作成・削除・リネーム・PC 入出力 | `this.fs.*` 全 API | `fs.read`, `fs.write`, `notifications` | `apps/filemanager/i18n/{ja,en}.json` |

### システムメッセージ & 初期ファイル多言語化
- `system/registry.js`: 外部 URL インストール確認ダイアログを `System.i18n.t()` 化。
- `system/permissions.js`: 権限要求ダイアログのアプリアイコン・名前解決を多言語対応。
- 初期ユーザーディレクトリ作成: `/home/{userId}/desktop/Welcome.txt` および `documents/GettingStarted.md` を日英併記 (Bilingual) で生成。

**関連ファイル:** `manifest.webmanifest`, `sw.js`, `icons/`, `system/manifest.js`, `system/i18n.js`, `system/app.js`, `system/system.js`, `system/permissions.js`, `system/registry.js`, `apps/notepad/`, `apps/calculator/`, `apps/clock/`, `apps/filemanager/`, `apps/test/`

---

</details>

---

## 7. リポジトリ境界・Issue 粒度・予定ディレクトリ構成

### マルチリポジトリ境界

| リポジトリ | 所有する作業 | 他リポジトリとの受渡し |
|------------|--------------|------------------------|
| **ESKit** (本リポジトリ) | Bootstrap / 独立 Recovery、Kernel / Managers / Context、Registry / Manifest、VFS / Permissions、Intent / Lifecycle、Services、Store / ESKish、PWA、Browser Native テスト | 固定 CSS 取り込み、`eskpt` HTTP API、`docs` 向け公開 API（Node/npm 開発依存は置かない） |
| **kitstrap2** | SCSS・Vite ビルド・配布 CSS、汎用 tokens / components / utilities / reset / dark / a11y・CSS 契約刷新 | 固定版・commit・checksum・license・変更履歴を ESKit へ同期（正本を ESKit 内で fork しない） |
| **eskpt** | メタデータ・検索・公開者認証・Manifest URL・HTTP/OpenAPI・カタログ UI・運用 | Registry に渡す Manifest URL と表示情報（コード実体 Store は必須でない） |
| **eskit-docs** | Blume 構想の Portal・チュートリアル・API・サンプル・Playground・AI 資料 | 実装版と ADR リンク、kit/ESKit tokens、信頼・URL 配布・移行ガイド |

各リポジトリは別 Issue・PR・版で変更し、`kitstrap2`・`eskpt`・`docs` 側のビルド環境を ESKit 本体の起動・開発・テストへ要求しない。

### Coding Agent 向け Issue の粒度

各 Phase を 1 つの巨大 Issue にせず、作業 Issue ごとに以下を明記して進める。

1. 目的と現行コードの根拠、担当リポジトリ・対象モジュール。
2. 採択済み直接 ADR と必要成果物、未決定箇所・質問先。
3. 実装する API・状態・保存形式と移行対象、対象外。
4. 正常・拒否・取消・失敗・cleanup の受入条件、Native case／手動手順。
5. API 資料更新・非推奨化・必要ならデータ移行／リセット条件。
6. 実装状態と検証結果を別々に記録し、関連 Issue・PR・版を紐付ける。

> 未採択の設計（Core 公開 API、スコープ保存形式、Manifest 互換範囲、CSS Layers/Reset、URL・CSP 例外、`eskpt` 認証/DB/運用、Portal 構成）は、実装前に直接 ADR の未決定事項をユーザーへ確認し、未決定のまま実装へ固定しない。

### 今後追加予定の主なファイル（ESKit 本体）

現在のファイル構成は [README.md](README.md#ディレクトリ構成) を参照してください。Phase 7〜11 で以下を追加予定です。

```text
recovery.html            (Phase 7.2 - 未実装: OS 非依存の診断・修復入口)
recovery.js              (Phase 7.2 - 未実装: Native API による診断・確認付き修復)
recovery.css             (Phase 7.2 - 未実装: 独立した最小スタイル)
tests/                   (Phase 9.4 - 未実装: Browser Native 契約テスト)
  ├── index.html
  └── harness.js
apps/store/              (Phase 11  - 未実装: 軽量 Registry API を呼ぶ GUI Store)
```
