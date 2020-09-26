# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

blockstate内の最後のキーと値のペアの末尾のコンマを置くかどうか。

- (boolean)

# 例

## Default

```json
{
    "blockStateTrailingComma": false
}
```

### 👍 良い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,]
```

## True

```json
{
    "blockStateTrailingComma": true
}
```

### 👍 良い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
