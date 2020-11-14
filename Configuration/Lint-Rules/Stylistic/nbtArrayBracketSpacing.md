# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBT配列の角括弧内に空白を入れる。

- (object) Root.
    - `inside`: (数値) 角括弧内の空白の数。
    - `zeroValue`: (数値) 任意。括弧内のNBTが空(`[X;]`)である場合の空白の数。指定されていない場合は`inside`と同じ数値を使用します。
    - `oneValue`: (数値) 任意。NBTの値が1つのみの場合の括弧内の空白の数。指定されていない場合は`inside`と同じ数値を使用します。

# 例

## Default

```json
{
    "nbtArrayBracketSpacing": { "inside": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; ]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3 ]}
```

## Spacious

```json
{
    "nbtArrayBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3 ]}
```

### 👎 悪い例
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; ]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
