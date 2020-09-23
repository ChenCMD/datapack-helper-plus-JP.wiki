# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

🔧 **Fixable**: これは、校閲機能によって使用される校閲ルールです。

現在のデータパック、またはバニラのデータパックに存在しないentity(コンフィグから`env.dependsOnVanilla`を`true`にしている場合)に対して警告を表示します。

- (`true`)

# 例

## Default

```json
{
    "strictEntityTypeTagCheck": null
}
```

## True

```json
{
    "strictEntityTypeTagCheck": ["warning", true]
}
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
