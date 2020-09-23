# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

NBTPathのキーに引用符を必要とするかどうか。

- (`false`): 必要なときのみ引用符で囲む。
- (`true`): 常に引用符で囲む。

# 例

## Default

```json
{
    "nbtPathQuote": null
}
```

### 👍 良い例
```mcfunction
data get entity @s Invisible
data get entity @s "Invisible"
data get entity @s "this is crazy"
```

## False

```json
{
    "nbtPathQuote": ["warning", false]
}
```

### 👍 良い例
```mcfunction
data get entity @s Invisible
data get entity @s "this is crazy"
```

### 👎 悪い例
```mcfunction
data get entity @s "Invisible"
```

## True

```json
{
    "nbtPathQuote": ["warning", true]
}
```

### 👍 良い例
```mcfunction
data get entity @s "Invisible"
data get entity @s "this is crazy"
```

### 👎 悪い例
```mcfunction
data get entity @s Invisible
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
