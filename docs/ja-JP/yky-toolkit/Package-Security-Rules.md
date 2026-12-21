# パッケージセキュリティルール

YKY Toolkit はインポート前に、パッケージのコードを一切実行せずに `.unitypackage` の内容をスキャンします。
チェックは JSON ルールで駆動されるため、C# スキャナーを変更せずに検出を確認、拡張、置き換えできます。

![パッケージセキュリティルールウィンドウ](/yky-toolkit/package-security-rules.png)

## ルールが実行される場所

スキャンは [パッケージインポートウィンドウ](./Package-Import.md) 内で、インポートボタンが有効になる前に実行されます。
ルールはアーカイブのパスとメタデータ、スクリプトとテキストの内容、バイナリから抽出した文字列、バイナリのヘッダーを
確認します。検出結果は重要度付きで報告されます:

| 重要度 | インポートへの影響 |
|----------|------------------|
| `Info` | 表示のみ。ブロックしません。 |
| `Warning` | **警告**（WARN）バッジ付きで表示。ブロックしません。 |
| `High` | **強制的にインポート（非推奨）** にチェックを入れるまでインポートをブロック。**危険**（RISK）バッジ。 |
| `Critical` | **強制的にインポート（非推奨）** にチェックを入れるまでインポートをブロック。**危険**（RISK）バッジ。 |

スキャンは静的なパターンとメタデータのチェックです。クリーンな結果はパッケージが安全であることを証明しません。

## 組み込みルール

パッケージには `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/` の下に **52 個の組み込みルール** が
同梱されています。これらは常に読み込まれ、ネットワーク接続は不要で、プロジェクトウィンドウからは編集できません。
対象は以下のとおりです:

| グループ | ルールが探すもの | 例 |
|-------|-------------------------|----------|
| コードの実行と読み込み | 外部プロセス、シェルツール、動的アセンブリ読み込み、実行時のコード生成。 | `cs.process-launch`、`cs.dynamic-assembly-load`、`cs.reflection-emit`、`shell-tool` |
| ネイティブコード | P/Invoke インポート、ネイティブエクスポート、プロセスインジェクションやキー取得の API。 | `cs.native-import`、`cs.native-export`、`cs.dangerous-native-api`、`bin.dangerous-native-api` |
| ネットワークと外部送信 | HTTP クライアント、fetch/download/upload 呼び出し、DNS 参照、生ソケット、リスナー、埋め込みブラウザー、ハードコードされたリモート URL、ダウンロードと実行の組み合わせ、webhook/paste/tunnel エンドポイント。 | `cs.network-client`、`cs.network-fetch`、`cs.raw-socket`、`cs.remote-endpoint`、`cs.download-and-execute`、`script.network-download`、`script.exfil-endpoint`、`bin.network-client` |
| 永続化と自動実行 | レジストリの Run キー、スケジュールタスク、サービス、スタートアップフォルダー、cron/systemd/LaunchAgents、エディターの読み込みフック。 | `persistence-command`、`script.persistence-unix`、`cs.editor-auto-run` |
| 防御回避と難読化 | AMSI/Defender/ETW の改ざん、アンチデバッグ、ファイアウォールやシャドウコピーの改ざん、エンコードされたコマンド、長い Base64 やバイト列。 | `cs.anti-security`、`cs.anti-debugging`、`script.defense-evasion-command`、`script.powershell-encoded`、`cs.base64-decode`、`cs.obfuscated-bytes` |
| 認証情報とシークレット | ブラウザーの認証情報、トークン、秘密鍵、ウォレットファイル、認証情報ダンプツール、LSASS/SAM ダンプ。 | `cs.credential-access`、`cs.credential-dumping` |
| ファイルの種類と構造 | DLL、実行可能ファイル、スクリプト、マクロ有効な Office ファイル、ネストされたパッケージ、git フック、危険なパス、無効な PE/ELF/Mach-O/MSI ヘッダー。 | `file.dll-import`、`file.executable-import`、`file.high-risk-type`、`file.office-macro`、`file.nested-package`、`file.git-hook`、`file.invalid-pe`、`path.traversal` |
| バイナリの文字列 | コンパイル済みファイル内に見つかるシェルツール、永続化、セキュリティ改ざん、動的読み込み、ネットワークアップロード、リモートエンドポイント。 | `bin.shell-tool`、`bin.persistence`、`bin.anti-security`、`bin.dynamic-assembly`、`bin.network-upload`、`bin.remote-endpoint` |

