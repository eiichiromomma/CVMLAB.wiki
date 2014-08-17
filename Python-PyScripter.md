# ([[Python]]) PyScripter
使い易い開発環境のPyScripterについて

## インストール
### 配布元
[pyscripter -      Project Hosting on Google Code](http://code.google.com/p/pyscripter/) 最新はこっち。

下の日本語化も不要。

### Rpyc
内蔵のPythonエンジンを使っていると、スクリプトを暴走させた時にPyScripter自体も道連れにされるので、[Remote Interpreter and Debugger ](http://code.google.com/p/pyscripter/wiki/RemoteEngines)の使用が推奨されている。

[RpyC](http://rpyc.wikidot.com/)が楽だが、最新版のRpyC3.xでは動かないので[Downloads -     pyscripter -    Project Hosting on Google Code](http://code.google.com/p/pyscripter/downloads/list)で配布されているRpyC2.6を使っているPythonのバージョンに合った物(2.x or 3.x)を選んでインストールしておく。
その後PyScripterの[実行]-[Pythonエンジン]-[リモート]を選択しておく。

### 旧配布元
[MMM-Experts - Downloads ](http://mmm-experts.com/Downloads.aspx?ProductId=4)から拾ってきてインストール。

### オプション
"Edit with PyScripter" File Explorer context menuをチェックしておくと、フォルダでファイルを右クリックした時のメニューにPyScripterの編集が加わる。
### アップデート
Finishボタンを押すとPyScripterが起動する。

最初にアップデートするか聞いてくるのでYesを選択。その場でダウンロードされて必要なファイルが展開される。

### アップデートと日本語化
[PyScripterの日本語化 ](http://tokibito.orz.hm/projects/3/)が配布元。「PyScripter_pache_jp_???.exe」を拾ってきて上で入手したアップデート版のPyScripterと共にPyScripterのインストール先へ置く。

C:\Program Files\PyScripterがデフォルトのインストール先。

そしてPyScripter_pache_jp_???.exeを実行すると日本語化が完了。


## コマンドラインへの引数
「実行」-「コマンドラインパラメータ」を使う。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/PyScripter_cv01.png)

与えるパラメータを記述して、チェックを入れる。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/PyScripter_cv02.png)

## 参考ページ
* [Python開発統合環境の決定版！ ](http://python.matrix.jp/apps/pyscripter.html)
