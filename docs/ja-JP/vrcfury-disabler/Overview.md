# 概要

VRCFury Disabler（`io.github.ykysnk.vrcfury-disabler`）は、VRCFury に細かく選択できるオプトインのスイッチを追加するエディター専用の VPM パッケージです。各スイッチは Harmony パッチとして実装され、VRCFury の特定の動作を 1 つずつ無効化・修復・最適化します。対象はアバターのビルド修正、コントローラーとメニューの書き換え、アセットと物理の処理、自動アップグレード、独自の進捗ウィンドウ、そして個別に選択できる 80 個の VRCFury フックです。

**139** 個のスイッチはすべて既定でオフです。すべてのスイッチがオフのとき、パッケージは Harmony パッチを一切適用せず、VRCFury はネイティブとまったく同じ動作をします。

> **免責事項:** VRCFury Disabler の機能を使用・有効化している間は、VRCFury 公式メンテナーへ問題を報告しないでください。報告する前にすべての機能を無効にしてください。すべての機能はオフにできます。

## 含まれるもの

Unity の UI では、スイッチは次の 7 つのカードに分かれています（表示順）:

| カード | UI グループ | スイッチ数 | 対象 |
| --- | --- | ---: | --- |
| 進捗ウィンドウ | `window` | 1 | VRCFury 独自のビルド進捗ポップアップを Unity 標準の進捗バーと Console ログに置き換えます。 |
| 最適化 | `optimize` | 10 | 遅いビルドやエディター負荷向けのパフォーマンス専用パッチ。ビルド結果は通常の VRCFury と一致するはずです。 |
| 修正 | `fixes` | 4 | エッジケース向けのロジック修正と限定的なスキップスイッチ。 |
| アバター構造 | `avatar` | 14 | VRCFury がビルド時にアバターへ適用する構造修正。 |
| コントローラーとアニメーション | `controllers` | 12 | コントローラー、パラメーター、ブレンドツリー、メニューの書き換え。 |
| メニュー・アセット・物理 | `assets` | 8 | メニューアイコン、テクスチャ、オーディオ、物理、ギズモ、SPS メニュー移動。 |
| 自動アップグレードとフック | `hooks` | 90 | 10 個の自動アップグレード／起動スイッチと 80 個の逐フックスイッチ。 |

合計は **139** 個のスイッチです。そのうち **83** 個に赤い「反映するにはスクリプトリロードが必要です。」のヒントが表示されます。80 個の逐フックスイッチと、`sane_unity_settings`、`playmode_settings`、`keep_editoronly_longer` です。

## このドキュメントの構成

- [インストール](./Installation.md) ではパッケージの追加方法、要件、設定の保存場所を説明します。
- [インターフェース](./Interface.md) ではウィンドウ、Preferences ページ、カード、トグル行、すべて選択／すべて解除ボタンを説明します。
- [リロード](./Reloading.md) ではリロードバナー、保留リロードの検出、83 個のスイッチにスクリプトリロードが必要な理由を説明します。
- 139 個のスイッチはそれぞれ専用のページを持ち、サイドバーと下の一覧では Unity のカードと同じように分類されています。80 個の逐フックスイッチはサイドバーを読みやすくするため 8 つのドキュメント用サブグループ（Av3Emulator、その他のパッケージ、VRChat SDK UI、Unity エディター UI、VRChat SDK アバター、VRChat SDK ワールド、Unity エディター、VRCFury ビルド）に分けていますが、Unity 上ではすべて単一の **自動アップグレードとフック** カードにあります。

各スイッチページは同じ構成です: VRCFury の通常の動作、スイッチを有効にしたときの動作（無効にすると通常の動作に戻ること）、影響とリスク、使うべき場面、技術的な詳細の表（トグル ID と `EditorPrefs` キー、UI カード、既定の状態、リロードの要否、パッチファイル、パッチクラス、対象の VRCFury クラスとメソッド、パッチの種類）、そして同じグループの関連スイッチへのリンクです。

## 依存関係

| パッケージ | 最低バージョン | 用途 |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | パッチローダーで使う `PatchLoader`、`Patch<T>` / `PatchMethod<T>`、リフレクションヘルパー、ログ。 |
| `io.github.ykysnk.localization` | `1.1.0` | ローカライズされたウィンドウ文言、ヘッダーの言語ピッカー、ライブテキストバインド。 |
| `com.vrcfury.vrcfury` | `1.1384.0` | パッチ対象のパッケージ。ターゲットは完全な型名とメソッド名でリフレクション解決され、VRCFury のアセンブリをコンパイル時に参照することはありません。 |

