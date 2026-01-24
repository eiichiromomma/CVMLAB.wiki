# Python
Pythonに関して色々

## まずやること(uv)

* [オススメのWindows環境2026版](https://eiichiromomma.github.io/2026/01/19/WinPython2026/)

下記のpy.exeも便利なのだがpipが遅いのとvenv頼りだと仮想環境の数だけPCのストレージを圧迫するのでuvに乗り換えた

* [[uv|Python uv]] インストールと動作確認 (上記サイトの省略+α)

## まずやること(旧)

* [オススメのWindows環境](https://eiichiromomma.github.io/2024/06/05/WinPython2024/)

AnacondaがオススメだったがNavigatorがあまりにも重いのとcondaでのパッケージ管理の破綻が多いので，素のPython+venvが現在のオススメ。特にWindowsはPython Launcher(py.exe)が便利。


## 小ネタ

* [[Apple Silicon|Python Apple Silicon]] 殆ど問題なくなってきたもののApple SiliconのMacでPythonをx86_64で使わざるを得ない場合の対処法
* [[Embeddable Python|Python Embeddable Python]] 演習室でUSBフラッシュメモリを持ち込んでカスタム環境を使う方法
* [[Jupyter|Python Jupyter]] ブラウザ上でPythonの開発ができる
* [[Python argv]]
* [[Python enumerate]]
* [[Python sort]]
* [[Python Idiom]] Pythonによくある表現

## 以下旧情報

最近(2024/6)，Numpyがver.2.0になったために動かないことが多々発生しているので，何かおかしな挙動を示したときは
```bash
python3 -m pip install "numpy<2"
```
でnumpyのバージョンを下げると動くようになる。


* [[Anaconda|Python Anaconda]] Windows/Mac/Linuxで簡単にPython環境を作れるパッケージ

* [[Dlib| dlib python]] Computer Vision関係の詰め合わせ
* [[cv2 macOS|Python cv2 macOS]] macOSでのインポートエラー
* [[Kivy|Python Kivy]] Windows, macOS, Linuxで使えるGUIフレームワーク
* [[OpenCV3 |Python OpenCV3]] OpenCV3への移行
* [[OpenNI2| Python OpenNI2]] KinectやXtion Pro
* [[VTK|Python VTK]] 可視化ライブラリ
* [[pyglet|Python pyglet]] 画像、動画の表示、音声の再生、OpenGLの描画を行なうライブラリ
* [[pylearn2|Python pylearn2]] 機械学習

* [[Python PyScripter]]
* [[Python Pythonxy]]
* [[Python MacOSX]]
* [[Python Windows]]
* [[Python OpenCV旧情報|Python OpenCV Old]]
