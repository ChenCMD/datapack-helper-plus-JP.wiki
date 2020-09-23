# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

NBT文字列の引用符の種類を強制する。

- (`"always single"`): 常に一重引用符を使用する (`'`).
- (`"always double"`): 常に二重引用符を使用する (`"`).
- (`"prefer single"`): 常に一重引用符を使用する (`'`)文字列内に一重引用符が存在していない場合。
- (`"prefer double"`): 常に二重引用符を使用する (`"`)文字列内に二重引用符が存在していない場合。

# 例

## Default

```json
{
    "stringQuoteType": ["warning", "prefer double"]
}
```

### 👍 良い例
```mcfunction
datapack enable "file/xxx.zip"
datapack enable "file/xxx'ooo.zip"
datapack enable 'file/xxx"ooo.zip'
```

### 👎 悪い例
```mcfunction
datapack enable 'file/xxx.zip'
datapack enable 'file/xxx\'ooo.zip'
datapack enable "file/xxx\"ooo.zip"
```

## Always Double

```json
{
    "stringQuoteType": ["warning", "always double"]
}
```

### 👍 良い例
```mcfunction
datapack enable "file/xxx.zip"
datapack enable "file/xxx'ooo.zip"
datapack enable "file/xxx\"ooo.zip"
```

### 👎 悪い例
```mcfunction
datapack enable 'file/xxx.zip'
datapack enable 'file/xxx\'ooo.zip'
datapack enable 'file/xxx"ooo.zip'
```

## 無効化

```json
{
    "stringQuoteType": null
}
```

### 👍 良い例
```mcfunction
datapack enable "file/xxx.zip"
datapack enable 'file/xxx.zip'
datapack enable "file/xxx'ooo.zip"
datapack enable 'file/xxx\'ooo.zip'
datapack enable "file/xxx\"ooo.zip"
datapack enable 'file/xxx"ooo.zip'
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
