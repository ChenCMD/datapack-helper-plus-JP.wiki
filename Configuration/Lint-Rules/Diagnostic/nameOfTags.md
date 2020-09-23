# ルールの詳細

⚠️ **Diagnostic**: これは、校閲機能によって使用される校閲ルールです。

タグに一貫した命名規則を適用します。

- (`"camelCase"`)
- (`"PascalCase"`)
- (`"snake_case"`)
- (`"SCREAMING_SNAKE_CASE"`)
- (`"kebab-case"`)

# 例

## Default

```json
{
    "nameOfTags": null
}
```

### 👍 良い例
```mcfunction
tag @s add testObjective
tag @s add TestObjective
tag @s add test_objective
tag @s add TEST_OBJECTIVE
tag @s add test-objective
```

## Snake Case

```json
{
    "nameOfTags": ["warning", "snake_case"]
}
```

### 👍 良い例
```mcfunction
tag @s add test_objective
```

### 👎 悪い例
```mcfunction
tag @s add testObjective
tag @s add TestObjective
tag @s add TEST_OBJECTIVE
tag @s add test-objective
```

# History

このルールはDHP [2.0.0](https://github.com/ChenCMD/datapack-helper-plus-JP-Wiki/wiki/Release-Notes-2.0.0)で実装されました。
