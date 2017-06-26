# ([[DeepLearning]] [[Chainer]]) JetsonTK1

Jetson TK1でどこまで出来るか。

## 実メモリ

2GBしかないのでmakeでもコケるときがある。そのような時はswapfileを作成してswaponする。(ググれば出てくる)


## 各種フレームワーク

* Caffe: cuDNNを切ればGPUを使える。OpenCVもTegraのもので使えるので準備は楽。
* Torch: cudnnがCUDA7.0以上必須なのでcudnn使っているものは全滅。[ここ](http://www.jetsonhacks.com/2015/05/20/torch-7-scientific-computer-framework-with-cudnn-nvidia-jetson-tk1/)で、cutorchとcunnのバージョンを1.0-0に指定すればインストールまでは出来て、テストも通るがTorchで実装されているのは巨大な奴が多いのでそもそもGPUのメモリが足りずアウトな場合が多い。
* Tensorflow: 噂で無理と聞いて諦め
* Keras: Torchバックエンドなら上手く行くかも?
* Chainer: 2.0から分離したcupyはCUDA7.0必須だが、1.19.0まではCUDA6.5でも使える。

## Python環境

[Raspberry pi2版のMiniconda](https://www.continuum.io/content/conda-support-raspberry-pi-2-and-power8-le)が使える。

```bash
conda create -n chainer19 numpy scipy
pip install --upgrade pip
pip install matplotlib jupyter scikit-image
pip install chainer==1.19 -vv
```

numpyとscipyはcondaで。
Matplotlib、jupyter、scikit-imageはpipで。
condaに無いものもrpiチャンネルにあるのでどうにかなる。

という訳でPython(Miniconda)+Chainer(1.19.0)が取り敢えず動かすには最適。


## 失敗の歴史

### OpenPose

CaffeベースなのでMake.configだけ上手く書けばビルドは通るかと思いきや、本体のビルド時にCUDA6.5の地雷(NVIDIAの公式見解でCUDA7以降は改善されてるよ、というバグ)を踏んで必ず死ぬ。

### torch.* およびPyTorch

cudnn=0と置ける実装例については良い感じに動き始めるが、途中で
```bash
lua/5.1/torch/File.lua:370: table index is nil
```
みたいなエラーを吐いて死ぬ。(GPUのメモリ不足っぽい)

### YOLO

メモリ不足。



# 旧情報
nVidia Jetson TK1でのChainer。ほとんど勝手にやってくれる。

## 環境構築

1. Ubuntuの別環境からJetPackで焼き込む。デフォルトだとTK1じゃないので注意。
2. TK1を起動してuser: ubuntu, pass: ubuntu でログイン。
3. apt-get updateとupgrade。ここらへんはubuntu(というかDebian)の勉強をしておく。
4. python-pip, python-dev, build-essentialをインストール。pipはupgradeしてしまった。

## pip関係

TK1ならではの話ではない。

```
sudo -H pip install --upgrade pip-review
sudo pip-review --auto
```

## jupyter

```
sudo -H pip install "ipython[all]" jupyter
```

## cuDNN (通常はJetPackでインストールされるので作業は不要)

nVidiaのサイトからcuDNN v2 Library for L4T(ARM)を持ってきて(要ログイン)適当な場所で展開し、

```
cd cudnn-6.5-linux-ARMv7-v2
sudo cp cudnn.h /usr/local/cuda-6.5/include/
sudo cp libcudnn* /usr/local/cuda-6.5/lib/
```

.bashrcに
```
export CPATH=/usr/local/cuda-6.5/include:$CPATH
export LIBRARY_PATH=/usr/local/cuda-6.5/lib:$LIBRARY_PATH
```
を追加してsourceで読むか、新しいターミナルを開く

## Chainerのセットアップ

```
sudo -H pip install chainer
```

でインストールが始まる。何も起きていないように見えるが裏でcc1が動いている。
nose, numpy, protobuf, six等必要なものが不足していても一気に入れてくれる。

cuDNNを入れる前にchainerを入れてしまった場合には
```
sudo -H pip uninstall chainer
sudo -H pip install chainer --no-cache-dir
```
で入れ直す。

## MNISTのサンプル

```
git clone https://github.com/pfnet/chainer.git
python chainer/examples/mnist/train_mnist.py --gpu 0
```

でGPUが使える筈。下記が結果(コンバート等含まない2度目の実行)

```
real 9m52.020s
user 4m36.337s
sys  0m38.038s
```
