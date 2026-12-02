# NanoSwitch — Development Checkpoint

---

## 1. プロジェクト概要

| 項目 | 内容 |
|------|------|
| **アプリ名** | NanoSwitch |
| **現在のバージョン** | 1.3.1（build 3） |
| **開発段階** | v1.3.1 公開済み（Cmd+Tab 取りこぼし修正。Developer ID 署名・公証・DMG・Sparkle 自動更新）。次は「広める」フェーズ |
| **記録日時** | 2026-12-02 |
| **対象 macOS バージョン** | macOS 14.6 以上（Sonoma〜）。26.7/27 で動作確認済み |
| **対象デバイス** | Mac（Apple Silicon。配布バイナリは arm64 のみ） |
| **Bundle ID** | com.lifedesign.nanoswitch |
| **Sandbox** | 無効（intentionally） |
| **配布状態** | ✅ 対応済み（v1.3.0 を Developer ID 署名・公証・staple・`ditto` zip／DMG で配布。GitHub Releases 公開・Sparkle 自動更新チェーン検証済み。再現は `./scripts/release.sh`） |

**概要**: macOS の標準 Cmd+Tab（アプリ切り替え）を置き換え、**ウィンドウ単位**でサムネイルグリッドを表示するウィンドウスイッチャー。メニューバー常駐型のアクセサリアプリ。

---

## 2. アーキテクチャ・技術スタック

| 項目 | 内容 |
|------|------|
| **アーキテクチャパターン** | 責務分離型 MVC（Controller は SwitcherWindowController） |
| **UI フレームワーク** | AppKit（NSPanel + NSView 直描画、Storyboard 不使用） |
| **言語** | Swift 5.0 |
| **エントリポイント** | `main.swift` + `NSApp.run()` 直呼び（`@NSApplicationMain` 不使用） |

### 主要フレームワーク・API

| フレームワーク / API | 用途 |
|---------------------|------|
| **ScreenCaptureKit** | ウィンドウサムネイル取得（主系） |
| **CGWindowListCreateImage** | サムネイル取得フォールバック |
| **CGEventTap** | Cmd+Tab イベント横取り |
| **Accessibility (AX) Framework** | ウィンドウアクティベーション |
| **CGS プライベート API** | 現在 Space のウィンドウフィルタ |
| **NSRunningApplication** | アプリアイコン取得 |
| **NSPopover** | Buy Me a Coffee 寄付導線ポップオーバー |

### プライベート API 使用箇所

| API | 用途 | バインド方法 |
|-----|------|-------------|
| `CGSMainConnectionID` | CGS 接続 ID 取得 | `@_silgen_name` |
| `CGSGetActiveSpace` | アクティブ Space ID 取得 | `@_silgen_name` |
| `CGSCopySpacesForWindows` | ウィンドウの所属 Space 取得 | `@_silgen_name` |
| `_AXUIElementGetWindow` | AXUIElement から CGWindowID 取得 | `@_silgen_name` |

### 依存関係管理
- **手動管理**（CocoaPods / SPM なし）
- 外部ライブラリへの依存なし

---

## 3. 実装機能一覧

### ✅ 実装完了

- **Cmd+Tab / Cmd+Shift+Tab 横取り** — CGEventTap で Dock より前にイベント捕捉
- **ウィンドウ単位グリッド表示** — 最大5列、動的レイアウト
- **サムネイル2フェーズ表示**:
  1. 即時: アプリアイコンで switcher 表示
  2. 非同期: ScreenCaptureKit で実サムネイルに差し替え
