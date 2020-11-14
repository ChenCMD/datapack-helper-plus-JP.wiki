# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

byte型タグの接尾辞を指定します。

- (`"b"`)
- (`"B"`)

# 例

## Default

```json
{
    "nbtByteSuffix": "b"
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1B}
```

## B

```json
{
    "nbtByteSuffix": "B"
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1B}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
