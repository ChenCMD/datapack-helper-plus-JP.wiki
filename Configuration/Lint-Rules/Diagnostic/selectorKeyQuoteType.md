# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

Enforce the type of entity selector key quotation marks.

- (`"always single"`): 常に一重引用符を使用する (`'`).
- (`"always double"`): 常に二重引用符を使用する (`"`).
- (`"prefer single"`): 常に一重引用符を使用する (`'`) 文字列内に一重引用符が存在していない場合。このケース内においては、`"always single"`と全く同じ挙動をします。
- (`"prefer double"`): 常に二重引用符を使用する (`"`) 文字列内に二重引用符が存在していない場合。このケース内においては、`"always double"`と全く同じ挙動をします。

# 例

## Default

```json
{
    "selectorKeyQuoteType": null
}
```

### 👍 良い例
```mcfunction
kill @a["tag"=foo]
kill @a['tag'=foo]
```

## Always Double

```json
{
    "selectorKeyQuoteType": ["warning", "always double"]
}
```

### 👍 良い例
```mcfunction
kill @a["tag"=foo]
```

### 👎 悪い例
```mcfunction
kill @a['tag'=foo]
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