- **現在 Space フィルタ** — CGS プライベート API で他 Space のウィンドウを除外
- **最小化ウィンドウ除外** — `kCGWindowIsOnscreen` で判定
- **Chrome 対応ウィンドウアクティベーション** — `_AXUIElementGetWindow` + 3段階フォールバック
- **アクセシビリティ権限管理** — 1秒ポーリングで再起動不要
- **スクリーン収録権限管理** — 未付与時はアイコンにグレースフルデグレード
- **メニューバー常駐** — NSStatusItem、Dock アイコンなし
- **キーボード操作** — Tab/Shift+Tab、矢印キー、Return、Escape
- **マウス操作** — クリックで選択、マウスアップで確定
- **Buy Me a Coffee 寄付導線** — メニュー項目 → NSPopover → ブラウザ遷移（2026-03-22）
- **アプリアイコン表示** — 各サムネイルセル左下に 28×28 アイコン（2026-05-23）
- **ウィンドウ閉じるボタン** — ホバー/選択セルに `xmark.circle` 表示、クリックで AX API 経由クローズ（2026-05-23）
- **Apple HIG 準拠 UI** — `NSVisualEffectView (.hudWindow)` フロストガラス背景・角丸 12pt・フェードアニメーション（2026-05-23）

### 🔄 開発中（WIP）
- なし

### 📅 計画中
- App Store 配布（Sandbox 有効化が必要、現在は無効）
- 仕様書（`NanoSwitch v1.0.md`）記載の将来候補:
  - 他 Space への切り替え対応（技術的課題あり）
  - キーボードショートカットのカスタマイズ UI
  - 除外アプリリスト設定
  - 「支援済み」フラグによる寄付導線の表示制御

### ⚠️ 既知のバグ・制限事項・TODO

- **閉じるボタンのスタイル** — `xmark.circle` は今後調整予定（ユーザー要望）



| 項目 | 詳細 |
|------|------|
| **Space 切替直後の遅延** | ウィンドウリストは Space 切替後 ~1秒 stale になる（Window Server の遅延）。CGS API 使用でも回避不可 |
| **他 Space サムネイル不取得** | CGWindowListCreateImage は他 Space のウィンドウ画像を返さない（macOS の仕様）。アイコン表示になる |
| **App Store 非対応** | プライベート API + Sandbox 無効のため Mac App Store には提出不可 |
| **テスト未充実** | Unit / UI テストはスタブのみ（機能テストなし） |
| **インストール先制約** | `/Applications/` に配置する必要がある。`~/Applications/` に置くと ScreenCaptureKit の `replayd` デーモンがサンドボックス制限で app バンドルを読めず、サムネイル取得が全件サイレント失敗する（`Sandbox: replayd deny file-read-data` エラー）。EventTap は動くため切り替え自体は機能するが画面には何も表示されない。 |

---

## 4. プロジェクト構成・ファイル体系

```
NanoSwitch/
├── NanoSwitch v1.0.md              # 仕様書（設計詳細・決定理由を含む）
├── DEVELOPMENT_CHECKPOINT.md       # 本ファイル
│
├── nanoswitch/                     # メインアプリソース
│   ├── main.swift                  # エントリポイント（NSApp.run() 直呼び）
│   ├── AppDelegate.swift           # 権限管理・メニューバー・起動シーケンス
│   ├── WindowManager.swift         # CGWindowList + CGS でウィンドウリスト管理
│   ├── EventTapManager.swift       # CGEventTap で Cmd+Tab 横取り・switcher 制御
│   ├── SwitcherWindowController.swift  # NSPanel 管理・ウィンドウアクティベーション
│   ├── SwitcherView.swift          # サムネイルグリッド NSView 直描画
│   ├── ThumbnailFetcher.swift      # ScreenCaptureKit + CGWindowList フォールバック
│   ├── SupportPopoverController.swift  # 寄付導線ポップオーバー（NEW）
│   ├── Info.plist                  # アプリ設定（LSUIElement=true 等）
│   ├── NanoSwitch.entitlements     # Sandbox 無効化設定
│   └── Assets.xcassets/
│       ├── AppIcon.appiconset/     # アプリアイコン（PNG 形式）
│       └── AccentColor.colorset/   # アクセントカラー
│
├── nanoswitch.xcodeproj/           # Xcode プロジェクト
│   └── project.pbxproj
│
├── nanoswitchTests/
│   └── nanoswitchTests.swift       # Unit テスト（スタブのみ）
│
└── nanoswitchUITests/
    ├── nanoswitchUITests.swift          # UI テスト（スタブのみ）
    └── nanoswitchUITestsLaunchTests.swift
```

---

## 5. セットアップ・ビルド手順

### 環境要件

