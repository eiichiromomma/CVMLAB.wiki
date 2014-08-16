# ([[Ruby]]) nkf
rubyから文字コード変換ツールのnkfを使う。

## nkfの使い方
必要な宣言

    require "nkf"
使い方

    出力文字列=NKF.nkf("nkfのオプション",入力文字列)
例)

    outstr=NKF.nkf("-xm0 -e -d")
