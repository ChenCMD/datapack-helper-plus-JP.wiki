# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

long型NBTの接尾辞を指定します。

- (`"l"`)
- (`"L"`)

# 例

## Default

```json
{
    "nbtLongSuffix": "L"
}
```

### 👍 良い例
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1L}
```

### 👎 悪い例
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1l}
```

## l

```json
{
    "nbtLongSuffix": "l"
}
```

### 👍 良い例
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1l}
```

### 👎 悪い例
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1L}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
