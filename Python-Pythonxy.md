# ([[Python]]) Python(x,y)の導入

Windows向けのPython(x,y)を使ったPython環境(特にIPython notebook)構築について

* [公式ページ](https://code.google.com/p/pythonxy/)
## インストール

1. 他のPythonの環境を入れている場合はアンインストールが推奨されているので注意
1. 公式ページからCurrent releaseのインストーラをダウンロード(800MB弱とデカいので注意。ConnectMVの方が若干速い)
1. インストーラを起動して"Choose Components"でPythonとOtherのチェックを網かけからチェックだけの状態に(全インストール)
1. "Choose Install Location"はProgram Files下だと色々面倒なので"C:\pythonxy"にしておく
1. Nextで進めてインストール。暫く待って完了。

## IPython notebook server

ブラウザ上でIPythonのインターフェイスが使えるようになる。スタートメニューの"Python(x,y)"から"IPython notebook server"を起動すると，コマンドプロンプトが開きサーバが起動し暫くしてデフォルトのブラウザ上にIPython Notebookが現われる。

New Notebookとするとプロセスが起動するのであとは普通のIPythonのように使える。

詳細については
[DERiVE コンピュータビジョン ブログの記事](http://derivecv.tumblr.com/post/95686651704)
が詳しい。

### 補完や関数リファレンス

ファイル名や関数名，モジュール名，スペシャルコマンド等はTabキーで補完され，ユニークな場合には全部が自動的に補完されるので覚えておくと
非常に速くコードが書ける。

関数については(を入力して数秒待つかShift+Tabで関数のリファレンス等(tooltip)が表示される。


### 主なスペシャルコマンド

コマンド | 説明
--- | ---
ls | 現在居るフォルダの中身を表示
pwd | 現在居るフォルダを表示
cd FolderName | FolderNameに移動
hist | 履歴の表示
run ファイル名 | .pyスクリプトの実行

cdコマンドのFolderNameで最初の1文字を\(円マークの場合もあり)がユーザ領域のトップフォルダ(c:\Users\UserName)，
/がシステム領域のトップフォルダ(通常c:\)を示す。

### Cell

IPython notebookではCell単位での処理・表示形式の指定が可能。上のドロップダウンメニューから
選択できる。

#### Codeの場合

IPythonの場合In[x]とOut[x]が対になっていて入出力が示される。


#### Markdownの場合

Markdown記法で入力してAlt+Enterすると清書してくれる。ダブルクリックすると編集可能

#### RAW NBConvert

(多分)変換無しでそのまま表示

#### Heading

見出し文字列

### ショートカットキー

詳細はHelp-Keyboard shortcuts参照だが，Cellを選択した状態のCommand Modeと編集のEdit Mode
がある。Command ModeにするにはESCキー。要するにviっぽい動作。

キー|動作|Mode|
---|---|---|
ESC|Command Modeへ|Edit|
j|下のCellを選択|Command|
k|上のCellを選択|Command|
dd(dを2回)|Cellを削除|Command|
z|直前の削除の取消|Command|
Enter|Cell内での改行。実行はされないので纏めて処理を書く時に使う|Edit|
Ctrl+Enter|Cell内のソースを実行して現在のCellを選択(入力待機ではない)|Edit & Command|
Shift+Enter|Cell内のソースを実行して次のCellを選択(入力待機ではない)|Edit & Command|
Alt+Enter|Cell内のソースを実行して下にCellを挿入|Edit & Command|
Tab|入力内容の補完|Edit|
Shift+Tab|Tooltipの表示|Edit|




## テスト

### 定番

```Python
print('Hello World')
```
と打ってAlt+Enterで入力。すると下に"Hello World"が表示される。
ちなみにEnterだと改行されるだけ。

priあたりでTabキーを押すと入力候補も出てくるので便利。

### OpenCVのテスト

デフォルトの起動フォルダはc:\Users\"UserName"。ひとまずそこに[lena.jpg](https://raw.githubusercontent.com/eiichiromomma/CVMLAB/master/img/lena.jpg)を置いておく。

```Python
import cv2
img = cv2.imread('lena.jpg')
cv2.imshow('Lena', img)
cv2.waitKey(0)
```
でAlt+Enterとして別ウィンドウが開いてlena.jpgが表示されれば成功。

インラインで表示したい場合は

```Python
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
import matplotlib.pyplot as plt
plt.imshow(img_rgb)
```

とすれば良い。(matplotlibのimshowはRGBでOpenCVはBGRなので変換が必要)

Python(x,y)のOpenCVのGUIはQtベースで，拡大するとMATLABのように
画素の各値が表示されて便利なので使い分けになる。

## 出力の公開

### HTML

Webサーバを持っている場合はFile-Download as-HTMLでHTML形式に変換可能。

[Pandocのサイト](http://johnmacfarlane.net/pandoc/)からWindows用インストーラをダウンロードし，
インストールした後に一回ログアウトか再起動してPATHを有効にしてから利用可能。

画像ファイルもBASE64エンコードしたものが埋め込まれるので.htmlファイル一つで公開できる。ソースは結構強烈だが気にしない。

### [IPython Notebook Viewer](http://nbviewer.ipython.org/)

Githubのアカウントさえあれば.ipynbファイルをアップロードしてそのURLを渡せば共有可能。

[こんな感じで公開できる](http://nbviewer.ipython.org/github/eiichiromomma/CVMLAB/blob/master/notebooks/HelloWorld.ipynb)
