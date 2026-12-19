# インストール

パッケージは `io.github.ykysnk.ui-toolkit-patches` で、<https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/> のリポジトリを通じて配布されています。

ALCOM または VPM CLI にリポジトリを追加し、**UI Toolkit Patches** をインストールします。その VPM 依存である `io.github.ykysnk.utils` と `io.github.ykysnk.localization` は自動的にインストールされます。Unity 2022.3 以降が必要です。

## インストール後

パッケージは自動で有効になり、開くためのメニュー項目は追加されません。パッチを適用した Unity エディタを使用する場所に、UI Toolkit ビューが表示されます:

- `AnimatorStateMachine`（例: Animator Controller のレイヤーやサブステートマシン）を選択すると、[Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md) が表示されます。
- インスペクターからプレハブインスタンスのオーバーライドを開くと [プレハブオーバーライドウィンドウ](./Prefab-Overrides-Window.md) が表示され、行を選択すると [プレハブ比較](./Prefab-Comparison.md) ポップアップが開きます。
- Windows では **Edit &gt; Preferences &gt; UI Toolkit Patches**、macOS では **Unity &gt; Preferences &gt; UI Toolkit Patches** を開くと [環境設定](./Preferences.md) を変更できます。

どちらのオーバーライドも既定で有効です。ある機能について Unity 標準の IMGUI エディタに戻るには、[環境設定](./Preferences.md) でそのトグルをオフにします。

## 更新

通常どおり VPM クライアントからパッケージを更新します。インストールされたビューは VPM が選択したバージョンに従い、パッケージはプロジェクトアセットを作成しません。
