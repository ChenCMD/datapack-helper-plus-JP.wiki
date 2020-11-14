# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

blockstateの角括弧内に空白を入れる。

- (object) Root.
    - `inside`: (数値) 括弧内の空白の数。
    - `zeroValue`: (数値) 任意。括弧内のblockstateが空(`[]`)である場合の空白の数。指定されていない場合は`inside`と同じ数値を使用します。
    - `oneValue`: (数値) 任意。blockstateの値が1つのみの場合の括弧内の空白の数。指定されていない場合は`inside`と同じ数値を使用します。

# 例

## Default

```json
{
    "blockStateBracketSpacing": { "inside": 0 }
}
```

### 👍 良い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true ]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true ]
```

## Spacious

```json
{
    "blockStateBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 良い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true ]
```

### 👎 悪い例
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[ ]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true ]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true]
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
