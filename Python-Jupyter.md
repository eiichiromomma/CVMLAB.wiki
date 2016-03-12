# ([[Python]]) Jupyter

Jupyter (旧IPython notebook)で色々

## notebookでプレゼン

### RISE
今は[RISE](https://github.com/damianavila/RISE)が良い。git cloneするか、zipを拾ってきて展開し
```sh
$ python setup.py install
```
とするだけ(WindowsのAnacondaならAnacondaコマンドプロンプト)で、jupyter notebookにプレゼンテーションボタン(グラフのボタン)が加わる。
プレゼンで使いたいnotebookを開いてメニューから、View-Cell Toolbar-Slideshowとすると各CellにSlide Typeドロップダウンメニューが出てくるので選択。
あとはプレゼンテーションボタンを押せばよい。

### Slide Typeの選択が面倒
いちいちをSlide Typeを選ぶのも面倒なので保存して閉じた後に一気に変換する。(Unix系)
```sh
$ grep -R -l '"metadata"\: {}' ./*/*.ipynb | xargs sed -i.bak -e 's/"metadata"\: {}/"metadata"\: {"slideshow"\: {"slide_type"\: "subslide"} }/g'
```
で1階層したのフォルダ内にある.ipynbファイルで未定義のCellを片っ端からsubslideに設定できる。
