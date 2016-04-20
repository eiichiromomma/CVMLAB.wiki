# [[Vim]]

作業メモ

## 環境構築手順

本体はbrewとaptで適当に入れる

### 1. NeoBundle
[配布サイト](https://github.com/Shougo/neobundle.vim)を参考に作業する (もうディスコンで[Dein](https://github.com/Shougo/dein.vim)に移るらしい)

```
$ curl https://raw.githubusercontent.com/Shougo/neobundle.vim/master/bin/install.sh > install.sh
$ sh ./install.sh
```

画面に''NeoBundle Scripts----から''End NeoBundle Scripts----で終わるスクリプトが表示されるので，自分の$HOME/.vimrcに貼り付ける。

```
$ vim
```
でVimを起動すると，上記のスクリプトにAdd or remove your Bundles hereと書かれた箇所のプラグインをインストールするか聞いてくるのでYとして，暫く待ってるとインストールが完了。

### 2. 各種設定

「おすすめ vimrc」とかでググると沢山でてくる。[脱初心者を目指すVimmerにオススメしたいVimプラグインや.vimrcの設定](http://qiita.com/jnchito/items/5141b3b01bced9f7f48f)の下の方のを利用。これを.vimrcの''End NeoBundle Scripts以降に貼り付けて，有効にしたい設定のコメントを外す。

### 3. jedi-vim

C/C++ならC-n, C-pの補完機能で十分なのだがPythonだとイマイチなので[jedi-vim](https://github.com/davidhalter/jedi-vim)を入れておく。
.vimrcのAdd or remove your Bundles hereのところに

```
NeoBundle 'davidhalter/jedi-vim'
```

を追記してvimを起動するとインストールするか聞いてくるのでY。一旦終了して

```
$ cd ~/.vim/bundle/jedi-vim
$ git submodule update --init
```

で完了。PythonについてもC-n, C-pでimportしたパッケージの補完もしてくれるようになる。

#### anacondaとの問題(Mac OS X)

anacondaを参照させたい場合，anacondaが優先される状態でbrewのMacVimを入れると回避できるがその前に
```bash
conda install python=2.7.10
```
をしておかないと2.7.11のバグで"Symbol not found: __PyCodecInfo_GetIncrementalDecoder"が出る。

