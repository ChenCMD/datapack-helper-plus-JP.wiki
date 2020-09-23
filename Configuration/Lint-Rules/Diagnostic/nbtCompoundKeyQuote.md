# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

NBT compoundのキーに引用符を必要とするかどうか。

- (`false`): 必要なときのみ引用符で囲む。
- (`true`): 常に引用符で囲む。

# 例

## Default

```json
{
    "nbtCompoundKeyQuote": null
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {"Invisible": 1b}
summon minecraft:armor_stand ~ ~ ~ {"this is crazy": 1b}
```

## False

```json
{
    "nbtCompoundKeyQuote": ["warning", false]
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {"this is crazy": 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {"Invisible": 1b}
```

## True

```json
{
    "nbtCompoundKeyQuote": ["warning", true]
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {"Invisible": 1b}
summon minecraft:armor_stand ~ ~ ~ {"this is crazy": 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
