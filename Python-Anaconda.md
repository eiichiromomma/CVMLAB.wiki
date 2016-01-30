# ([[Python]]) Anaconda

Jupyter(旧IPython Notebook)やSpyderも入っているのでPython(x,y)と遜色ない。

## インストール
[配布サイト](https://www.continuum.io/downloads)から拾ってくる。何かあった時に他の環境との干渉が避けられるので、インストール時にPATHと標準のPythonにするか否かはチェックを外して使っている。

## パッケージ管理

condaコマンドで管理する。
```
conda search [探すパッケージ]
```
でパッケージの有無を確認し、存在したら
```
conda install [パッケージ名]
```
でインストール。

```
conda update [パッケージ名]
```
でアップデート。

## 標準配布でない場合
[Conda Package Repository](http://conda.anaconda.org/menpo) で配布されている場合もあるので調べる。あったら

```
conda install -c http://conda.anaconda.org/menpo <package>
```

でインストールする。
OpenCV3の場合[ここ](https://anaconda.org/menpo/opencv3)にあるように
```
conda install -c https://conda.anaconda.org/menpo opencv3
```
でインストールが完了する。

