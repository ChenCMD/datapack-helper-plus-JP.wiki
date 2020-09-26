# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBTのCompoundのコンマの前後に空白を入れる。設定に関係なく、末尾のコンマの後の空白は常に削除されます。

- (object) Root.
    - `before`: (数値) コンマの前の空白の数。
    - `after`: (数値) コンマの後の空白の数。

# 例

## Default

```json
{
    "nbtCompoundCommaSpacing": { "before": 0, "after": 1 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b,Marker: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b ,Marker: 1b}
```

## Dense

```json
{
    "nbtCompoundCommaSpacing": { "before": 0, "after": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b,Marker: 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b ,Marker: 1b}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