3 つとも VPM 依存関係で、パッケージと一緒に自動でインストールされます。Unity 2022.3 以降が必要です。詳細は [インストール](./Installation.md) を参照してください。

## すべてのスイッチ

### 進捗ウィンドウ (`window`)

- [VRCFury の進捗ウィンドウを無効にする](./Progress-Window-Rewrite.md)

### 最適化 (`optimize`)

- [コントローラー名の重複排除を最適化](./Optimize-Controller-Name-Dedup.md)
- [アニメーションバインディングレポートを無効にする](./Disable-Animation-Binding-Report.md)
- [進捗更新を最適化](./Optimize-Progress-Updates.md)
- [型指定コンポーネント検索を最適化](./Optimize-Get-Component.md)
- [シェーダープロパティキャッシュを最適化](./Optimize-Shader-Property-Cache.md)
- [保存前検証を最適化](./Optimize-PreSave-Verifier.md)
- [メニューパスの分割を最適化](./Optimize-Menu-Path-Split.md)
- [生成アセットのファイル名処理を最適化](./Optimize-Asset-Filename.md)
- [Gizmo 選択更新を最適化](./Optimize-Gizmo-Selection.md)
- [BlendShape 名一覧を最適化](./Optimize-Blendshape-Names.md)

### 修正 (`fixes`)

- [Gesture パラメータを使うレイヤーを Gesture に保持](./Fix-Gesture-Parameter-Layers.md)
- [アバターのデバッグハッシュ重複を修正](./Fix-Debug-HashSet.md)
- [.dup. を含むメニューフォルダ名の解析を修正](./Fix-Menu-Dup-Folder.md)
- [SPS 使用時のみ SPS メニューを移動](./SPS-Menu-Move-Only-When-Used.md)

### アバター構造 (`avatar`)

- [Gesture/FX レイヤー移動を無効にする](./Gesture-FX-Layer-Move.md)
- [マスクとベースレイヤーの自動修正を無効にする](./Mask-Base-Fix.md)
- [オブジェクト名の自動変更を無効にする](./Animation-Safe-Rename.md)
- [Prefab オーバーライドの自動復元を無効にする](./Prefab-Override-Revert.md)
- [追加 Avatar ディスクリプタの削除を無効にする](./Remove-Extra-Descriptors.md)
- [Animator の自動追加・修正を無効にする](./Fix-Invalid-Animator.md)
- [デフォルト Additive の削除を無効にする](./Remove-Default-Controllers.md)
- [Humanoid Hips の自動修正を無効にする](./Fix-Humanoid-Hips.md)
- [無効なレイヤー配列の修正を無効にする](./Fix-Invalid-Layers.md)
- [未設定の Playable Layer の自動補完を無効にする](./Fill-Unset-Playable-Layers.md)
- [空のアニメーションの自動整理を無効にする](./Cleanup-Empty-Layers.md)
- [Write Defaults の自動修正を無効にする](./Fix-Write-Defaults.md)
- [コントローラーパラメーターの修正を無効にする](./Fix-Bad-Controller-Params.md)
- [重複したコントローラー名の自動リネームを無効にする](./Unique-Controller-Names.md)

### コントローラーとアニメーション (`controllers`)

- [AAP パラメーターの非同期化を無効にする](./Unsync-AAP-Parameters.md)
- [VRChat グローバルパラメーターの非同期化を無効にする](./Unsync-VRC-Globals.md)
- [同期パラメータードライバーのローカル化分割を無効にする](./Local-Synced-Drivers.md)
- [アニメーションツリーのフラット化を無効にする](./Flatten-Trees.md)
- [Layer to Tree 最適化を無効にする](./Layer-To-Tree.md)
- [部分ウェイト AAP の保護を無効にする](./Fix-Partially-Weighted-Aaps.md)
- [ブレンドツリー長さの自動修正を無効にする](./Fix-Tree-Length.md)
- [空のモーションの自動補完を無効にする](./Fix-Empty-Motion.md)
- [ディスクリプター BlendShape の分離を無効にする](./Separate-Descriptor-Blendshapes.md)
- [Action 競合リゾルバーを無効にする](./Action-Conflict-Resolver.md)
- [トラッキング競合リゾルバーを無効にする](./Tracking-Conflict-Resolver.md)
- [メニューの自動並べ替えと整理を無効にする](./Finalize-Menu.md)

### メニュー・アセット・物理 (`assets`)

