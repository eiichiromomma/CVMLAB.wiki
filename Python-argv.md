# ([[Python]]) argv
コマンドライン引数の利用

## 必要なimport
    import sys
とする。

    sys.argv[index]

で利用できる。

## argcのようなもの
Cではargcが引数の個数として与えられるが、Pythonの設計理念とは合わないらしい。

    len(sys.argv)

で代用する。
