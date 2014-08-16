# ([[Ruby]]) Chasen
Rubyから形態素解析Chasenを使う

## ruby-chasenの使い方
必要な宣言

    require "chasen"

getoptで出力のフォーマットを決める。

    Chasen.getopt("-F%m\t%H\n")

sparseで出力。文字列を返す。

    outstr=Chasen.sparse(srcstr)
