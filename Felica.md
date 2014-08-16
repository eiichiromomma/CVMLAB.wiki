# Felica
Felicaポートで色々と実験するメモ

## 実験台
* Vaio TZ-90NS内蔵のFelicaポート
* Dynabookのも(予定)

## ライブラリ
認証程度ならカード固有のIDを使えば出来そう。
μチップも読めると嬉しいのだが。

### felicalib
* [felicalib - FeliCa Library ](http://felicalib.tmurakam.org/index.html)



Windowsで一番手軽に利用出来るライブラリ。

VisualStudio2008ではビルドでafxres.hが無いとのエラーが出るので、該当する.rcファイルの

    #include "afxres.h"

の行を

    #include <windows.h>
    #define IDC_STATIC -1

に置換える。

suica, nanacoで動作確認。
