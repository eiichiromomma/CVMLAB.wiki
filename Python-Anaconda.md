# ([[Python]]) Anaconda

[[Jupyter(旧IPython Notebook)|Python Jupyter]]やSpyderも入っているので[[Python(x,y)|Python-Pythonxy]]と遜色ない。

## インストール
[配布サイト](https://www.continuum.io/downloads)から拾ってくる。何かあった時に他の環境との干渉が避けられるので、インストール時にPATHと標準のPythonにするか否かはチェックを外して使っている。どちらかと言うとPython3推奨。

## パッケージ管理

スタートメニューからAnaconda プロンプトを起動して、condaコマンドで管理する。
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

### 標準配布でない場合

#### Anacondaコマンド

```
anaconda search [パッケージ名]
```
で一覧が表示されるのでその中で希望のものを
```
anaconda show 配布者/パッケージ名
```
を打つとインストール方法を表示してくれる。配布者については画像関係の場合menpoが確実。

##### 例 OpenCVの場合

```
conda search opencv
```
では出てこないので
```
anaconda search opencv
```
で一覧が出てくる。ここではopencv3を使うとして
```
anaconda show menpo/opencv3
```
とすると存在するバージョンやインストール方法が出てくるので、"To install this package with conda run:"の通りに
```
conda install --channel https://conda.anaconda.org/menpo opencv3
```
とするとインストールできる。あとのアップデートはcondaで可能。

### Repositoryから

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

## アップデート

```
conda update conda
conda update anaconda
```
Macの場合(?)
```
conda update conda
conda update --all
```
