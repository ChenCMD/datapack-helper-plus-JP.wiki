# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

セレクター内の等号の前後に空白を入れる。

- (object) Root.
    - `before`: (数値) 等号の前の空白の数。
    - `after`: (数値) 等号の後の空白の数。

# 例

## Default

```json
{
    "selectorEqualSpacing": { "before": 0, "after": 0 }
}
```

### 👍 良い例
```mcfunction
kill @e[type=!minecraft:player]
```

### 👎 悪い例
```mcfunction
kill @e[type= !minecraft:player]
kill @e[type = !minecraft:player]
```

## Spacious

```json
{
    "selectorEqualSpacing": { "before": 1, "after": 1 }
}
```

### 👍 良い例
```mcfunction
kill @e[type = !minecraft:player]
```

### 👎 悪い例
```mcfunction
kill @e[type=!minecraft:player]
kill @e[type= !minecraft:player]
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
