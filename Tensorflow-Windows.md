# ([[Tensorflow]]) Windows

Anaconda3 (Python3.6)、Visual Studio Community, CUDA8.0の環境設定([[Chainer|Chainer Windows]]のLIB, INCLUDEの設定)もやっておく。

## インストール

Python3.6に対応していないので
```bash
"\Program Files (x86)\Microsoft Visual Studio 14.0\vc\bin\amd64\vcvars64.bat"
conda create --name tensorflow python=3.5
activate tensorflow
conda install jupyter scipy
pip install tensorflow-gpu
pip install keras
```

[サンプルファイル](https://raw.githubusercontent.com/fchollet/keras/master/examples/mnist_mlp.py)を自分の居るディレクトリに保存して
```msdos
python mnist_mlp.py
```
で
```
Epoch 19/20
60000/60000 [==============================] - 3s - loss: 0.0199 - acc: 0.9949 - val_loss: 0.0995 - val_acc: 0.9838
Epoch 20/20
60000/60000 [==============================] - 3s - loss: 0.0179 - acc: 0.9954 - val_loss: 0.1063 - val_acc: 0.9851
Test loss: 0.106273934687
Test accuracy: 0.9851
```
のような結果が出れば成功。

## 以後使うとき

activateでの切り替えをしてやる必要がある。
上ではtensorflow環境を作っているので
```
"\Program Files (x86)\Microsoft Visual Studio 14.0\vc\bin\amd64\vcvars64.bat"
activate tensorflow
```
としてから色々作業する。

ちなみに
```
activate root
```
で元の環境に戻る。
