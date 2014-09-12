# ([[MATLAB]]) MatConvNet

お手軽に試せるConvolutional Neural Networks(CNN)

* [vlfeat/matconvnet](http://www.mathworks.com/matlabcentral/fileexchange/47811-vlfeat-matconvnet)
    * Matlab Central
* [MatConvNet](http://www.vlfeat.org/matconvnet/)
    * vlfeat.orgのページ
    * pre-trained modelsも配布されている

## 導入

* vlfeatの動作確認済み(パスが通った状態)
* CUDA5.5がインストール済み
* jpeglibがインストール済み(brewを利用する)
* xcodeがインストール済み

## jpeglibの利用

配布ファイルを展開したらMakefileに

```Makefile

  # MEX files
  matlab/mex/vl_imreadjpeg.mex$(MEXARCH): MEXOPTS+=-I/opt/local/include -I/usr/local/include -L/usr/local/lib -L/opt/local/lib -ljpeg
```

のように-I/usr/local/includeと-L/usr/local/libを加える。

## ビルド

matconv.xcodeprojを開いてビルド。成功したらmatlabフォルダをパスに加える。

## examplesの実行

examplesに移動して各データセットのサンプルを実行するだけ。データセットも自動的にダウンロードされて学習とテストが繰り返されるので注意。


![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/MatConvNet01.png)