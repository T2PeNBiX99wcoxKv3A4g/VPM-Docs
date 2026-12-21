# インターフェース

VRCFury Disabler は 2 つの入口で同じ UI を共有します:

- **Tools &gt; VRCFury Disabler** は単独ウィンドウ（`VRCFuryDisablerWindow`、メニュー優先度 1300、最小サイズ 460 × 360）を開きます。ウィンドウタブにローカライズされたタイトルとアイコンが表示されるため、ビュー内のヘッダータイトルは隠されます。
- **Edit &gt; Preferences &gt; VRCFury Disabler**（macOS では **Unity &gt; Preferences &gt; VRCFury Disabler**）は、同じビューをユーザー単位の `SettingsProvider` として Unity の Preferences 内に表示します。検索キーワードは VRCFury、Disabler、Progress、Window です。Preferences ではヘッダーのタイトルとアイコンが表示されます。

どちらの入口も同じビュー（`VRCFuryDisablerView.Create`）を構築し、同期を保ちます。トグルを変更すると `EditorPrefs` に書き込まれ、`VRCFuryDisablerSettings.Changed` が発生し、開いているすべてのビューが `SetValueWithoutNotify` で値を反映します。ビューは切り離されると購読を解除し、再び接続されるとすべてのトグルを再同期します。

![VRCFury Disabler window](/vrcfury-disabler/window-overview.png)

## ヘッダーと言語ピッカー

- ヘッダーには Preferences ページで VRCFury Disabler のアイコン（24 px）とタイトルが表示され、どちらの入口でも右側（`languageSlot`）に言語ピッカーがあります。
- 言語ピッカーは `io.github.ykysnk.localization`（`CreateLanguagePicker()`）から提供され、UI の文言を英語（`en-US`）、日本語（`ja-JP`）、簡体字中国語（`zh-Hans`）、繁体字中国語（`zh-Hant`）の間で即座に切り替えます。メニューパス **Tools &gt; VRCFury Disabler** と Preferences のパスは英語のままです。
- ウィンドウと Preferences のタイトルは `label.vrcfury_disabler.window_title` でローカライズされ、言語変更時に更新されます。

## 上部の免責事項

ヘッダーの下には読み取り専用の通知があり、ローカライズされた `label.vrcfury_disabler.intro_notice` の文言を表示します。VRCFury Disabler の機能を使用・有効化している間は VRCFury 公式メンテナーへ問題を報告せず、報告前にすべての機能を無効にしてください。すべての機能はオフにできます。常に表示され、ローカライズされます。

## カードとグループ操作

免責事項の下には `GroupOrder` の順で 7 つのカードがあります: **進捗ウィンドウ**（`window`）、**最適化**（`optimize`）、**修正**（`fixes`）、**アバター構造**（`avatar`）、**コントローラーとアニメーション**（`controllers`）、**メニュー・アセット・物理**（`assets`）、**自動アップグレードとフック**（`hooks`）。各カードのヘッダーには左側にローカライズされたグループ名、右上に 2 つのボタンがあります:

- **すべて選択**（`label.vrcfury_disabler.select_all`）: そのカードのすべてのトグルをオンにします。
- **すべて解除**（`label.vrcfury_disabler.deselect_all`）: そのカードのすべてのトグルをオフにします。

各ボタンはカードに対して `VRCFuryDisablerSettings.SetMany(groupIds, true/false)` を 1 回呼び、その後 `Loader.SyncWithSettings()` を 1 回呼びます。そのためカード全体が 1 回の設定変更と 1 回のパッチ再読み込みで更新されます。

![Category header actions](/vrcfury-disabler/group-actions.png)

**自動アップグレードとフック** カードには 90 個のスイッチがあります。最初に 10 個の一般スイッチ、次に `VRCFuryDisablerSettings.Toggles` で定義された順に 80 個の逐フックスイッチが並び、それぞれに赤いリロードヒントが付きます。

![Hooks card](/vrcfury-disabler/hooks-section.png)

## トグル行

各トグル行には次のものが表示されます:

1. チェックボックスと、その後に続くローカライズされたトグル名。チェックボックスはラベルの前に描画され、値は `SetValueWithoutNotify` で `EditorPrefs` から読み込まれるため、UI の構築時に変更イベントは発生しません。
2. チェックボックスとラベルの下にある 3 行の説明。`...:tooltip` の文字列を `\n` で分割して構築します。3 行の意味は常に同じです:
   - **通常:** VRCFury が普段行う動作。
   - **有効時:** スイッチを有効にしたときに起きること。
   - **影響:** 実際の結果やリスク。この 3 行目は黄色（`vrcf-disabler-toggle-impact`）で表示されます。
3. `RequiresReload = true` の 83 個のスイッチでは、説明の下に別の赤い行「反映するにはスクリプトリロードが必要です。」（`label.vrcfury_disabler.requires_reload`、CSS クラス `vrcf-disabler-toggle-reload`）が表示されます。リロードの文言は 3 行のツールチップには意図的に含めていません。

チェックボックスを変更すると `VRCFuryDisablerSettings.Set(id, value)` が呼ばれ、次に `Loader.SyncWithSettings()` が呼ばれます。ローダーは所有するすべてのパッチを解除し（`harmony.UnpatchAll(harmony.Id)`）、スイッチがオンのパッチグループだけを再実行します。そのためすべてのスイッチがオフのとき、パッケージが所有する Harmony パッチは 0 個で、スイッチをオフにすると VRCFury の通常の動作に戻ります。

## 関連ページ

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [リロード](./Reloading.md)