正確なパターンと重要度はルールファイル一式がリファレンスです。JSON スキーマは下記およびパッケージ内の
`Editor/SecurityRules/README.md` に記載されています。

## ルールウィンドウ

**Tools &gt; YKYToolkit &gt; Package Security Rules** を開くか、[環境設定](./Preferences.md) の **ルールウィンドウを開く** を
使います。このウィンドウではプロジェクトルールとリモートリンクを管理します。

### リモートルールリンク

- `http` または `https` の URL を入力して **リンクを追加** を押すと、リンクが保存されます。リンクはグローバルに
  保存されるため他のプロジェクトでも利用できますが、自動的にはダウンロードされません。
- **インストール / 更新** は URL から JSON をダウンロードして検証し、このプロジェクトの
  `UserSettings/YKYToolkit/SecurityRules/` の下にのみ書き込みます。インストールの記録は
  `UserSettings/YKYToolkit/PackageSecurityRules.installed.json` に保存されます。
- **アンインストール** はインストール済みのプロジェクトルールファイルとそのインストール記録を削除します。
  グローバルリンクは残ります。
- **リンクを削除** はグローバルリンクを削除します。以前にインストールしたプロジェクトファイルは保持され、
  **ローカル**（`Local`）ルールになります。そのファイルを削除するには、そのルールのプロジェクトルール行で
  **削除** を使うか、リンクを再追加して **アンインストール** を使います。
- **再読み込み** は一覧を再読み込みします。**ルールフォルダーを開く** は必要に応じてプロジェクトルールフォルダーを
  作成し、OS のファイルマネージャーで表示します。

### プロジェクトルール

`<project>/UserSettings/YKYToolkit/SecurityRules/` 内のすべての `*.json` ファイルがプロジェクトルールとして
読み込まれます。一覧にはルールの読み込み元、重要度、タイトル、ルール ID、ファイル名、取得元 URL が表示され、
ファイルが無効な場合はエラー行も表示されます。

| 読み込み元 | 意味 |
|--------|------|
| `Network` | ファイルは、リモートルールリンク一覧にまだある URL からインストールされたものとして記録されています。 |
| `Local` | ファイルはプロジェクトルールフォルダーにありますが、現在はネットワークダウンロードとして登録されていません。手動でコピーしたファイルや、リンクが削除された後のインストール済みファイルが含まれます。 |
| `Legacy local` | 以前の統合ファイル `UserSettings/YKYToolkit/PackageSecurityRules.json` から読み込まれたルール。 |

読み込み元が **ローカル**（`Local`）または **旧ローカル**（`Legacy local`）の行には **削除** ボタンがあります:

- **ローカル** 行の **削除** は、そのルールの JSON ファイルを `UserSettings/YKYToolkit/SecurityRules/` から削除し、
  そのファイルのインストール記録があれば消去します。他のプロジェクトルールとグローバルのリモートリンクは変更されません。
- **旧ローカル** 行の **削除** は、そのルールを `PackageSecurityRules.json` から削除します。最後のルールが削除された場合、
  または旧ファイルが無効で使用できるルールがない場合、ファイル自体が削除されます。
- ネットワークルールはリモートルールリンクの **アンインストール** で削除します。組み込みルールはプロジェクトから
  削除できません。
- 削除に失敗した場合、他の項目は削除されず、プロジェクトルールのツールバーの下に理由が表示されます。

プロジェクトルールは同じ `id` を持つ組み込みルールまたは旧ルールを上書きします。`"disabled": true` のルールは
ディスク上に残りますが、スキャナーではスキップされます。無効なルールファイルはスキャンを止めません。
**無効なルールファイル** とその理由が一覧に表示されます。

## ルールの形式

ルールは UTF-8 の JSON ファイルで、1 ファイルに 1 ルール、最大 1 MB です。`schema` は `1` です。

```json
{
  "schema": 1,
  "id": "cs.example-rule",
  "category": "Execution",
  "severity": "High",
  "title": "Example rule",
  "description": "Shown in the security check panel.",
  "disabled": false,
  "match": {
    "extensions": [".cs", ".csx"],
    "notExtensions": [".txt"],
    "pathRegex": "(^|/)Editor/",
    "fileNameRegex": "^Evil",
    "minBytes": 0,
    "maxBytes": 0,
    "conditions": [
      {
        "type": "regex",
        "scope": "text",
        "pattern": "Process\\.Start\\s*\\(",
        "ignoreCase": true,
        "stripComments": true
      }
    ]
  }
}
```

