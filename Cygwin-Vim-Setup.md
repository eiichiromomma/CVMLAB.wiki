# ([[Cygwin]]) [[Vim]] Setup

諸事情でちゃんとした[[Vim]]が入ってない場合にソースからビルドする方法。

## 環境

* 最低限のビルド環境
* mercurial
* 後々考えるとcurlかwgetは欲しい

## 手順

1. ソースの入手
```Bash
hg clone https://vim.googlecode.com/hg/ vim
```
または
```Bash
git clone https://github.com/vim/vim.git
```

2. configureしてmake。そのままだと/usr/localにインストールされるので，パーミッションの問題がある場合は--prefix=$HOME/とでもすれば$HOME/binにvimが入る(雑)
```Bash
./configure --enable-multibyte  --enable-pythoninterp=yes --enable-cscope
make -j4
make install
```
3. あとは[[Vim]]あたりを参考に設定
