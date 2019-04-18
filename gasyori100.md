# [[gasyori100]] [画像処理100本ノック](https://github.com/yoyoyo-yo/Gasyori100knock)の準備

コマンドラインでの作業が求められるのでAnaconda Navigatorから使う方法

## 仮想環境の作成

NavigatorのEnvironmentsからCreate

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-01.PNG)

Nameはgasyori100、Pythonは3.6

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-02.PNG)

100本ノックのサイトの「Clone or download」からDownload ZIPを選ぶと、サイト内のファイルが丸ごとダウンロードできる。ファイルをダウンロードしたら自分のドキュメントフォルダにフォルダごと展開する(ここではc:\\Users\\eiichiromomma\\Documents)

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-03.PNG)

## パッケージのインストール

Navigatorの作成した環境gasyori100から「Open Terminal」を選択。黒い画面(コマンドプロンプト)が起動する。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-04.PNG)

展開したフォルダに移動

```bash
cd Documents\Gasyori100knock-master
```
![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-05.PNG)

pipコマンドで必要なパッケージをインストール

```bash
pip install -r requirements.txt
```

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-06.PNG)

完了したらプロンプトのウィンドウは閉じて、Navigatorに戻る。Jupyter Notebookを使いたいので、notebookとjupyter_contrib_nbextensionsをインストールする。後者はMarkdown(.md)ファイルの表示に使う。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-09.PNG)

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-09-2.PNG)

## README.mdの表示

Navigatorのgasyori100から「Open with Jupyter Notebook」を選ぶとブラウザが起動する。
![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-10.PNG)

Notebook上でDocuments\Gasyori100knock-masterに移動し、Nbextensionsタブを選択すると、拡張機能の設定画面に移るので、「Live Markdown Preview」にチェックを入れる。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-11.PNG)
![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-11-2.PNG)

まずは100本ノックのルートにあるREADME.mdをNotebook内に読み込んでみる。Python3のNotebookを作成する。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-12.PNG)

セルに
```Python
from IPython.display import display, Markdown

with open('README.md', 'r', encoding='utf-8_sig') as fh:
    content = fh.read()

display(Markdown(content))
```
と入れてShift+Enter。するとMarkdownが表示できる。
![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/IP100-13.PNG)
