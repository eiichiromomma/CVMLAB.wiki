# ([[Windows]]) error 2203
インストール時に発生するエラー

## メッセージ
    The installer has encounted an unexpected error installing this package. This may indicate a problem with this package. The error code is 2203.

といった内容。

## 原因
何らかの原因で環境変数TMPおよびTEMPへのアクセスに失敗している。共有フォルダにしている場合にも発生する。

## 対策
TMPおよびTEMPをローカルの適当なフォルダ(例: C:\tmp)に一時的に変更する。

