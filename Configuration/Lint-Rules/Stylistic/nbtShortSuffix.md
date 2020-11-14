# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

short型NBTの接尾辞を指定します。

- (`"s"`)
- (`"S"`)

# 例

## Default

```json
{
    "nbtShortSuffix": "s"
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767s}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767S}
```

## S

```json
{
    "nbtShortSuffix": "S"
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767S}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767s}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