| 項目 | バージョン |
|------|-----------|
| **Xcode** | 26.2 (macOS 26 SDK でビルド) |
| **Swift** | 5.0 |
| **最小 macOS バージョン** | 14.6 (Sonoma) |
| **開発機 macOS** | macOS 26 (Tahoe) で動作確認済み |

### ビルド手順

1. リポジトリをクローン
2. `nanoswitch.xcodeproj` を Xcode で開く
3. 依存関係なし（外部ライブラリ不要）
4. **ビルドターゲット**: `nanoswitch`（テストターゲットではなく）
5. Run（Cmd+R）で実行
6. 初回起動時、以下の権限ダイアログが表示される:
   - **アクセシビリティ**: システム環境設定 > プライバシーとセキュリティ で許可
   - **スクリーン収録**: 同上で許可（任意、未許可時はアイコン表示）
7. 権限付与後、再起動不要（1秒ポーリングで自動検出）

### 配布ビルド手順（Developer ID）

```bash
# 1. Archive
Xcode → Product → Archive

# 2. Distribute（Developer ID 署名 + Notarization）
Organizer → Distribute App → Developer ID → Upload

# 3. Gatekeeper 確認
spctl --assess --type execute nanoswitch.app
# → Exit 0 であれば OK（"accepted" 出力なしは正常）

# 4. 署名詳細確認
codesign -dv --verbose=2 nanoswitch.app
# → Notarization Ticket=stapled が出ていれば完了
```

### 動作確認手順

1. メニューバーにアイコンが表示されることを確認
2. 複数ウィンドウを開いた状態で `Cmd+Tab` を押す
3. ウィンドウグリッドが表示され、Cmd 押下中に Tab で選択移動できることを確認
4. Cmd を離すと選択ウィンドウがアクティブになることを確認
5. メニューバーアイコンをクリック → 「☕ Support NanoSwitch」→ ポップオーバーが表示されることを確認

---

## 6. 権限・セキュリティ設定

### 必要な権限

| 権限 | 必須/任意 | 用途 | 未付与時の動作 |
|------|----------|------|---------------|
| **アクセシビリティ** | 必須 | CGEventTap でキーイベント横取り | アプリ起動しない（ダイアログ表示） |
| **スクリーン収録** | 任意 | ScreenCaptureKit でサムネイル取得 | アプリアイコンで代替表示 |

### セキュリティ考慮事項

- Sandbox 無効: CGS プライベート API および CGEventTap のために必要
- プライベート API 使用: macOS バージョンアップで動作不能になるリスクあり（要継続監視）
- 外部ネットワーク通信: Buy Me a Coffee リンクのみ（ユーザー操作起点、自動送信なし）
- データ保存: UserDefaults に寄付導線の表示回数のみ記録（個人情報なし）

---

## 7. テスト状況

| 種別 | 状況 |
|------|------|
| **ユニットテスト** | スタブのみ（`nanoswitchTests.swift`）、機能テストなし |
| **UI テスト** | スタブのみ（`nanoswitchUITests.swift`）、機能テストなし |
| **手動テスト** | 主要機能を手動で動作確認済み（v1.0） |
| **Gatekeeper テスト** | `spctl --assess` 通過確認済み（2026-03-22） |

### 配布前テストチェックリスト（手動）

- [ ] クリーンインストール → Accessibility 権限ダイアログ表示確認
- [ ] Accessibility 権限なし起動 → クラッシュなし・メニューにガイド表示
- [ ] Screen Recording 権限なし → サムネイルがアイコンにフォールバック
- [ ] 複数 Space → 現在 Space のウィンドウのみ表示
- [ ] 最小化ウィンドウ → リストに含まれない
- [ ] Chrome 複数ウィンドウ → 別エントリで正常選択・アクティベート
- [ ] 長時間運用（30分以上）→ EventTap が切れない / 自動再有効化される
- [ ] Support ポップオーバー → 文言ランダム表示・ボタンでブラウザ遷移

```bash
# テスト実行（Xcode から）
Cmd+U

# コマンドライン
xcodebuild test -project nanoswitch.xcodeproj -scheme nanoswitch
```

---

