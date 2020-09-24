# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

ワークスペース内に存在していないtagに対して警告を表示する。

- (`true`)

# 例

## Default

```json
{
    "strictTagCheck": null
}
```

## 無効化

```json
{
    "strictTagCheck": ["warning", true]
}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
