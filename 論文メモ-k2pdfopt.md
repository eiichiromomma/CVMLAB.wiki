# ([[論文メモ]]) k2pdfopt
2カラム形式の論文等のPDF変換ソフト

テキストサイズを変えるのに-w, -hで幅を狭くしてppiそのままにする設定が推奨されているがサンプリング定理から考えても良くない。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/k2pdfopt-1.jpg)

こんな具合に線の太さもまばらになる。

## kindle paperwhite/Reader PRS-T3S等 (758x1024, 212ppi機種)
    ./k2pdfopt input.pdf) -w 758 -h 1024 -dpi 212 -idpi -2 -cmax 2 -s -ds 1.4
テキストサイズは-dsで変える(上記は1.4倍)。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/k2pdfopt-2.jpg)
