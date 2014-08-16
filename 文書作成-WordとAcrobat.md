# ([[文書作成]]) WordとAcrobat

Acrobatで高品質なPDF出力を行なう

## Acrobat標準の問題
標準設定はWeb上での配布に最適化されているので、図を間引いた上に非可逆圧縮されてしまう。
そのため、印刷すると小さい図が潰れてしまうケースも多々見られる。

## 詳細設定
まずAcrobatメニューから環境設定を選択し、設定画面を開く。
次に「詳細設定」ボタンを選択する。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/acr10_01.png)

## 画像の変換設定
図と同じ設定にする。全部のダウンサンプルをオフにし、圧縮を可逆方式(ZIP, CCITT)にすること。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/acr10_02.png)

## 名前を付けて保存
原稿の出力用設定として分かる名前で保存しておく。
(学会、その他発表会でも使う)

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/acr10_03.png)


## 以後の利用
必ず保存した設定を使ってPDFへの変換を行なう。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/acr10_04.png)

## ファイルサイズが大き過ぎる場合
PDFのサイズが大き過ぎる場合はダウンサンプリングを300ppiにする等で調整する。