## 8. 次のステップ・TODO

> **2026-10-31 更新**: v1.3.0 を公開（Developer ID 署名・公証・DMG・Sparkle 自動更新）。配布の根本問題（「壊れている」）は解消済み。詳細は §13 参照。
>
> **次フェーズ＝「広める」**。進捗（2026-11-01）：
> 1. ✅ **positioning 確定** — Simple / Instant / Beautiful ―「もっとシンプルで美しい Cmd+Tab」。AltTab にはシンプル版として素直に対比
> 2. 🔄 **デモ GIF** — 録画受領・2版を生成（`~/Desktop/nanoswitch-demo.gif`＝ポップ即開始／`-intro.gif`＝Safari 一瞬→ポップ）。ユーザーが詳細確認中。採用後 README/リリース/告知へ差し込み
> 3. ✅ **Homebrew Cask** — 自前 tap `LifeDesignStudio/homebrew-tap` 公開・稼働。`brew install --cask lifedesignstudio/tap/nanoswitch`。`scripts/update-cask.sh` で毎リリースの version/sha256 自動更新（検証済み）
> 4. ⬜ 告知：r/macapps → Show HN（英日ドラフト `scratchpad/announcement-drafts.md` 作成済み、Homebrew 導線入り）。GIF 確定後に投稿
> 5. ⬜ 任意：簡易ランディング（GitHub Pages）
> - 収益化：寄付単体は実換金率 <1%。当面は「ユーザー数・評判」を優先する方針で合意。

### 優先度: 高
- [x] **GitHub Releases に公開** — v1.3.0 を DMG + zip + appcast で公開（2026-10-31 完了。`./scripts/release.sh` で再現可能）
- [x] **README.md 作成/更新** — DMG インストール・権限・自動更新を反映（2026-10-31 更新）
- [ ] **プライベート API の動作監視** — macOS アップデートで CGS API / `_AXUIElementGetWindow` が失効するリスク。v1.3.0 の B-5 で EventTap 失効はアプリ内表示。macOS 26.7/27 は動作確認済み
- [x] **Cmd+Tab 取りこぼし修正の負荷下検証**（Issue #6・クローズ）— 専用スレッド化（`5eb1349`, §14）を手動検証し無反応の再発なし。**v1.3.1 として公開**（2026-11-09）。再発時のみ `updateWindowList` の CGS IPC 非同期化を別途起票
- [x] **DMG 配布形式** — `/Applications` エイリアス付き DMG で誘導、自動移動コードは撤去（2026-10-31 完了・B-1）

### 優先度: 中
- [ ] **Space 切替後の遅延改善** — 現状 ~1秒の stale 期間あり。`NSWorkspace.activeSpaceDidChangeNotification` 受信後の再フェッチタイミングを調整
- [x] **ユニットテスト追加** — `WindowInfo` / `ThumbnailFetcher.resize` / ライフサイクルテスト 11 件追加（2026-05-24 完了）
- [ ] **「支援済み」フラグ実装** — `UserDefaults.hasSupported = true` を立てて Support 導線の表示を調整
- [ ] **自動更新フローの実地確認** — 将来版（例 1.4.0）を出し Sparkle が検知・更新するかをテスト

### 優先度: 低
- [ ] **設定 UI** — 除外アプリ一覧、ショートカットキーのカスタマイズ
- [ ] **Dock アイコンモード** — 現状はメニューバーのみ。オプションとして Dock 表示を追加
- [ ] ~~**他 Space のウィンドウ表示**~~ — **恒久見送り（2026-10-31）**。技術的制約（他 Space と最小化の区別が不可）。A-2 の標準スイッチャー委譲でカバー

---

## 9. 技術的負債・改善点

