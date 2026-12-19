# インストール

パッケージは `io.github.ykysnk.modular-avatar-extensions` で、<https://t2penbix99wcoxkv3a4g.github.io/VPM/> のリポジトリを通じて配布されています。

ALCOM または VPM CLI にリポジトリを追加し、**Modular Avatar Extensions** をインストールします。その VPM 依存関係である Modular Avatar、`io.github.ykysnk.utils`、`io.github.ykysnk.localization` は自動的にインストールされます。Unity 2022.3 以降が必要です。

アバター機能は VRChat SDK を使用します。プロジェクトに `com.vrchat.base` と `com.vrchat.avatars` もインストールしてください（VRChat Creator Companion または ALCOM が VRChat アバタープロジェクト向けに追加します）。

## インストール後

コンポーネントは **Add Component &gt; Modular Avatar EX** に表示されます。メニューのカテゴリには **Constraint** と **Reference Extra Datas** があり、残りのコンポーネントは **Modular Avatar EX** の直下にあります。完全な一覧は [概要](./Overview.md) を、個々のコンポーネントは [アイコンジェネレーター](./Icons.md) または [Transform と階層](./Transform-and-Hierarchy.md) を参照してください。

- アバターのオブジェクトにコンポーネントを追加し、インスペクターで設定します。ほとんどのコンポーネントは効果が適用された後にビルドされたアバターから削除されます。エディターヘルパー、ビルド時のラッパー、ビルド時の変更のどれに当たるかは各ページを参照してください。
- **Layer Index Control** はステートマシンビヘイビアです。Animator のビヘイビアメニューから Animator レイヤーのステートマシンに追加します。
- ビルド時の変更は Modular Avatar の NDMF ビルドパイプラインによって適用されます。変換された結果を確認するには、通常どおり Modular Avatar / NDMF を通じてアバターをビルドします。

## 更新

通常どおり VPM クライアントからパッケージを更新します。コンポーネントとそのインスペクターのレイアウトは VPM が選択したバージョンに従います。パッケージはプロジェクトアセットを作成しません。
