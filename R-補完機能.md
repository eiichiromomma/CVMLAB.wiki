# ([[R]]) 補完機能
R ConsoleでESSのエディタ並に便利な機能

## rcompgen
補完機能があるらしいが使い方がイマイチ不明

## 2.5.xから(？)の機能
R Consoleで例えば

    libr[TAB]

とすると

    library

のように関数名が補完される。

ここで[TAB]を2度押すと

    library              library.dynam        library.dynam.unload

のように候補が表示される。libraryを使いたいので

    library(

として[TAB]を2度押すと

    package=        help=           pos=            lib.loc=        character.only= 
    logical.return= warn.conflicts= keep.source=    verbose=        version=

と、引数の候補が表示される。

    library(pa

で[TAB]を押すと

    library(package=
となって入力が楽になる。