- [PhysBone の isAnimated 自動設定を無効にする](./Fix-Animated-Physbones.md)
- [パーティクルシステムの自動修正を無効にする](./Fix-Particle-Systems.md)
- [アバターオーディオの自動修正を無効にする](./Fix-Audio.md)
- [メニューアイコンの自動最適化を無効にする](./Fix-Menu-Icon-Textures.md)
- [ミップマップストリーミングの自動修正を無効にする](./Fix-Mipmap-Streaming.md)
- [デバッグパラメーターの自動追加を無効にする](./Add-Debug-Parameter.md)
- [追加ギズモの自動非表示を無効にする](./Hide-Annoying-Gizmos.md)
- [SPS メニュー移動を無効にする](./SPS-Menu-Move.md)

### 自動アップグレードとフック (`hooks`)

#### 一般スイッチ

- [パラメーターコンプレッサーを無効にする](./Parameter-Compressor.md)
- [VRCConstraints への自動変換を無効にする](./Upgrade-To-VRC-Constraints.md)
- [SPS 触覚の自動アップグレードを無効にする](./Auto-Upgrade-SPS.md)
- [バウンディングボックスの自動修正を無効にする](./Bounding-Box-Fix.md)
- [ディスクリプターコライダーの自動修正を無効にする](./Original-Contacts-Fix.md)
- [一時ビルドファイルの自動削除を無効にする](./Avatar-Preprocess-Cleanup.md)
- [SDK 警告の自動抑制を無効にする](./Suppress-SDK-Warnings.md)
- [Unity 設定の自動変更を無効にする](./Sane-Unity-Settings.md)
- [プレイモード設定の自動変更を無効にする](./Playmode-Settings.md)
- [EditorOnly 削除の遅延を無効にする](./Keep-Editoronly-Longer.md)

#### フック · Av3Emulator (`hook-av3`)

- [Av3Emu advanced contacts fix を無効化](./Hook-Av3Emu-Advanced-Contacts-Fix.md)
- [Av3Emu sync time fix を無効化](./Hook-Av3Emu-Sync-Time-Fix.md)

#### フック · その他のパッケージ (`hook-other`)

