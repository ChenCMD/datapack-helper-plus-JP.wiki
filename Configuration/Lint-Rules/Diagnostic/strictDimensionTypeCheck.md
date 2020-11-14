# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

レジストリ内に存在していないdimensionに対して警告を表示します。

- (`"always"`): 不明なIDに対して警告します。
- (`"only-default-namespace"`):デフォルトのネームスペース(`minecraft`)以下の不明なIDに対してのみ警告します。

# 例

## Default

```json
{
    "strictDimensionTypeCheck": ["error", "only-default-namespace"]
}
```

## 無効化

```json
{
    "strictDimensionTypeCheck": null
}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
