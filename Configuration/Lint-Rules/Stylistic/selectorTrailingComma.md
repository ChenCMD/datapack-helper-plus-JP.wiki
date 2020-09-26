# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

セレクターの最後の数値の末尾のコンマを付けるかどうか。

- (boolean)

# 例

## Default

```json
{
    "selectorTrailingComma": false
}
```

### 👍 良い例
```mcfunction
kill @e[type=!minecraft:player,tag=foo]
```

### 👎 悪い例
```mcfunction
kill @e[type=!minecraft:player,tag=foo,]
```

## True

```json
{
    "selectorTrailingComma": true
}
```

### 👍 良い例
```mcfunction
kill @e[type=!minecraft:player,tag=foo,]
```

### 👎 悪い例
```mcfunction
kill @e[type=!minecraft:player,tag=foo]
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
