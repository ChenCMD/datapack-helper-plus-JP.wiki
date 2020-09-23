# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

レジストリ内に存在していないscoreboard objectに対して警告を表示する。

- (`true`)

# 例

## Default

```json
{
    "strictObjectiveCheck": null
}
```

## 無効化

```json
{
    "strictObjectiveCheck": ["warning", true]
}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
