# リロード

139 個のスイッチのうち 83 個が `RequiresReload = true` です: **自動アップグレードとフック** カードの 80 個の逐フックスイッチと、`sane_unity_settings`、`playmode_settings`、`keep_editoronly_longer` です。残りの 56 個のスイッチはパッチローダーが再同期するとすぐに適用され、赤いヒントの表示やバナーの対象にはなりません。

![Reload banner](/vrcfury-disabler/reload-banner.png)

## これらのスイッチにリロードが必要な理由

80 個の逐フックスイッチは VRCFury が自ら導入するフックを制御します。そのうち 78 個は `VFInitFilterPatch` が `VF.Hooks.VFInitHook.IsValid` をパッチし、選択したフッククラスに対して `false` を返すようにします。VRCFury はスクリプト読み込み時のフック初期化で `IsValid` を呼び出すため、この判定はスクリプトリロード時にしか読まれません。残りの 2 個の逐フックスイッチは `AudioLinkPlayModeRefreshHook.Process` と `FixParallelImportSettingsHook.Init` を直接パッチしますが、フックが読み込み時に初期化されることに合わせて UI では `RequiresReload` と表示されます。3 個の起動スイッチ（`sane_unity_settings`、`playmode_settings`、`keep_editoronly_longer`）はエディター起動時またはスクリプト読み込み時に実行される VRCFury フックをパッチするため、こちらもリロードが必要です。

残りのスイッチは、実行のたびに参照される VRCFury のビルド手順、サービス、エディターメソッドをパッチします。共有の `Loader` が設定変更時にパッチを即座に再適用するため、スクリプトをリロードしなくても反映されます。

## 保留中のリロードの検出

`VRCFuryDisablerSettings` はリロードが必要なスイッチのためにドメイン読み込み時の基準値を保持します:

1. 設定への最初のアクセス時（または最初の `Set` / `SetMany` 呼び出し時）に、`EnsureReloadBaseline()` が `RequiresReload = true` のすべてのトグルの現在の `EditorPrefs` 値を `_reloadBaseline` に記録し、`_hasPendingReload = false` に設定します。
2. 各 `Set` または `SetMany` は `EditorPrefs` に書き込み、`Changed` を発生させ、`UpdatePendingReload()` を呼びます。`UpdatePendingReload()` は各リロード必須スイッチの現在の `EditorPrefs` 値を基準値と比較します。1 つでも異なれば `_hasPendingReload` が `true` になり `PendingReloadChanged` が発生し、すべて一致すれば `false` になって再びイベントが発生します。
3. `HasPendingReload` は読み取り時に同じ比較を遅延実行するため、イベントが届く前でも常に最新の状態を返します。

## リロードバナー

`HasPendingReload` が true のとき、ウィンドウと Preferences ページの両方で、上部の免責事項のすぐ下に赤いバナー（`reloadBar`、赤みのある背景と枠線）が表示されます。バナーには次が含まれます:

- ローカライズされたメッセージ `label.vrcfury_disabler.reload_pending`（「変更を反映するにはスクリプトのリロードが必要です。」）。
- `EditorUtility.RequestScriptReload()` を呼び出す **スクリプトをリロード** ボタン（`label.vrcfury_disabler.reload_scripts`）。

両方のビューは `PendingReloadChanged` を購読し、接続、切り離し、設定変更時にバナーの表示（`DisplayStyle.Flex` または `DisplayStyle.None`）を更新するため、2 つの入口でバナーは同時に表示・非表示になります。

## リロードせずにバナーを消す

保留状態はドメイン読み込み時の基準値との比較なので、リロード必須スイッチをスクリプトが最後に読み込まれたときの値に戻すと、バナーはすぐに消えます。例えば、フックスイッチをオンにしてからリロード前に再びオフに戻すと、値が基準値と一致するためリロードは不要です。別のリロード必須スイッチを切り替えても、他のスイッチが基準値と異なる間はバナーは消えません。

## リロードでバナーを消す

手動のスクリプトリロード（**スクリプトをリロード** ボタン、またはドメインの再読み込みを引き起こすスクリプト変更や操作）は静的状態を作り直します。次に設定へアクセスしたときに現在の `EditorPrefs` 値から新しい基準値が取得され、`_hasPendingReload` は `false` から始まり、VRCFury のフック初期化は新しいスイッチ値で実行されます。その後、リロード必須スイッチが再び変更されるまでバナーは表示されません。

## 関連ページ

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [インターフェース](./Interface.md)
