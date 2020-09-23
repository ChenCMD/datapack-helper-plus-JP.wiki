# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

NBT compoundのキーをソートするかどうか。

- (`"alphabetically"`): 大文字小文字を区別せず、アルファベット順にソートする。
- (`"nbtdoc"`): nbtdocsと同じ順序でソートする。このオプションはまだ完成していません。

# 例

## デフォルト

```json
{
    "nbtCompoundSortKeys": null
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Glowing: 1b, Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Glowing: 1b}
```

## アルファベット順

```json
{
    "nbtCompoundSortKeys": ["warning", "alphabetically"]
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Glowing: 1b, Invisible: 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Glowing: 1b}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
