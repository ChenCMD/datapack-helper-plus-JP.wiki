# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

チーム名に一貫した命名規則を適用します。

- (`"camelCase"`)
- (`"PascalCase"`)
- (`"snake_case"`)
- (`"SCREAMING_SNAKE_CASE"`)
- (`"kebab-case"`)

# 例

## Default

```json
{
    "nameOfTeams": null
}
```

### 👍 良い例
```mcfunction
team add testObjective
team add TestObjective
team add test_objective
team add TEST_OBJECTIVE
team add test-objective
```

## Snake Case

```json
{
    "nameOfTeams": ["warning", "snake_case"]
}
```

### 👍 良い例
```mcfunction
team add test_objective
```

### 👎 悪い例
```mcfunction
team add testObjective
team add TestObjective
team add TEST_OBJECTIVE
team add test-objective
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
