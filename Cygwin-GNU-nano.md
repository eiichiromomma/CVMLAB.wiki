# ([[Cygwin]]) GNU nano

* [配布元](https://www.nano-editor.org)

## ダウンロード・展開

[ここ](https://www.nano-editor.org/download.php)からソースファイル(nano-2.x.x.tar.gz)をダウンロードする。ブラウザによっては.tar.gzではなく.tar.tarで保存されるが特に名前を変える必要はない。ここではz:\に保存したとする。

tarコマンドで展開する。

```bash
cd /cygdrive/z/
tar xvzf nano-2.x.x.tar.gz
cd nano-2.x.x
```

で展開してソースのディレクトリに移動しておく。

## ビルド・インストール

UTF8を有効にするのとインストール先を自分のホームディレクトリにする。

```bash
./configure --enable-utf8 --prefix=$HOME
make -j4
make install
make clean
```

でホームディレクトリにbinとshareが掘られる。

PATHを$HOME/binに通し，MANPATHに$HOME/share/manを加える。
初期設定ファイル.nanorcも用意する。

```bash
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
echo 'export MANPATH=$HOME/share/man:$MANPATH' >> ~/.bashrc
source ~/.bashrc
cp ~/share/nano/nanorc.nanorc ~/.nanorc
```

json.nanorcでエラーが出るので削除

```bash
rm ~/share/nano/json.nanorc
```

各言語のシンタックスを読み込ませる。

```bash
echo 'include "~/share/nano/*.nanorc"' >> ~/.nanorc
```

以上で設定完了。

## 使い方

普通のエディタとして使えば良い。下にショートカット一覧があり「^」はCtrlキーの意味で，例えば「^G」だとCtrlキーを押しながらgキーを押すことを意味する。

test.cを作りたいときは

```bash
nano test.c
```

で良い。以下はショートカットの説明。

| ショートカット | 表示 |機能 |
| --- | --- | --- |
| ^G | ヘルプ | ヘルプを表示 |
|^O| Write Out| 保存。次にファイル名を聞いてくるので編集してEnter|
|^W| 移動| 検索して移動。検索ワードの入力になるので編集してEnter。続けて検索するときはまた^WでEnterすれば良い。|
|^K| 切り取り| 行の切り取り。^Uで貼り付け|
|^J| 両端揃え| 不明|
|^C| 位置| カーソル位置の情報を表示| 
|^X| 終了| nanoを終了。編集して未保存の場合には^Oと同じ状態になる|
|^R| 読み込み| ファイルを開く|
|^\ |置換| 文字列の置換処理|
|^U| Uncut Text| 貼り付け|
|^T| スペル確認| あればスペルチェッカが動く|
|^_| 行を指定| 指定位置(行)へ移動|

ちなみにヘルプで出てくる「M-6」のように表示されるMキーはメタキー(ここではESCがデフォルト)で，「ESCを押しながら6」の意味。

## もう少し使いやすくしたい

```bash
man nanorc
```

で色々と機能がある。

```bash
nano ~/.nanorc
```

で.nanorcを編集できるので，最後に

```
set autoindent
set tabsize 4
set tabstospaces
```
あたりを加えておくと使い易い。上から自動インデント，タブ幅4文字，タブ文字はスペースに置換。である。


