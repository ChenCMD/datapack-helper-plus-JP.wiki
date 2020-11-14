# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

float型NBTの接尾辞を指定します。

- (`"f"`)
- (`"F"`)

# 例

## Default

```json
{
    "nbtFloatSuffix": "f"
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0f}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0F}
```

## F

```json
{
    "nbtFloatSuffix": "F"
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0F}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0f}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