| 項目 | 詳細 |
|------|------|
| ~~**Login Itemに追加を促す**~~ | ✅ 解決（2026-10-31）。`SMAppService.mainApp` で初回起動時に自動登録＋メニュートグルを実装 |
| **プライベート API 依存** | `CGSCopySpacesForWindows`、`_AXUIElementGetWindow` は Apple 非公開 API。将来の macOS で予告なく削除・変更される可能性がある |
| **テスト未整備** | CGEventTap や CGS API を使う処理は Unit テスト困難だが、WindowManager のフィルタロジックは純粋関数化してテスト可能 |
| **SwitcherView の直描画** | NSCollectionView を使わず全セルを `draw()` で直描画しているため、ウィンドウ数が増えると描画負荷が増大する可能性がある |
| **`updateWindowList` の同期 CGS IPC** | 候補ウィンドウごとに `CGSCopySpacesForWindows` を同期呼び出し。ウィンドウが多いほどメインスレッドのブロック時間が伸びる。2026-11-08 にタップを専用スレッド化して Cmd+Tab 脱落は解消（§14）したが、IPC 自体の削減／非同期化は未対応（再発時の補助策） |

---

## 10. 重要な変更履歴

| 日時 | コミット | 内容 |
|------|---------|------|
| 2026-11-09 | `0f14483` | **release.sh 修正** — appcast 生成前に dist の旧 DMG/delta を掃除（stale enclosure 混入の再発防止）|
| 2026-11-09 | `db48a9e` | **v1.3.1 公開** — 1.3.1 / build 3 にバンプし Sparkle/Homebrew で配信（Issue #6 クローズ）|
| 2026-11-08 | `5eb1349` | **Cmd+Tab 取りこぼし修正** — イベントタップを専用スレッド化し、多数アプリ/タブ時の `tapDisabledByTimeout` による無反応を解消（§14）|
| 2026-05-24 | `49b661f` | **W キー閉じる・インストール場所チェック・閉じるボタン改善** — W で選択ウィンドウを即閉じ、`/Applications/` 以外インストール時の警告、閉じるボタン UI 調整 |
| 2026-05-23 | `9c92b77` | **Apple HIG 改善** — NSVisualEffectView・角丸・フェード・ホバー閉じるボタン・アイコン表示 |
| 2026-03-22 | — | **配布準備・寄付導線実装** |
| 2026-03-08 | `3ecb3aa` | **v1.0 完成版** — 全機能実装完了 |
| 2026-03-05 | `f6155cb` | **リファクタリング完了** — コード整理・責務分離 |
| 2026-03-04 | `456f6ca` | **Chrome ウィンドウ指定問題解決** — `_AXUIElementGetWindow` プライベート API 導入 |
| 2026-03-04 | `a1d0562` | **v0.7** — 複数 Space 対応・CGS API 導入 |
| 2026-03-01 | `6b8b33e` | **v0.5** — EventTap 安定化（`.cghidEventTap` → `.cgSessionEventTap`） |
| 2026-03-01 | `bdc664a` | **Initial Commit** |

---

## 11. 2026-03-22 実施内容

### 配布準備：コード品質・安定性 Fix

| # | 対象ファイル | 修正内容 |
|---|-------------|---------|
| 1 | `Assets.xcassets/AppIcon.appiconset/` | アイコンを JPG → PNG に変換（ユーザー対応済み） |
| 2 | `SwitcherWindowController.swift:148` | `primaryHeight` のゼロガードを追加。`?? 0` → `guard > 0` に変更し、ディスプレイ未初期化時のフォールバック3スキップを保証 |
| 3 | 全 Swift ファイル | Release ビルドへの debug ログ漏れを修正。`print()` を `#if DEBUG...#endif` で囲み、エラー系は `NSLog()` に統一 |
| 4 | `project.pbxproj` | `MACOSX_DEPLOYMENT_TARGET` の不整合を修正。プロジェクトレベル・テストターゲットが `26.2` のままだったものを全6箇所 `14.6` に統一 |
| 5 | `ThumbnailFetcher.swift:63` | SCK キャプチャ失敗がサイレントだった問題を修正。`try?` → `do-catch` に変更し、失敗時に `NSLog()` でウィンドウID・エラー詳細を出力 |

### 配布準備：Notarization・Gatekeeper 確認

