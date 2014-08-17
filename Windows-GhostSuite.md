# ([[Windows]]) Ghost Suite

# 復旧時に頻発したエラー

## エラーメッセージ
    Error Number: (651)
    Message: Unable to locate next span.
    Operation aborted at user request.

## 解決策
M/B上のLANで割り込みの衝突が起きると発生するらしい。
Ghostのコマンドラインオプションに

    -fni

を追加すると良い。
