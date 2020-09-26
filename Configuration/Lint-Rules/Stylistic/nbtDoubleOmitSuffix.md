# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

可能であれば、double型NBTの接尾辞を省略するかどうか。

- (boolean)

# 例

## Default

```json
{
    "nbtDoubleOmitSuffix": false
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0}
```

## True

```json
{
    "nbtDoubleOmitSuffix": true
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
