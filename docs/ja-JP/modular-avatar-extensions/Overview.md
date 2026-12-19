# 概要

Modular Avatar Extensions は、Modular Avatar のアバターワークフロー向けに追加のコンポーネントとステートマシンビヘイビアを追加します。ほとんどのコンポーネントはエディター専用のヘルパーで、標準の VRChat コンポーネントに変換されるか、アバターのビルド時に適用され、その後ビルドされたアバターから削除されます。

コンポーネントは **Add Component** の **Modular Avatar EX** メニューから利用できます。以下のページでは影響する対象ごとにグループ分けしています。

## 含まれるもの

| 分野 | コンポーネント | ページ |
| --- | --- | --- |
| Transform と階層 | Transform Lock、Transform Follower、Move To Root、Move To Root Of Reference、New Name、View Position、World Scale、Layer Index Control、MMD Layer Fix | [Transform と階層](./Transform-and-Hierarchy.md) |
| リアクティブオブジェクト | Param-Only Object、Local Only Object、Friends-Only Object、Preview Mode-Only Object、Turn On In Build、Turn Off In Build、Editor Only、Constraint Disabler | [リアクティブオブジェクト](./Reactive-Objects.md) |
| コンストレイント | Parent Constraint、Position Constraint、Rotation Constraint、Scale Constraint、Aim Constraint、Look At Constraint | [コンストレイント](./Constraints.md) |
| ダイナミクス | Phys Bone、Phys Bone Collider、Phys Bone Root Transform Path、Phys Bone Collider Root Transform Path、Contact Sender、Contact Receiver、Contact Sender Root Transform Path、Contact Receiver Root Transform Path | [ダイナミクス](./Dynamics.md) |
| アバターとレンダリング | Head Chop、Change Material In Build、GPU Instancing、d4rk Avatar Optimizer Exclude | [アバターとレンダリング](./Avatar-and-Rendering.md) |
| アイコン | Icon Generator、Icon Generator Of Reference、Icon Generator Target、Extra Data - With Shape Key | [アイコンジェネレーター](./Icons.md) |

## コンポーネントの仕組み

- **エディターヘルパー**: Transform Lock、Transform Follower、アイコンジェネレーターツールなどのコンポーネントはエディター内で動作し、ランタイムコンポーネントを作成しません。
- **ビルド時のラッパー**: コンストレイント、Phys Bone、コンタクト、Head Chop、および HeadChop のようなラッパーは、NDMF/Modular Avatar のビルド中に VRChat コンポーネントに変換されます。
- **ビルド時の変更**: リアクティブオブジェクトコンポーネントとビルド状態コンポーネント（Turn On/Turn Off、New Name、Move To Root、Change Material、GPU Instancing など）は、アバターのビルド中にアバターを変更します。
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
