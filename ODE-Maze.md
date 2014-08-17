# ([[ODE]]) Maze
オープンキャンパスの出し物で作成した迷路シミュレーション

## 実際の出し物

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/OC2007Obon.jpg)

PhidgetInterfaceKit(Phidgetsを参照)を使ってコントローラや、様々なセンサを利用した小ネタを仕込みました。
(ソースからは削ってあります)

次回のオープンキャンパスでも公開予定です。

## 操作方法
### 迷路の動作

q|w|e
-|-|-
a|s|d
z|x|c

が

左回転|↑|右回転
-|-|-
←|未使用|→
未使用|↓|未使用

### ボールの制御
* n|ボールの追加
* r|ボールの消去(リセット)

## ソースコード
文字コードはSJIS。Linuxでも少し弄るだけですんなり動きます。(0.9で動作確認)

突貫工事で作ったシロモノなので、物の大きさ、重さはかなりいい加減です。
ソースはかなり汚ないですがご容赦下さい。

[こちらからダウンロード](https://github.com/eiichiromomma/CVMLAB/blob/master/other/obon.cpp.sjis) 

動かなかったらコメントでお知らせ下さい。