> ⚠️ **2026-10-31 追記（重要な訂正）**: 以下は v1.0 作業時の記録だが、**現在 GitHub Releases で配布中の v1.0.0 / v1.1.0 / v1.2.0 の zip は実際には ad-hoc 署名・未公証で、かつ zip 内に `._*`（AppleDouble）ファイルが混入してコード署名が破損している**。他 Mac では「"NanoSwitch" は壊れているため開けません」となり起動不可。`codesign --verify` は `code has no resources but signature indicates they must be present` で失敗する。手元に Developer ID Application 証明書は存在せず（Apple Distribution / Apple Development のみ）、正規配布には証明書発行・署名・公証・正しい zip 化（`ditto -c -k --keepParent`）の再対応が必要（ルートB）。以下の記録は未達と見なすこと。

- ~~Developer ID Application 証明書で署名・Notarization 完了済みを確認~~（未達 — 上記参照）
- ~~`codesign -dv` で `Notarization Ticket=stapled` を確認~~（未達）
- ~~`spctl --assess` Exit 0 を確認~~（未達。なお `spctl` はファイル名の大文字小文字を区別する点は有効）

### 機能追加：Buy Me a Coffee 寄付導線

**新規ファイル**: `SupportPopoverController.swift`

| クラス | 役割 |
|--------|------|
| `SupportPopoverController` | NSPopover 管理・UserDefaults 状態管理（表示回数・将来用 hasSupported フラグ） |
| `SupportViewController` | ポップオーバーコンテンツ（NSViewController、プログラマティック Auto Layout） |

**変更ファイル**: `AppDelegate.swift`

- `private let supportPopover = SupportPopoverController()` を追加
- `buildMainMenu()` を更新:
  - 「☕ Support NanoSwitch」メニュー項目を追加
  - 「終了」→「Quit NanoSwitch」（⌘Q）に変更
- `@objc showSupportPopover()` メソッドを追加
- `updateMenuForMissingScreenRecording()` にも Support 項目を追加（アプリ動作中のため）

**メニュー構成（変更後）**:
```
NanoSwitch          ← disabled
──────────
☕ Support NanoSwitch
──────────
Quit NanoSwitch     ← ⌘Q
```

**ポップオーバー仕様**:
- サイズ: 300 × 160
- タイトル: "NanoSwitch is free and ad-free."（13pt semibold）
- 本文: 10パターンからランダム表示（12pt、secondaryLabelColor）
- ボタン: "Support with Buy Me a Coffee"（Return キーで発火、青）
- URL: `https://buymeacoffee.com/lifedesignstudio`
- ダークモード: `.labelColor` / `.secondaryLabelColor` で自動対応
- 動作: ボタン押下でブラウザ遷移 → ポップオーバー自動クローズ
- 状態管理: UserDefaults に表示回数を記録（`com.lifedesign.nanoswitch.supportShowCount`）

---

## 12. 過去のデグレ履歴（再発防止）

| 変更 | 引き起こした問題 | 現在の対応 |
|------|-----------------|-----------|
| ThumbnailFetcher を ScreenCaptureKit に変更（初回）| Screen Recording 権限未付与環境でサムネイル未表示 | SCK を主系、CGWindowListCreateImage をフォールバックとして両立 |
| `show()` を2回呼ぶ設計 | パネル再配置・再 front 化でちらつき | 初回のみ `show()`、更新は `updateThumbnails()` のみ |
| `.cghidEventTap` への変更 | `tapDisabledByTimeout` 多発・安定性低下 | `.cgSessionEventTap` に戻して維持 |
| `.optionOnScreenOnly` を外す | 他 Space のウィンドウのサムネイルが取得不能 | `.optionOnScreenOnly` + CGS フィルタの組み合わせに戻した |
| `@NSApplicationMain` 使用 | macOS 26 SDK ビルドでエントリポイントとして機能しない | `main.swift` + `NSApp.run()` 直呼びに変更 |
| `spctl` コマンドを `NanoSwitch.app`（大文字）で実行 | "invalid API object reference" エラー | 実際のファイル名は `nanoswitch.app`（小文字）。`spctl` はファイル名の大文字小文字を区別する |

---

## 12. 2026-05-24 実施内容

### 機能追加・UI 改善

