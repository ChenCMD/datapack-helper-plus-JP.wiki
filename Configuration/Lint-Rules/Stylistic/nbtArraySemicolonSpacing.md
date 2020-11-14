# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBT配列のセミコロンの後にスペースを強制します。設定に関係なく、配列が空の場合は、セミコロンの後のスペースは常に削除されます。

- (object) Root.
    - `after`: (数値) セミコロンの後の空白の数。

# 例

## Default

```json
{
    "nbtArraySemicolonSpacing": { "after": 1 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;0, 1, 2, 3]}
```

## Dense

```json
{
    "nbtArraySemicolonSpacing": { "after": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;0, 1, 2, 3]}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
