# 概要

> **免責事項:** Modular Avatar Extensions（MAEX）は、ゼロから作られた独立した非公式パッケージです。MAEX プロジェクトと Modular Avatar（MA）プロジェクトは完全に別個で無関係であり、MAEX は Modular Avatar の公式パッケージではなく、Modular Avatar プロジェクトやその作者とは提携・承認関係にありません。


Modular Avatar Extensions は、Modular Avatar のアバターワークフロー向けに追加のコンポーネントとステートマシンビヘイビアを追加します。ほとんどのコンポーネントはエディター専用のヘルパーで、標準の VRChat コンポーネントに変換されるか、アバターのビルド時に適用され、その後ビルドされたアバターから削除されます。

コンポーネントは **Add Component** の **Modular Avatar EX** メニューから利用できます。各コンポーネントには個別のページがあります。以下の表では、影響する対象ごとに各コンポーネントへのリンクをまとめています。

## 含まれるもの

| 分野 | コンポーネント |
| --- | --- |
| Transform と階層 | [Transform Lock](./Transform-Lock.md)、[Transform Follower](./Transform-Follower.md)、[Move To Root](./Move-To-Root.md)、[Move To Root Of Reference](./Move-To-Root-Of-Reference.md)、[New Name](./New-Name.md)、[View Position](./View-Position.md)、[World Scale](./World-Scale.md)、[Layer Index Control](./Layer-Index-Control.md)、[MMD Layer Fix](./MMD-Layer-Fix.md) |
| リアクティブオブジェクト | [Param-Only Object](./Param-Only-Object.md)、[Local Only Object](./Local-Only-Object.md)、[Friends-Only Object](./Friends-Only-Object.md)、[Preview Mode-Only Object](./Preview-Mode-Only-Object.md)、[Turn On In Build](./Turn-On-In-Build.md)、[Turn Off In Build](./Turn-Off-In-Build.md)、[Editor Only](./Editor-Only.md)、[Constraint Disabler](./Constraint-Disabler.md)（非推奨） |
| コンストレイント | [Parent Constraint](./Parent-Constraint.md)、[Position Constraint](./Position-Constraint.md)、[Rotation Constraint](./Rotation-Constraint.md)、[Scale Constraint](./Scale-Constraint.md)、[Aim Constraint](./Aim-Constraint.md)、[Look At Constraint](./Look-At-Constraint.md) |
| ダイナミクス | [Phys Bone](./Phys-Bone.md)、[Phys Bone Collider](./Phys-Bone-Collider.md)、[Contact Sender](./Contact-Sender.md)、[Contact Receiver](./Contact-Receiver.md)、[Phys Bone Root Transform Path](./Phys-Bone-Root-Transform-Path.md)（非推奨）、[Phys Bone Collider Root Transform Path](./Phys-Bone-Collider-Root-Transform-Path.md)（非推奨）、[Contact Sender Root Transform Path](./Contact-Sender-Root-Transform-Path.md)（非推奨）、[Contact Receiver Root Transform Path](./Contact-Receiver-Root-Transform-Path.md)（非推奨） |
| アバターとレンダリング | [Head Chop](./Head-Chop.md)、[Change Material In Build](./Change-Material-In-Build.md)（非推奨）、[d4rk Avatar Optimizer Exclude](./D4Rk-Avatar-Optimizer-Exclude.md) |
| アイコン | [Icon Generator](./Icon-Generator.md)、[Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)、[Icon Generator Target](./Icon-Generator-Target.md)、[Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md) |

## コンポーネントの仕組み

- **エディターヘルパー**: Transform Lock、Transform Follower、アイコンジェネレーターツールなどのコンポーネントはエディター内で動作し、ランタイムコンポーネントを作成しません。
- **ビルド時のラッパー**: コンストレイント、Phys Bone、コンタクト、Head Chop、および HeadChop のようなラッパーは、NDMF/Modular Avatar のビルド中に VRChat コンポーネントに変換されます。
- **ビルド時の変更**: リアクティブオブジェクトコンポーネントとビルド状態コンポーネント（Turn On/Turn Off、New Name、Move To Root、Change Material（非推奨）など）は、アバターのビルド中にアバターを変更します。
- **クリーンアップ**: MAEX コンポーネントは既定でビルドされたアバターから削除されます。必要に応じて `AvatarMaexComponent` の `DontDestroyOnBuild` オプションでコンポーネントを残せます。

このパッケージは Modular Avatar の NDMF ビルドパイプライン（`io.github.ykysnk.ModularAvatarExtensions`）を使用します。いくつかの機能は VRChat SDK も必要とします。アバター専用の機能は VRChat Avatars SDK の定義でガードされ、PhysBone/Contact/Head Chop の変換には VRChat SDK の基本パッケージが必要です。

## 要件

- Unity 2022.3 以降。
- Modular Avatar（`nadena.dev.modular-avatar`）。NDMF を提供します。
- アバター機能と VRChat コンポーネント変換のための VRChat SDK（`com.vrchat.base` と `com.vrchat.avatars`）。
- インストールには ALCOM や VPM CLI などの VPM クライアントを推奨します。

## 依存関係

| パッケージ | 理由 |
| --- | --- |
| `nadena.dev.modular-avatar` | MAEX コンポーネントを変換・適用するために使用する Modular Avatar と NDMF ビルドパイプライン。 |
| `io.github.ykysnk.utils` | リフレクション、エディターヘルパー、共有パッチユーティリティ。 |
| `io.github.ykysnk.localization` | ローカライズされたインスペクターのラベル、メッセージ、言語ピッカー。 |
