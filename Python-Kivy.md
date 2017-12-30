# ([[Python]]) Kivy

マルチプラットフォームなPython用GUIフレームワーク

* [Kivy](https://kivy.org/#home)

## インストール(Windows)
[issues](https://github.com/kivy/kivy/issues/3889)にあったのだが依存ファイルはpipで簡単に入るらしい。
```bash
pip install kivy opencv-python
python -m pip install --upgrade docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew --extra-index-url https://kivy.org/downloads/packages/simple/
```

## トピック

* [[OpenCV|Python Kivy OpenCV]] OpenCVの残念なGUIの代わりに使ってみる