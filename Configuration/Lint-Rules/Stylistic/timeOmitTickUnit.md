# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

Whether or not to omit the tick units of time arguments.
可能であれば、tickの単位を省略するかどうか。

- (boolean)

# 例

## Default

```json
{
    "timeOmitTickUnit": false
}
```

### 👍 良い例
```mcfunction
schedule function spgoding:test 1t
```

### 👎 悪い例
```mcfunction
schedule function spgoding:test 1
```

## True

```json
{
    "timeOmitTickUnit": true
}
```

### 👍 良い例
```mcfunction
schedule function spgoding:test 1
```

### 👎 悪い例
```mcfunction
schedule function spgoding:test 1t
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