- [Gesture Manager player ID override fix を無効化](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [Gesture Manager advanced contacts fix を無効化](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [Thry auto-anchor guard を無効化](./Hook-Thry-Auto-Anchor.md)
- [Wholesome SPS Configurator UI fix を無効化](./Hook-Wholesome-SPS-Configurator.md)
- [CommonTXL player limit fix を無効化](./Hook-Fix-TXL-Player-Limit.md)
- [Block upload callbacks during test builds を無効化](./Hook-Disable-Plugins-When-Not-Uploading.md)
- [AudioLink Play Mode refresh を無効化](./Hook-Audio-Link-Play-Mode-Refresh.md)

#### フック · VRChat SDK UI (`hook-sdk-ui`)

- [SDK control panel in Play Mode を無効化](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [SDK builder tab default を無効化](./Hook-Default-To-Builder-Tab.md)
- [Hide Unity 2022 recommendation を無効化](./Hook-Hide-Unity-2022-Recommendation.md)
- [Hide generated XR settings を無効化](./Hook-Hide-XR-Settings.md)
- [Expression parameter inspector fix を無効化](./Hook-Fix-Expression-Parameter-Inspector.md)
- [SDK inspector saving fix を無効化](./Hook-Fix-Inspector-Saving.md)
- [Layer mask undo fix を無効化](./Hook-Fix-Layer-Mask-Undo.md)
- [Destroyed avatar selector fix を無効化](./Hook-Fix-Destroyed-Avatar-Selector-Entries.md)
- [Test upload thumbnail error fix を無効化](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [Contact receiver inspector refresh を無効化](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [Remove dead SDK editors を無効化](./Hook-Remove-Dead-Editors.md)
- [Skip TMP Essentials prompt を無効化](./Hook-Skip-TMP-Essentials-Prompt.md)
- [Suppress blueprint warning を無効化](./Hook-Suppress-Blueprint-Warning.md)
- [SDK validator platform fix を無効化](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [Unowned avatar clear crash fix を無効化](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [Allow missing Animator error fix を無効化](./Hook-Allow-Missing-Animator.md)

#### フック · Unity エディター UI (`hook-unity-ui`)

- [VRCFury editor menus を無効化](./Hook-Editor-Menu.md)
- [Avatar Add Component menu cleanup を無効化](./Hook-Avatar-Component-Menu.md)
- [Compact collapsed inspector headers を無効化](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [Cache BlendTree editor ranges を無効化](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [Animator layer scroll fix を無効化](./Hook-Fix-Animator-Layer-Scroll.md)
- [BlendTree parameter sync optimization を無効化](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [Focus Project on asset ping を無効化](./Hook-Focus-Project-On-Asset-Ping.md)
- [InputField validate during refresh fix を無効化](./Hook-Input-Field-On-Validate-During-Refresh.md)
- [Open sub-asset clip in Animation window を無効化](./Hook-Open-Animation-Clip.md)
- [Prevent state drag in live link を無効化](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [Release disposed list binding fix を無効化](./Hook-Release-Disposed-List-Binding.md)
- [SPS selection outline filter を無効化](./Hook-SPS-Selection-Outline.md)
- [Animator preview in Play Mode fix を無効化](./Hook-Fix-Animator-Preview-Breaking-In-Play-Mode.md)
- [Duplicate Animator window fix を無効化](./Hook-Fix-Dup-Animator-Window.md)

#### フック · VRChat SDK アバター (`hook-sdk-avatar`)

- [Unity constraint auto-conversion を無効化](./Hook-Constraint-Upgrade.md)
- [Cache dynamics parameter lookup を無効化](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [Disable collider update in Play Mode を無効化](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [Collider mirroring fix を無効化](./Hook-Fix-Collider-Mirroring.md)
- [Contact manager stopwatch null fix を無効化](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [Contact performance EditorOnly filter を無効化](./Hook-Fix-Contact-Performance-Stats.md)
- [Contact race crash fix を無効化](./Hook-Fix-Contacts-Crash.md)
- [Material contact player ID fix を無効化](./Hook-Fix-Material-Contact-Player-Ids.md)
- [Animator not playing warning fix を無効化](./Hook-Fix-Not-Playing-Warning.md)
- [Overlapping contact receiver fix を無効化](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [Pending contact receiver fix を無効化](./Hook-Fix-Pending-Contact-Receiver.md)
- [Dynamics first-play reset fix を無効化](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [Non-English locale crash fix を無効化](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [Stop SDK SaveAssets on domain reload を無効化](./Hook-Fix-VRCSDK-Saving-Everything-On-Domain-Reload.md)
- [XR settings saving fix を無効化](./Hook-Fix-XR-Settings-Saving.md)
- [Suppress Amplitude errors を無効化](./Hook-Suppress-Amplitude-Errors.md)
- [SDK validation whitelist を無効化](./Hook-Whitelist-Patch.md)
- [Parallel import settings fix を無効化](./Hook-Fix-Parallel-Import-Settings.md)

#### フック · VRChat SDK ワールド (`hook-sdk-world`)

- [Restore Udon materials for Play Mode を無効化](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [ClientSim EditorOnly cleanup timing fix を無効化](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [ClientSim networking reset fix を無効化](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [ClientSim player storage save gate を無効化](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [Disable UdonBehaviour OnDisable in teardown を無効化](./Hook-Disable-Udon-Behaviour-On-Disable-Outside-Playmode.md)
- [World build flag on Build and Reload を無効化](./Hook-Fix-Build-And-Reload-Doesnt-Set-Build-Flag.md)
- [Speed up UdonSharp upgrades を無効化](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [Suppress Udon console spam を無効化](./Hook-Suppress-Udon-Console-Spam.md)
- [UdonSharp script creation path fix を無効化](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [UdonSharp inspector first-draw fix を無効化](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [Udon serialization null crash fix を無効化](./Hook-Value-Cannot-Be-Null-Fix.md)

#### フック · Unity エディター (`hook-unity`)

- [Disable prefab Auto-Save を無効化](./Hook-Disable-Auto-Save.md)
- [Block conflicting package imports を無効化](./Hook-Do-Not-Import-Bad-Packages.md)
- [Editor font atlas fix を無効化](./Hook-Fix-Editor-Font-Atlas.md)
- [Fix missing VRCFury scripts を無効化](./Hook-Fix-Missing-Scripts.md)
- [Null transform access warning fix を無効化](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [Unity wake-up exception fix を無効化](./Hook-Fix-Unity-Wake-Up-Exception.md)
- [Skip postprocessors for VRCFury writes を無効化](./Hook-Skip-Asset-Postprocessors-For-Vrcf-Asset-Writes.md)

#### フック · VRCFury ビルド (`hook-build`)

- [Prefab fix before SDK clone を無効化](./Hook-Prefab-Fix.md)
- [Run preprocessors only once を無効化](./Hook-Run-Preprocessors-Only-Once-Patch.md)
- [Log avatar preprocessor timings を無効化](./Hook-Log-Avatar-Preprocessors.md)
- [Prevent debug component deletion を無効化](./Hook-Prevent-Component-Deletion.md)
- [Upload-finish callback cleanup を無効化](./Hook-When-Blueprint-ID-Ready.md)
