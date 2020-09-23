# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

NBT compound keyに一貫した命名規則を適用します。

- (`"camelCase"`)
- (`"PascalCase"`)
- (`"snake_case"`)
- (`"SCREAMING_SNAKE_CASE"`)
- (`"kebab-case"`)

# 例

## Default

```json
{
    "nameOfNbtCompoundTagKeys": null
}
```

### 👍 良い例
```mcfunction
give @s minecraft:stone{fooByte: 1b}
give @s minecraft:stone{FooByte: 1b}
give @s minecraft:stone{foo_byte: 1b}
give @s minecraft:stone{FOO_BYTE: 1b}
give @s minecraft:stone{foo-byte: 1b}
```

## Camel Case

```json
{
    "nameOfNbtCompoundTagKeys": ["warning", "camelCase"]
}
```

### 👍 良い例
```mcfunction
give @s minecraft:stone{fooByte: 1b}
```

### 👎 悪い例
```mcfunction
give @s minecraft:stone{FooByte: 1b}
give @s minecraft:stone{foo_byte: 1b}
give @s minecraft:stone{FOO_BYTE: 1b}
give @s minecraft:stone{foo-byte: 1b}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
