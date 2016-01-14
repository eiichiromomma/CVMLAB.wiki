# ([[Chainer]]) Macでの環境

## 精度が出ない

```
pip install chainer
```

で簡単にインストールできるのだが、mnistのサンプルで全く精度が上がらない[train_mnist.py doesn't work on Mac OS X's vecLib #704](https://github.com/pfnet/chainer/issues/704)のような状態になった。

OpenBlasの有無が影響してそうなのでpipで入れたnumpyやchainerを消して
```
brew install numpy --with-openblas
```
としてから再度chainerを入れると普通に精度が上がった。