# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBT配列の最後の数値の末尾のコンマを付けるかどうか。

- (boolean)

# 例

## Default

```json
{
    "nbtArrayTrailingComma": false
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3,]}
```

## True

```json
{
    "nbtArrayTrailingComma": true
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3,]}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
