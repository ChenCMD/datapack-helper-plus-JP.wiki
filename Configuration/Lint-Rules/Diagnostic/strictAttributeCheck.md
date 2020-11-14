# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

不明なattributeに対して警告します。

- (`"always"`): 不明なIDに対して警告します。
- (`"only-default-namespace"`):デフォルトのネームスペース(`minecraft`)以下の不明なIDに対してのみ警告します。

# 例

## Default

```json
{
    "strictAttributeCheck": ["error", "only-default-namespace"]
}
```

## 無効化

```json
{
    "strictAttributeCheck": null
}
```

# History

This rule was introduced in DHP [2.0.1](Release-Notes-2.0.0).
