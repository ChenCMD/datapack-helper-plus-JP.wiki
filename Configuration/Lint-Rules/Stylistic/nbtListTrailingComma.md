# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBTリストの最後の数値の末尾のコンマを付けるかどうか。

- (boolean)

# 例

## Default

```json
{
    "nbtListTrailingComma": false
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d,]}
```

## True

```json
{
    "nbtListTrailingComma": true
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d,]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
