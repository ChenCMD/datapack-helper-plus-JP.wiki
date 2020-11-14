# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

NBTリストの角括弧内に空白を入れる。

- (object) Root.
    - `inside`: (数値) 括弧内の空白の数。
    - `zeroValue`: (数値) 任意。括弧内のNBTリストが空(`[]`)である場合の空白の数。指定されていない場合は`inside`と同じ数値を使用します。
    - `oneValue`: (数値) 任意。括弧内のNBTリストが1つのみの場合の括弧内の空白の数。指定されていない場合は`inside`と同じ数値を使用します。

# 例

## Default

```json
{
    "nbtListBracketSpacing": { "inside": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: []}
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [ ]}
summon minecraft:armor_stand ~ ~ ~ {Pos: [ 0.0d, 0.0d, 0.0d ]}
```

## Spacious

```json
{
    "nbtListBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 良い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: []}
summon minecraft:armor_stand ~ ~ ~ {Pos: [ 0.0d, 0.0d, 0.0d ]}
```

### 👎 悪い例
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [ ]}
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
