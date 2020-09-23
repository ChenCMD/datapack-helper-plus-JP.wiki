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
    "stringQuote": null
}
```

### 👍 良い例
```mcfunction
datapack enable vanilla
datapack enable "vanilla"
datapack enable "file/xxx.zip"
```

## False

```json
{
    "stringQuote": ["warning", false]
}
```

### 👍 良い例
```mcfunction
datapack enable vanilla
datapack enable "file/xxx.zip"
```

### 👎 悪い例
```mcfunction
datapack enable "vanilla"
```

## True

```json
{
    "stringQuote": ["warning", true]
}
```

### 👍 良い例
```mcfunction
datapack enable "vanilla"
datapack enable "file/xxx.zip"
```

### 👎 悪い例
```mcfunction
datapack enable vanilla
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
