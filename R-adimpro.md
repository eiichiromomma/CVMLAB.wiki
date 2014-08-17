# ([[R]]) adimpro
rimageより環境構築が楽そうなpackage


## 必要なもの

何れもパスを通しておく。

### image magick for windows

[ImageMagick: Install from Binary Distribution ](http://www.imagemagick.org/script/binary-releases.php?ImageMagick=cb040d5m49aoa75nof720tisq1#windows)

### dcraw for windows

[Pukkita's Digital Darkroom Corner ](http://www.insflug.org/raw/)


## 設定

Rでの環境変数ImageMagickをインストールしたパスで指定。

    Sys.setenv(ImageMagick='c:/local/ImageMagick/')

そしてインストール。

    install.packages("adimpro")
    library(adimpro)

## 使い方
### 画像の読み込み

    img<-read.image("ファイル名")

plotすると各チャネルのヒストグラムと原画像を表示。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/adimpro01.png)

### 生データの参照

    x<-extract.image(img)

で、raw x col x chな行列になる。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/adimpro02.png)