### トップレベルフィールド

| フィールド | 説明 |
|-------|-------------|
| `schema` | `1` である必要があります（未指定または `0` はバージョン 1 として扱われます）。 |
| `id` | 一意なルール ID。プロジェクトルールは同じ ID の組み込みルールまたは旧ルールを上書きします。 |
| `category` | 検出結果に表示される自由形式のカテゴリ。例: `Execution`、`Network`、`Custom`。 |
| `severity` | `Info`、`Warning`、`High`、`Critical`。 |
| `title` / `description` | 検出結果に表示されるテキスト。プレーンテキストまたはローカライズキーにできます。 |
| `titleKey` / `descriptionKey` | ローカライズキー。存在する場合は `title` / `description` より優先されます。 |
| `disabled` | 任意。`true` にするとファイルは残したままルールをスキップします。 |
| `match` | 必須のオブジェクト。どのファイルと内容がルールを発動させるかを記述します。 |

### マッチのメタデータ

すべて任意で、別途記載がない限り AND で組み合わされます:

| フィールド | 説明 |
|-------|-------------|
| `extensions` | 許可する拡張子。先頭のドットの有無はどちらでも可（`".cs"` または `"cs"`）。省略または空はすべての拡張子を意味し、`"*"` はワイルドカードです。 |
| `notExtensions` | 除外する拡張子。 |
| `pathRegex` | 正規化されたパッケージパスに対してテストされる .NET 正規表現。 |
| `fileNameRegex` | ファイル名のみに対してテストされる .NET 正規表現。 |
| `minBytes` / `maxBytes` | バイト単位のファイルサイズ範囲。`0` は上限なしを意味します。 |

### 条件

`match.conditions` は任意です。省略または空の場合、ルールはメタデータのみとなり、一致するすべてのファイルを
1 回ずつ報告します。存在する場合、ルールが発動するには **すべての** 条件が一致する必要があります。

#### 正規表現条件

```json
{
  "type": "regex",
  "scope": "text",
  "pattern": "DownloadString|WebClient",
  "ignoreCase": true,
  "multiline": false,
  "dotAll": false,
  "stripComments": true,
  "wholeText": false,
  "negate": false
}
```

- `scope`: `text`（既定）はファイルを UTF-8 テキストとして読み取ります。`strings` は先にバイナリから ASCII と
  UTF-16LE の文字列を抽出します。
- `ignoreCase`、`multiline`、`dotAll`: 標準の .NET 正規表現オプション。
- `stripComments`: `.cs` と `.csx` の場合、照合前に C# のコメントを削除します。
- `wholeText`: `false`（既定）は 1 行ずつ照合して一致する各行を報告します。`true` はテキスト全体を 1 回照合します。
  Multiline/dotAll または改行を含むパターンもテキスト全体の照合に切り替わります。
- `negate`: `true` はパターンが **見つからない** 場合に条件を満たします。

#### 16 進条件

```json
{
  "type": "hex",
  "hex": "4D 5A",
  "offset": 0,
  "anywhere": false,
  "negate": false
}
```

- `hex`: 16 進バイト。スペース、`:`、`-`、`_`、先頭の `0x` が使えます。
- `offset`: `anywhere` が `false` のときに使うバイトオフセット（既定は `0`）。
- `anywhere`: `true` はファイル全体からバイト列を検索します。
- `negate`: `true` はバイト列が **存在しない** 場合に条件を満たします。無効な PE/ELF/Mach-O/MSI ヘッダー
  ルールで使われています。

## ルールファイルの場所

| 場所 | 目的 |
|----------|---------|
| `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/*.json` | パッケージに同梱される組み込みルール。 |
| `<project>/UserSettings/YKYToolkit/SecurityRules/*.json` | ローカルファイルとインストールしたネットワークダウンロードの両方を含むプロジェクトルール。 |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.installed.json` | ネットワークからダウンロードしたルールのインストール記録。メタデータのみ。 |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.json` | 旧統合ルールファイル。互換性のため `Legacy local` ルールとして引き続き読み込まれます。 |

プロジェクトの `UserSettings/` フォルダーはローカルなプロジェクト状態であり、通常はバージョン管理で無視されます。
