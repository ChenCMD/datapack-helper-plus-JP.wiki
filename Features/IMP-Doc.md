IMP-Docは特殊なタイプのコメントで、mcfunctionの可読性を高め、データパックの記述を用意にします。

- [基礎](#基礎)
- [DHPの実装](#DHPの実装)
    - [Annotations](#annotations)
    - [コマンドのためのIMP-Doc](#コマンドのためのIMP-Doc)
- [参考文献](#[参考文献)
- [参照](#参照)
- [History](#history)

# 基礎

DHPが提供するIMP-Docサポートは、 [Interoperable Module Protocol Documentation Format](https://github.com/Arcensoth/imp-spec/blob/master/docs/imp_doc.md)を基づいています。
この機能は[Arcensoth](https://github.com/Arcensoth)氏よって提案されました。まずは仕様を確認してください。

次に、DHPでIMP-Docを使用する際に知っておくべきことを説明します

# DHPの実装

IMP-Docの説明の中で、MarkDownシンタックスを使用することが可能です。

## Annotation

IMP-Doc内のほとんどのAnnotationは、DHPではまだ特別な意味を持ってません。徐々にこれらのサポートを提供していく予定です。

既に特別な意味を持つのは、`@api`, `@public`, `@within`です。DHP内のリソースのアクセスを変更するために使用されます。詳細は、[Access Modifier](Access-Modifier)を参照してください。

IMP-Docによって提案されるAnottationのいくつかにはパラメーターが必要です。
例えばfunctionの全てのスコア入力をリスト化する`@input score <name> <objective> [description]`
DHPの実装では、Annotationの異なるパラメーターを分離するには、任意の数のスペースが必要です。
そしてインデント(2つ以上のスペース)を入れることで改行することも可能です。

たとえば、次のコメントはすべて問題なく動作し、DHPにおいてはどれも同じ意味となります。

```mcfunction
#> example:foo
# @input score $bar mypack.baz 1つ目のスコアの説明文
# @input score $bar mypack.qux 2つ目のスコアの説明文

#> example:foo
# @input
#   score $bar mypack.baz 1つ目のスコアの説明文
#   score $bar mypack.qux 2つ目のスコアの説明文

#> example:foo
# @input
#   score $bar mypack.baz
#       1つ目のスコアの説明文
#   score $bar mypack.qux
#       2つ目のスコアの説明文

#> example:foo
# @input score $bar
#   mypack.baz
#       1つ目のスコアの説明文
#   mypack.qux
#       2つ目のスコアの説明文

#> example:foo
# @input
#   score
#       $bar
#           mypack.baz
#               1つ目のスコアの説明文
#           mypack.qux
#               2つ目のスコアの説明文
```

## コマンドのためのIMP-Doc

ファイル全体を記述するために、mcfunctionの最初の行にIMP-Docを書くだけでなく、
特定のコマンドの前にIMP-Docを置き、そのコマンドで定義/宣言されたリソースを記述する必要があります。
重要な違いはコメントの最初の行の`#>`文字の後にfunction IDを記述しないことです。
例として:

```mcfunction
#>
# A bossbar that is for xxx.
# - Max: 100.
# - Value: should be the amount of xxx.
# @internal
bossbar add spgoding:foo ""

#> This tag is used by xxx.
#declare tag qux
```

リソースを定義/宣言できるコマンド/コメントの一覧については、[`#declare`コメント] (`#declare`コメント) を参照してください。

IMP-Docの後のコマンドの前にインデント(2つ以上のスペース)を追加することで、単一のDocコメントを同時に複数の定義/宣言します。

例として:

```mcfunction
#> A set of teams with colors.
    team add example.red
    team add example.blue

#>
# Score holders for xxx calculation.
# @within spgoding:calc/**
    #declare score_holder a
    #declare score_holder b
    #declare score_holder c
```

# 参考文献

See [Access Modifiers](Access-Modifiers) to learn about how to use access modifier annotations to limit the
visual scope of resources.
アクセス修飾子の注釈を使用してリソースの視覚的な範囲を制限する方法については、[アクセス修飾子](アクセス修飾子) を参照してください。

#参照

- [IMP Documentation Format (IMP-Doc)](https://github.com/Arcensoth/imp-spec/blob/master/docs/imp_doc.md)

# History

| Version                                                                                | 説明              |
| -------------------------------------------------------------------------------------- | ----------------- |
| [3.0.0](Release-Notes-3.0.0) | 最初の導入        |
