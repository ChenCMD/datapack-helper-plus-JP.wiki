# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

文字列の要素に引用符を必要とするかどうか。

- (`false`): 必要なときのみ引用符で囲む。
- (`true`): 常に引用符で囲む。

# 例

## Default

```json
{
    "nbtStringQuote": ["warning", true]
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: ["foo"]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["crazy tag"]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: [foo]}
```

## False

```json
{
    "nbtStringQuote": ["warning", false]
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: [foo]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["crazy tag"]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: ["foo"]}
```

## 無効化

```json
{
    "nbtStringQuote": null
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: [foo]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["foo"]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["crazy tag"]}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
