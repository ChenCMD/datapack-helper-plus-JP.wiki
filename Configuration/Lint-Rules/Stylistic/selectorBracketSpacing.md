# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

セレクターの角括弧内に空白を入れる。

- (object) Root.
    - `inside`: (数値) 括弧内の空白の数。
    - `zeroValue`: (数値) 任意。括弧内のセレクターが空(`[]`)である場合の括弧内の空白の数。 指定されていない場合は`inside`と同じ数値を使用します。
    - `oneValue`: (数値) 任意。括弧内のセレクターが1つのみの場合の括弧内の空白の数。指定されていない場合は`inside`と同じ数値を使用します。

# 例

## Default

```json
{
    "selectorBracketSpacing": { "inside": 0 }
}
```

### 👍 良い例
```mcfunction
kill @e[]
kill @e[type=!minecraft:player]
```

### 👎 悪い例
```mcfunction
kill @e[ ]
kill @e[ type=!minecraft:player ]
```

## Spacious

```json
{
    "selectorBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 良い例
```mcfunction
kill @e[]
kill @e[ type=!minecraft:player ]
```

### 👎 悪い例
```mcfunction
kill @e[ ]
kill @e[type=!minecraft:player]
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
