# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBTのCompound内の最後のキーと値のペアの後に末尾のコンマを置くかどうか。

- (boolean)

# 例

## Default

```json
{
    "nbtCompoundTrailingComma": false
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b,}
```

## True

```json
{
    "nbtCompoundTrailingComma": true
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b,}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
