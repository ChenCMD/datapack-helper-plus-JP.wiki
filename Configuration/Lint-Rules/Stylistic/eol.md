# ルールの詳細

🎨 **Stylistic**: これは、フォーマッティングで使用されるスタイル規則です。

`mcfunction`ファイルの行末文字 (EOL) を指定。

- (`"auto"`):プラットフォーム固有のEOL文字を使用。
- (`"CRLF"`): `\r\n`をEOLとして使用。
- (`"LF"`): `\n`をEOLとして使用。

# 例

## Default

```json
{
    "eol": "auto"
}
```

## CRLF

```json
{
    "eol": "CRLF"
}
```

## LF

```json
{
    "eol": "LF"
}
```

# History

このルールはDHP [2.0.0](Release-Notes-2.0.0)で実装されました。
