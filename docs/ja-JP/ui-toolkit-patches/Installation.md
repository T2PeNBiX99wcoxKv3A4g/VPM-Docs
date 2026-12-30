# インストール

パッケージは `io.github.ykysnk.ui-toolkit-patches` で、<https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/> のリポジトリから配布されます。

このリポジトリを ALCOM または VPM CLI に追加し、**UI Toolkit Patches** をインストールしてください。VPM 依存の `io.github.ykysnk.utils` と `io.github.ykysnk.localization` は自動でインストールされます。Unity 2022.3 以降が必要です。

## インストール後

パッケージは自動で有効になり、開くためのメニュー項目は追加しません。パッチ済みの Unity エディターを使うと、それぞれの UI Toolkit ビューが表示されます。

- `AnimatorStateMachine` を選択すると [Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md) が表示されます。
- Prefab インスタンスのオーバーライドを開くと [Prefab Overrides ウィンドウ](./Prefab-Overrides-Window.md) と [Prefab 比較](./Prefab-Comparison.md) が表示されます。
- [環境設定](./Preferences.md)で **Project ブラウザを書き換え（試験版）** をオンにすると [Project ブラウザー](./Project-Browser.md) を使用できます。
- 環境設定で **Console ウィンドウを書き換え** をオンにすると [Console ウィンドウ](./Console-Window.md) を使用できます。
- **Use UI Toolkit Context Menus** または **Override Native Unity Dialogs** をオンにすると[コンテキストメニューとダイアログ](./Context-Menus.md)が使用できます。
- Windows では **Edit &gt; Preferences &gt; UI Toolkit Patches**、macOS では **Unity &gt; Preferences &gt; UI Toolkit Patches** を開き、すべての[環境設定](./Preferences.md)を変更できます。

Animator と Prefab の置き換えは既定で有効です。Project ブラウザー、Console、コンテキストメニュー、ダイアログの置き換えは既定でオフです。

## 更新

通常どおり VPM クライアントからパッケージを更新します。インストール済みのビューは VPM が選択したバージョンに従い、パッケージはプロジェクトアセットを作成しません。
