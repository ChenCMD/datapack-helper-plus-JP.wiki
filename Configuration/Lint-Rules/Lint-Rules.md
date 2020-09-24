`mcfunction`ファイルのためのたくさんのルールがDHPによって提供されています。
これらは設定セクションの`datapack.lint.*`以下に配置されます。

# 🎨 校閲ルール

これらのルールは、一貫性を保つためにfunctionをフォーマットするときに使用されます。

- 🎨 [`blockStateBracketSpacing`](blockStateBracketSpacing) ⚠️
- 🎨 [`blockStateCommaSpacing`](blockStateCommaSpacing) ⚠️
- 🎨 [`blockStateEqualSpacing`](blockStateEqualSpacing) ⚠️
- 🎨 [`blockStateTrailingComma`](blockStateTrailingComma) ⚠️
- 🎨 [`eol`](eol) ⚠️
- 🎨 [`nbtArrayBracketSpacing`](nbtArrayBracketSpacing) ⚠️
- 🎨 [`nbtArrayCommaSpacing`](nbtArrayCommaSpacing) ⚠️
- 🎨 [`nbtArraySemicolonSpacing`](nbtArraySemicolonSpacing) ⚠️
- 🎨 [`nbtArrayTrailingComma`](nbtArrayTrailingComma) ⚠️
- 🎨 [`nbtByteSuffix`](nbtByteSuffix) ⚠️
- 🎨 [`nbtCompoundBracketSpacing`](nbtCompoundBracketSpacing) ⚠️
- 🎨 [`nbtCompoundColonSpacing`](nbtCompoundColonSpacing) ⚠️
- 🎨 [`nbtCompoundCommaSpacing`](nbtCompoundCommaSpacing) ⚠️
- 🎨 [`nbtCompoundTrailingComma`](nbtCompoundTrailingComma) ⚠️
- 🎨 [`nbtDoubleOmitSuffix`](nbtDoubleOmitSuffix) ⚠️
- 🎨 [`nbtDoubleSuffix`](nbtDoubleSuffix) ⚠️
- 🎨 [`nbtFloatSuffix`](nbtFloatSuffix) ⚠️
- 🎨 [`nbtListBracketSpacing`](nbtListBracketSpacing) ⚠️
- 🎨 [`nbtListCommaSpacing`](nbtListCommaSpacing) ⚠️
- 🎨 [`nbtListTrailingComma`](nbtListTrailingComma) ⚠️
- 🎨 [`nbtLongSuffix`](nbtLongSuffix) ⚠️
- 🎨 [`nbtShortSuffix`](nbtShortSuffix) ⚠️
- 🎨 [`selectorBracketSpacing`](selectorBracketSpacing) ⚠️
- 🎨 [`selectorCommaSpacing`](selectorCommaSpacing) ⚠️
- 🎨 [`selectorEqualSpacing`](selectorEqualSpacing) ⚠️
- 🎨 [`selectorTrailingComma`](selectorTrailingComma) ⚠️
- 🎨 [`timeOmitTickUnit`](timeOmitTickUnit) ⚠️

# ⚠️ 診断ルール

これらのルールは診断の処理に使用されています。いくつかの違反はコードアクションによって自動的に修正することが可能です。
診断ルールのすべての設定は、最初の要素が重大度を表し、2番目の要素が値を表す配列に入れる必要があります。

```json
{
    "datapack.lint.<Name Of The Diagnostic Rule>": ["<Severity>", <Value>]
}
```

重大度は、次のいずれかの値になります:

- `hint`: VSCodeでは灰色の波線として表示されます。
- `information`: VSCodeでは青色の波線として表示されます。
- `warning`: VSCodeでは黄色の波線として表示されます。
- `error`: VSCodeでは赤色の波線として表示されます。

ルールに`null`を適用することで、無効化することも可能です。

```json
{
    "datapack.lint.<Name Of The Diagnostic Rule>": null
}
```

