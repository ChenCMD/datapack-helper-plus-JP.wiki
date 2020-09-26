# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

blockstate内の等号の前後に空白を入れる。

- (object) Root.
    - `before`: (数値) 等号の前の空白の数。
    - `after`: (数値) 等号の後の空白の数。

# 例

## Default

```json
{
    "blockStateEqualSpacing": { "before": 0, "after": 0 }
}
```

### 👍 良い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face= ceiling]
setblock ~ ~ ~ minecraft:stone_button[face =ceiling]
setblock ~ ~ ~ minecraft:stone_button[face = ceiling]
```

## Spacious

```json
{
    "blockStateEqualSpacing": { "before": 1, "after": 1 }
}
```

### 👍 良い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face = ceiling]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
setblock ~ ~ ~ minecraft:stone_button[face= ceiling]
setblock ~ ~ ~ minecraft:stone_button[face =ceiling]
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
