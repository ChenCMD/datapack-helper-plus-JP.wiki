# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

ワークスペース内に存在していないteamに対して警告を表示する。

- (`true`)

# 例

## Default

```json
{
    "strictTeamCheck": null
}
```

## 無効化

```json
{
    "strictTeamCheck": ["warning", true]
}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
