# 環境設定

Windows では **Edit &gt; Preferences &gt; UI Toolkit Patches**、macOS では **Unity &gt; Preferences &gt; UI Toolkit Patches** を開きます。

![UI Toolkit Patches の環境設定](/ui-toolkit-patches/preferences.png)

## オーバーライドの切り替え

| 設定 | 既定値 | 効果 |
| --- | --- | --- |
| Animator ステートマシンインスペクターを上書き | オン | [UI Toolkit の Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md) を表示します。オフにすると Unity 標準のインスペクターを使います。 |
| Prefab Overrides ウィンドウを上書き | オン | [UI Toolkit のプレハブオーバーライドウィンドウ](./Prefab-Overrides-Window.md) と [プレハブ比較](./Prefab-Comparison.md) を表示します。オフにすると Unity 標準のウィンドウを使います。 |

各トグルは対応するエディタの描画時に確認されるため、変更はそのエディタを次に開くか更新したときに反映されます。

## 言語

言語セレクターは、パッケージのメニュー項目と環境設定ラベルに使われる言語を変更します。利用できる言語は次のとおりです:

- 英語 (`en-US`)
- 日本語 (`ja-JP`)
- 簡体字中国語 (`zh-CN`)
- 繁体字中国語 (`zh-TW`)

選択はトグルの値と一緒に、ユーザーごとに `EditorPrefs` へ保存されます:

| キー | 型 | 既定値 |
| --- | --- | --- |
| `io.github.ykysnk.ui-toolkit-patches.override-state-machine-inspector` | bool | `true` |
| `io.github.ykysnk.ui-toolkit-patches.override-prefab-overrides-window` | bool | `true` |

選択した言語は、パッケージのローカライゼーション ID の下で `io.github.ykysnk.localization` によって保存されます。
