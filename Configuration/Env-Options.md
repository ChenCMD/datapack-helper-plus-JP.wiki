DHPが提供する`mcfunction`ファイルの環境設定はいくつかあります。
これらは`datapack.env.*`設定セクションの下に置かれます。

- [オプションのリスト](#オプションのリスト)
    - [`cmdVersion`](#cmdversion)
        - [利用可能なオプション](#利用可能なオプション)
    - [`dataSource`](#datasource)
        - [利用可能なオプション](#利用可能なオプション-1)
    - [`dataVersion`](#dataversion)
        - [利用可能なオプション](#利用可能なオプション-2)
    - [`defaultVisibility`](#defaultvisibility)
        - [利用可能なオプション](#利用可能なオプション-3)
    - [`dependsOnVanilla`](#dependsonvanilla)
        - [Avaizlable options](#利用可能なオプション-4)
    - [`detectionDepth`](#detectiondepth)
        - [利用可能なオプション](#利用可能なオプション-5)
    - [`exclude`](#exclude)
        - [例](#例)
    - [`include`](#include)
        - [例](#例-1)
    - [`language`](#language)
        - [利用可能なオプション](#利用可能なオプション-6)
    - [`permissionLevel`](#permissionlevel)
        - [利用可能なオプション](#利用可能なオプション-7)
- [History](#history)

# オプションのリスト

## `cmdVersion`

このプロジェクトのコマンド構文のバージョン。

### 利用可能なオプション

- `"1.16"`: (デフォルト)最新の[_Minecraft: Java Edition_ 1.16](https://minecraft.gamepedia.com/Java_Edition_1.16)
- `"1.15"`: [_Minecraft: Java Edition_ 1.15.2](https://minecraft.gamepedia.com/Java_Edition_1.15.2)

## `dataSource`

補完データのダウンロード元

### 利用可能なオプション

- `"GitHub"`: (デフォルト) 補完データをraw.githubusercontent.com`よりダウンロードします
- `"码云"`: 補完データを`gitee.com`よりダウンロードします。あなたの国/地域で`raw.githubusercontent.com`がブロックされている場合は、これを選択できます

## `dataVersion`

このプロジェクトの補完データバージョン。このオプションは、名前空間IDの補完に影響します。
(エンティティID、ブロックIDなど)、NBTタグ、およびNBTパス。

### 利用可能なオプション

- `"Latest snapshot"`: (デフォルト) 大文字小文字を区別しません。最新のスナップショットを使用します。
- `"Latest release"`: 大文字小文字を区別しません。最新のリリースを使用します。
- [バージョンマニフェスト](https://launchermeta.mojang.com/mc/game/version_manifest.json)のその他のバージョンID \([_Minecraft: Java Edition_ `19w40a`](https://minecraft.gamepedia.com/Java_Edition_19w40a)以降\)

## `defaultVisibility`

リソースの既定の表示設定を指定します。

[アクセス修飾子](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Access-Modifiers)も参照してください。

### 利用可能なオプション

- `"public"`: (デフォルト) Public.
- `"internal"`: Internal.
- `"private"`: Private.
- (Object) `@within`修飾子をシミュレートします。
    - `type`: このリソースにアクセスできるファイルのタイプ。[ファイルタイプ](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Cache-Type#file-types)のいずれか、もしくは`*`
    - `pattern`: 名前空間ID 詳しい情報は[Access Modifiers](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Access-Modifiers)を参照してください。
- (配列) 一連の `@ within`修飾子をシミュレートします。
     - (Object) 上記のObjectと同じ形式を使用します。

## `dependsOnVanilla`

現在のワークスペースのデータパックがバニラデータパックに依存するかどうか。
このオプションを有効にすると、バニラデータパックの対応するデータの補完が提供されます。

### 利用可能なオプション

- `true`: (デフォルト) 有効化
- `false`:無効化

## `detectionDepth`

言語サーバーは再帰的に検出して`pack.mcmeta`ファイルと`data`フォルダがあるかどうかを確認します。
フォルダがデータパックかどうかを確認します。 この構成の値を変更することで、データパックの検出深度を変更できます
値を大きくするとチェックに時間がかかり、パフォーマンスが低下する可能性があることに注意してください。

`1`以上の値を設定すると、`.minecraft/saves/<save name>/datapacks`フォルダを直接開くことができます。
すべてのデータパックをエディタに追加する代わりに、エディタ内のすべてのデータパックを編集できます。
ワークスペースを手動で作成します。

### 利用可能なオプション

- 任意の整数 デフォルトは`1`です。

## `exclude`

検証から除外するファイル
ここに記載される文字列は[グロブパターン](https://en.wikipedia.org/wiki/Glob_(programming))として、
データパックのルートからの[相対ファイルパス](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths)として指定します。

### 例

```json
{
    "datapack.env.exclude": [
        "data/spgoding/functions/generated/**/*.mcfunction"
    ]
}
```

これにより、言語サーバーは`data/spgoding/functions/generated/`以下の`.mcfunction`の検証を行わなくなります。

## `include`

検証に含めるファイル
ここに記載される文字列は[グロブパターン](https://en.wikipedia.org/wiki/Glob_(programming))として、
データパックのルートからの[相対ファイルパス](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths)として指定します。
この設定は`exclude`よりも優先されます。

### 例

```json
{
    "datapack.env.exclude": [
        "data/spgoding/functions/generated/**/*.mcfunction"
    ],
    "datapack.env.include": [
        "data/spgoding/functions/generated/special.mcfunction"
    ]
}
```

これにより、言語サーバーは`data/spgoding/functions/generated/special.mcfunction`を除く`data/spgoding/functions/generated/`以下の`.mcfunction`の検証を行わなくなります。

## `言語`

言語サーバーが提供するテキストの言語

### 利用可能なオプション

- `"Default"`: (デフォルト)VSCodeで使用している言語
- *code*: 指定した言語

## `permissionLevel`

このプロジェクトの`mcfunction`ファイルに対して使用するpermissionlevel。
`server.properties`にて定義されている`function-permission-level`以下である必要があります。

### 利用可能なオプション

- `2`: (デフォルト) permission level `2`を使用する。
- `1`: permission level `1`を使用する。
- `3`: permission level `3`を使用する。
- `4`: permission level `4`を使用する。

# History

| Version                                                                                | 説明                                                                                                 |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [1.1.0](https://github.com/SPGoding/datapack-language-server/releases/tag/v1.1.0)      | `version`, `permissionLevel`を追加。                                                                 |
| [1.13.5](https://github.com/SPGoding/datapack-language-server/releases/tag/v1.13.5)    | `dataVersion`を追加。                                                                                |
| [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0) | `dataSource`, `dependsOnVanilla`, `exclude`, `include`を追加。 `version`を`cmdVersion`に名称変更。   |
| [2.1.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.1.0) | `language`を追加。                                                                                   |
| [3.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | `defaultVisibility`, `detectionDepth`を追加。                                                        |