| # | 対象ファイル | 内容 |
|---|-------------|------|
| 1 | `EventTapManager.swift` | **W キーでウィンドウを閉じる** — switcher 表示中に W を押すと選択ウィンドウを AX API 経由でクローズ |
| 2 | `AppDelegate.swift` | **インストール場所チェック** — アプリが `/Applications/` 以外に配置されている場合、起動時にユーザーへ警告ダイアログを表示 |
| 3 | `SwitcherView.swift` | **閉じるボタン UI 調整** — ホバー時のみ表示、ダーク背景、サイズ縮小、X センタリング修正 |
| 4 | `SwitcherView.swift` | **テキスト視認性改善** — ウィンドウタイトルにシャドウを追加 |

### ドキュメント更新

| # | ファイル | 内容 |
|---|---------|------|
| 1 | `DEVELOPMENT_CHECKPOINT.md` | Gatekeeper 回避手順を macOS 15 以降の正しい手順に更新（`xattr -d` から `xattr -rc` へ） |

### その他

- `.gitignore` に `notion-page-v1.1.md` など内部ドキュメントを追加してパブリックトラッキングから除外

---

## 13. 2026-10-31 実施内容（リテンション改善・配布是正）

別 Mac で「壊れているため開けません」と起動しなかった件の原因調査を起点に、配布前の実装・UX 改善を実施。

### 配布破損の原因特定
- 配布中の zip（v1.0.0〜v1.2.0）は **ad-hoc 署名・未公証・zip 内 `._*` 混入でコード署名破損** → 他 Mac で「damaged」。手元に Developer ID Application 証明書なし（Apple Distribution / Development のみ）。→ ルートB（証明書発行→署名→公証→`ditto` zip）で是正予定。

### 実装（コンパイル確認済み）

| # | 対象 | 内容 |
|---|------|------|
| A-1 | `AppDelegate.swift` | **Launch at Login** を `SMAppService.mainApp` で実装。初回起動時に自動登録＋メニュートグル（再起動後も Cmd+Tab 乗っ取りを維持）|
| 強化 | `AppDelegate.swift` | メニューを版表示 / Launch at Login / Support / Help & GitHub / 標準 About / Quit に再構成（3 権限状態すべて）。専用 About ポップアップは作らず標準パネルに集約 |
| A-2 | `EventTapManager.swift`, `WindowManager.swift` | **Cmd+Tab が死なない**。現在 Space の候補が 2 件未満なら消費せず標準スイッチャーに委譲（`switchableWindowCountEstimate()` で同期軽量判定）。候補 0 件で無反応になる不具合を解消 |
| B-5 | `EventTapManager.swift`, `AppDelegate.swift` | **失効のアプリ内可視化**。EventTap 無効時にメニューへ「⚠️ Cmd+Tab を横取りできていません」を表示（外部送信なし）|
| A-4 | `README.md` | 画面収録を「実質必須」前提に改訂。現在 Space 挙動・トラブルシュートを実態に合わせ、先頭/行末の空白も整形 |
| B-2 | `EventTapManager.swift` | コメントの実態不整合（cghidEventTap→cgSessionEventTap）を修正 |
| B-3 | `SwitcherView.swift`, `SwitcherWindowController.swift` | `activateSelectedWindow()`→`selectedWindow()` にリネーム（実態と命名を一致）|
| C | 本ファイル | 「署名・公証済み」の誤記を訂正 |

### 保留・次フェーズ
- **A-3（全 Space 表示トグル）**: **恒久的に見送り（2026-10-31 ユーザー判断）**。CGWindowList では他 Space と最小化の区別が cheap にできず、クリーンな全 Space リストの実装は困難（本ファイル §3 既知の制約）。半端な実装は最小化ウィンドウ混入でむしろ劣化する。Space 跨ぎニーズは **A-2 の「2 件未満は標準スイッチャーに委譲」でカバー**済みとする。
- **Sparkle（自動更新）**: Xcode で SPM 追加 → EdDSA 鍵生成 → appcast 配信。ルートB と合わせて実施。
- **ルートB（Developer ID 署名・公証）**: 証明書発行（ユーザー操作）後に署名・公証・staple・`ditto -c -k --keepParent` zip を自動化。
- **B-1（DMG + /Applications エイリアス配布）**: 自動 move を廃し DMG 化。ルートB の配布形式として実施。

