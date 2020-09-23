# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

レジストリ内に存在していないdimensionに対して警告を表示する。

- (`"always"`): 不明なIDに対して警告する。
- (`"only-default-namespace"`):デフォルトのネームスペース(`minecraft`)以下の不明なIDに対してのみ警告する。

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

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