- ⚠️ [`blockStateSortKeys`](blockStateSortKeys) 🛠️
- ⚠️ [`idOmitDefaultNamespace`](idOmitDefaultNamespace) 🛠️
- ⚠️ [`nameOfNbtCompoundTagKeys`](nameOfNbtCompoundTagKeys)
- ⚠️ [`nameOfObjectives`](nameOfObjectives)
- ⚠️ [`nameOfTags`](nameOfTags)
- ⚠️ [`nameOfTeams`](nameOfTeams)
- ⚠️ [`nbtArrayLengthCheck`](nbtArrayLengthCheck)
- ⚠️ [`nbtBoolean`](nbtBoolean) 🛠️
- ⚠️ [`nbtCompoundKeyQuote`](nbtCompoundKeyQuote) 🛠️
- ⚠️ [`nbtCompoundKeyQuoteType`](nbtCompoundKeyQuoteType) 🛠️
- ⚠️ [`nbtCompoundSortKeys`](nbtCompoundSortKeys) 🛠️
- ⚠️ [`nbtListLengthCheck`](nbtListLengthCheck)
- ⚠️ [`nbtPathQuote`](nbtPathQuote) 🛠️
- ⚠️ [`nbtPathQuoteType`](nbtPathQuoteType) 🛠️
- ⚠️ [`nbtStringQuote`](nbtStringQuote) 🛠️
- ⚠️ [`nbtStringQuoteType`](nbtStringQuoteType) 🛠️
- ⚠️ [`nbtTypeCheck`](nbtTypeCheck) 🛠️
- ⚠️ [`selectorKeyQuote`](selectorKeyQuote) 🛠️
- ⚠️ [`selectorKeyQuoteType`](selectorKeyQuoteType) 🛠️
- ⚠️ [`selectorSortKeys`](selectorSortKeys) 🛠️
- ⚠️ [`strictAdvancementCheck`](strictAdvancementCheck) 🛠️
- ⚠️ [`strictAttributeCheck`](strictAttributeCheck)
- ⚠️ [`strictBlockCheck`](strictBlockCheck)
- ⚠️ [`strictBlockTagCheck`](strictBlockTagCheck) 🛠️
- ⚠️ [`strictBossbarCheck`](strictBossbarCheck)
- ⚠️ [`strictDimensionTypeCheck`](strictDimensionTypeCheck)
- ⚠️ [`strictEnchantmentCheck`](strictEnchantmentCheck)
- ⚠️ [`strictEntityTypeCheck`](strictEntityTypeCheck)
- ⚠️ [`strictEntityTypeTagCheck`](strictEntityTypeTagCheck) 🛠️
- ⚠️ [`strictFluidCheck`](strictFluidCheck)
- ⚠️ [`strictFluidTagCheck`](strictFluidTagCheck) 🛠️
- ⚠️ [`strictFunctionCheck`](strictFunctionCheck) 🛠️
- ⚠️ [`strictFunctionTagCheck`](strictFunctionTagCheck) 🛠️
- ⚠️ [`strictItemCheck`](strictItemCheck)
- ⚠️ [`strictItemTagCheck`](strictItemTagCheck) 🛠️
- ⚠️ [`strictLootTableCheck`](strictLootTableCheck) 🛠️
- ⚠️ [`strictMobEffectCheck`](strictMobEffectCheck)
- ⚠️ [`strictMotiveCheck`](strictMotiveCheck)
- ⚠️ [`strictObjectiveCheck`](strictObjectiveCheck)
- ⚠️ [`strictParticleTypeCheck`](strictParticleTypeCheck)
- ⚠️ [`strictPotionCheck`](strictPotionCheck)
- ⚠️ [`strictPredicateCheck`](strictPredicateCheck) 🛠️
- ⚠️ [`strictRecipeCheck`](strictRecipeCheck) 🛠️
- ⚠️ [`strictSoundEventCheck`](strictSoundEventCheck)
- ⚠️ [`strictStorageCheck`](strictStorageCheck)
- ⚠️ [`strictTagCheck`](strictTagCheck)
- ⚠️ [`strictTeamCheck`](strictTeamCheck)
- ⚠️ [`stringQuote`](stringQuote) 🛠️
- ⚠️ [`stringQuoteType`](stringQuoteType) 🛠️
