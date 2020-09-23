# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

NBTPathのキーの引用符の種類を強制する。 バグ[(MC-175504)](https://bugs.mojang.com/browse/MC-175504)が存在するため、NBTPathのキーには一重引用符を使用しないでください。

- (`"always single"`): 常に一重引用符を使用する (`'`).
- (`"always double"`): 常に二重引用符を使用する (`"`).
- (`"prefer single"`): 常に一重引用符を使用する (`'`)文字列内に一重引用符が存在していない場合
- (`"prefer double"`): 常に二重引用符を使用する (`"`)文字列内に二重引用符が存在していない場合。

# 例

## Default

```json
{
    "nbtPathQuoteType": ["warning", "always double"]
}
```

### 👍 良い例
```mcfunction
data get entity @s "Inventory"
data get entity @s "crazy\"key"
```

### 👎 悪い例
```mcfunction
data get entity @s 'Inventory'
data get entity @s 'crazy"key'
```

## 無効化

```json
{
    "nbtPathQuoteType": null
}
```

### 👍 良い例
```mcfunction
data get entity @s "Inventory"
data get entity @s "crazy\"key"
data get entity @s 'Inventory'
data get entity @s 'crazy"key'
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
