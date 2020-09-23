# ルールの詳細

⚠️ **Diagnostic**: これは、診断機能によって使用される診断ルールです。

🔧 **Fixable**: このルール違反はコードアクションによって修正可能です。

block stateの値がkeyでソートされるようにします。

- (`"alphabetically"`): 大文字小文字を区別せずにソートします。

# 例

## デフォルト

```json
{
    "blockStateSortKeys": null
}
```

### 👍 いい例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[powered=true,face=ceiling]
```

## アルファベット順

```json
{
    "blockStateSortKeys": ["warning", "alphabetically"]
}
```

### 👍 いい例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[powered=true,face=ceiling]
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
