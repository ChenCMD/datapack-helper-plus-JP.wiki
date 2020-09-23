# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

セレクターの引数に引用符を必要とするかどうか。

- (`false`): 引用符で囲まない。
- (`true`): 常に引用符で囲む。

# 例

## Default

```json
{
    "selectorKeyQuote": null
}
```

### 👍 良い例
```mcfunction
kill @e[tag=foo]
kill @e["tag"=foo]
```

## False

```json
{
    "selectorKeyQuote": ["warning", false]
}
```

### 👍 良い例
```mcfunction
kill @e[tag=foo]
```

### 👎 悪い例
```mcfunction
kill @e["tag"=foo]
```

## True

```json
{
    "selectorKeyQuote": ["warning", true]
}
```

### 👍 良い例
```mcfunction
kill @e["tag"=foo]
```

### 👎 悪い例
```mcfunction
kill @e[tag=foo]
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
