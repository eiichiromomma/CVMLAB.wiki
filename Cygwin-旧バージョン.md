# ([[Cygwin]]) 旧バージョン

相当昔のバージョン環境を使う方法

## 手順

1. [本家](https://www.cygwin.com/)からインストーラを持ってくる
2. インストール時に[Cygwin Timemachine](http://www.fruitbat.org/Cygwin/)を使ってパッケージを持ってくる

## インストール時の注意点

* 32bitか64bitかは使ってるOSに合わせる
* セットアップの起動時に-Xオプションを付けて署名のチェックをパスする
```
setup-x86_64.exe -X
```
* パッケージ配布のサイト一覧でCygwin Timemachineの[バージョン一覧](ftp://www.fruitbat.org/pub/cygwin/circa/64bit/index.html) (32bitは[こっち](ftp://www.fruitbat.org/pub/cygwin/circa/index.html) )から欲しいバージョンのftpサイトのURLをコピーしてAddする

* もっと横着をすると -sでサイト、-Pでパッケージの指定が出来る
```
setup-x86_64.exe -X -s 上で選んだURL -P パッケージのカンマ区切り一覧
```

パッケージの一覧はcygcheck -cで掃き出した者をawkとsedで加工すれば良い。