---

## 14. 2026-11-08 実施内容（Cmd+Tab 取りこぼし修正）

**症状**: 多数のアプリ／Chrome タブを開いていると、Cmd+Tab がたまに無反応になる（ユーザー報告）。

### 原因

イベントタップのコールバックを**メイン run loop**（`CFRunLoopAddSource(CFRunLoopGetMain(), ...)`）で駆動していたため、メインスレッドがブロックされると CGEventTap が `tapDisabledByTimeout` で自動無効化され、その Cmd+Tab が握りつぶされて無反応になっていた。Watchdog が最大 2 秒後に再有効化するため「たまに効かない」症状になる。
- メインスレッド負荷の主因: `WindowManager.updateWindowList()` が候補ウィンドウ**ごと**に WindowServer への同期 IPC `CGSCopySpacesForWindows` を呼ぶため、ウィンドウが多いほどブロック時間が伸びる。Chrome 多用時は WindowServer 自体が重く、1 回あたりの IPC もさらに遅延。
- `estimate >= 2`（候補 2 件未満は標準スイッチャーに委譲）判定は、ウィンドウが多い状況では必ず 2 以上になるため今回の原因ではない。

### 修正（ビルド成功・Unit テスト全パス）

| # | 対象 | 内容 |
|---|------|------|
| 1 | `EventTapManager.swift` | イベントタップを `.userInteractive` な**専用スレッドの `CFRunLoopRun()`** で駆動し、メイン run loop から分離。メインスレッドが重くてもタップが飢餓状態にならず timeout 脱落を防ぐ。deinit で `CFRunLoopStop` + スレッド cancel。Watchdog はメイン側の安全網として残置 |
| 2 | `SwitcherWindowController.swift` | 専用スレッドの callback が `isVisible` を参照するため、`NSPanel.isVisible` の非メイン直読みをやめ **`NSLock` 保護フラグ**に置換（表示状態はメインで更新） |

- コミット `5eb1349` / origin/main push 済み。
- **残課題（補助策・再発時）**: `updateWindowList` の per-window `CGSCopySpacesForWindows` 同期 IPC の削減／非同期化（本ファイル §9 技術的負債・§8 中「Space 切替後の遅延改善」と関連）。

---

## 15. 2026-11-09 実施内容（v1.3.1 公開）

§14 の Cmd+Tab 取りこぼし修正を v1.3.1 として配信。

### リリース

| # | 内容 |
|---|------|
| 1 | バージョンバンプ `db48a9e`（`MARKETING_VERSION 1.3.1` / `CURRENT_PROJECT_VERSION 3`）。**Sparkle は CFBundleVersion で新旧比較するためビルド番号も必須で 2→3** |
| 2 | `./scripts/release.sh` で Developer ID 署名・公証・staple・zip・DMG・appcast 生成 |
| 3 | GitHub Release `v1.3.1` を **Latest** で公開（dmg/zip/appcast.xml 添付、英語リリースノート）。`./scripts/update-cask.sh` で Homebrew cask も 1.3.1 に更新・push（sha256 一致確認済み）|
| 4 | 検証: `/releases/latest/download/appcast.xml` が 1.3.1/build3 を返すこと、各アセット HTTP 200 を確認 |

### 判明したバグと対処

- **appcast に旧 DMG が混入**: `generate_appcast` は dist 内の `.dmg` も走査するため、前回 1.3.0 の `dist/NanoSwitch.dmg` 残骸が stale enclosure として混入した。今回は手動で該当 `<item>` を除去して公開。
- **恒久対策** `0f14483`: release.sh の appcast 生成前に `dist` の `*.dmg` / `*.delta` を削除。方針は「最新版のみ・delta なし」（アプリ 2MB でフル更新でも実用上一瞬）。

### Issue

- Issue #6（Cmd+Tab 取りこぼし検証）クローズ。補助策（CGS IPC 非同期化）は再発時のみ別途起票。

---

*このドキュメントは開発再開時のリファレンス資料として機能します。最新の設計詳細は `NanoSwitch v1.0.md` を参照してください。*
