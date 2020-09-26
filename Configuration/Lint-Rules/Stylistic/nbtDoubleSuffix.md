# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

double型NBTの接尾辞を指定。

- (`"d"`)
- (`"D"`)

# 例

## Default

```json
{
    "nbtDoubleSuffix": "d"
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0D}
```

## D

```json
{
    "nbtDoubleSuffix": "D"
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0D}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
