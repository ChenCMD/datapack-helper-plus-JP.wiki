アクセス修飾子は、特定のファイルのセットで特定のリソースの使用を制限できます。
これらは、 [IMP-Doc] (IMP-Doc) コメント内のAnnotationとして配置する必要があります。

**これらのアクセス修飾子はすべて、補完と診断を提供するためにDHPによってのみ使用されます。**
プロジェクトが大きく、補完リストに何百もの項目が表示されないようにするには、この機能を使用します。
これらの修飾子は、ゲーム内の動作には影響**しません。** 実際には、どこでも"Private"なリソースを実行できます。

- [`@within`](#within)
  - [Syntax](#syntax)
    - [File Type](#file-type)
    - [名前空間IDパターン](#namespaced-id-pattern)
  - [Examples](#examples)
- [`@private`](#private)
  - [Syntax](#syntax-1)
  - [Examples](#examples-1)
- [`@internal`](#internal)
  - [Syntax](#syntax-2)
  - [Examples](#examples-2)
- [`@public` and `@api`](#public-and-api)
  - [Syntax](#syntax-3)
  - [Examples](#examples-3)
- [Default Visibility Config](#default-visibility-config)
- [Strict Check Configs](#strict-check-configs)

# `@within`

このリソースの可視性を、名前空間IDパターンに一致する特定のファイルに制限します。

## シンタックス
- `within <id: 名前空間IDパターン>`
- `within * <id: 名前空間IDパターン>`
- `within <type: file type> <id: 名前空間IDパターン>`

### ファイルの種類

ファイルタイプの完全なリストについては、[このページ](Cache-Type#file-types) を参照してください。

指定されたタイプのファイルのみリソースにアクセスできるネームスペースIDに一致します。

`*`を指定する、またはファイルの種類を指定しない場合は、パターンに一致する全てのファイルのリソースにアクセスします。

### 名前空間IDパターン

名前空間IDパターンは、名前空間IDに良く似ています。違いは、下記の特定のワイルドカードを使用できることです。

- `?`: 一致する任意の文字を表します。 `[a-z0-9_\-\.]`.
- `*`: 一致する任意の1つ以上の文字を表します。 `[a-z0-9_\-\.]`.
- `**`: 一致する任意の数(0を含む)の文字を表します (`:`と`/`を含む).

名前空間IDパターンのいくつかの例:

- `spgoding:foo`: `spgoding:foo`と一致
- `spgoding:ba?`: `spgoding:bar`と`spgoding:baz`に一致。ただし`spgoding:foo`とは一致しない。
- `spgoding:*/qux`: `spgoding:foo/qux`と`spgoding:bar/qux`に一致。ただし`spgoding:abc`または`spgoding:qux`とは一致しない。
- `spgoding:**/foo`: `spgoding:foo`と`spgoding:bar/foo`と`spgoding:bar/qux/foo`に一致。
- `spgoding:**`: `spgoding`以下の全てのファイルに一致。
- `**`: ありとあらゆるものに一致。

## 例

```mcfunction
#> spgoding:foo
# このfunctionは、`example`名前空間の下の任意のファイルからアクセスできます。
# @within example:**

#> spgoding:foo
# このfunctionは、`example`名前空間の下の任意のファイルからアクセスできます。
# @within * example:**

#> spgoding:foo
# This function can only be accessed from functions under the `example` namespace.
# このfunctionは、`example`名前空間の下の関数からのみアクセスできます。
# @within function example:**

#> spgoding:foo
# この関数には、`example`名前空間のfunctionsタグとfunctionタグの両方からアクセスできます。
# @within
#   function example:**
#   tag/function example:**
```

# `@private`

このリソースの可視性を現在のファイルに制限します。

## Syntax

- `@private`

## 例

```mcfunction
#>
# このオブジェクトは現在のファイルからのみアクセスが可能です。
# @private
scoreboard objectives add foo dummy

#>
# @privateの効果は@withinで実装することも可能です:
# @within <The ID of the current function file>
```

# `@internal`

このリソースの可視性を、現在のファイルと同じ名前空間と既定の名前空間 (`minecraft`) に制限します。

## Syntax

- `@internal`

## 例

```mcfunction
#> spgoding:foo
# この関数は、`spgoding`名前空間と`minecraft`名前空間の下にある任意のファイルからアクセスできます。
# @internal

#> spgoding:foo
# @internalの効果は@withinで実装することも可能です:
# @within
#   spgoding:**
#   minecraft:**
```

# `@public` and `@api`

このリソースの可視性に制限はありません。

## Syntax

- `@public`
- `@api`

## 例

```mcfunction
#> spgoding:foo
# このfunctionはどこからでもアクセス可能です
# @public

#> spgoding:foo
# @publicの効果は@withinで実装することも可能です:
# @within **
```

# デフォルトの可視性に制限はありません。

構成内のリソースのデフォルト表示を変更できます。詳しくは[`datapack.env.defaultVisibility`](Env-Options#defaultvisibility)を参照のこと。

# 厳密なチェック構成

複数の厳密な検査構成を有効にして、未定義リソースの診断を表示できます。
詳細については、[Lint Rules](Lint-Rules)を参照のこと。
