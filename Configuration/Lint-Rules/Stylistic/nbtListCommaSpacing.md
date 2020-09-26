# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBTリストのコンマの前後に空白を入れる。設定に関係なく、配列が空の場合は、コンマの後のスペースは常に削除されます。

- (object) Root.
    - `before`: (数値) コンマの前の空白の数。
    - `after`: (数値) コンマの後の空白の数。

# 例

## Default

```json
{
    "nbtListCommaSpacing": { "before": 0, "after": 1 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d,0.0d,0.0d]}
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d ,0.0d ,0.0d]}
```

## Dense

```json
{
    "nbtListCommaSpacing": { "before": 0, "after": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d,0.0d,0.0d]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d ,0.0d ,0.0d]}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
