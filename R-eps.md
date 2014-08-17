# ([[R]]) eps
Windowsでの編集可能な画像の扱い

## 右クリックで保存
Windows版の便利機能として右クリックでPSファイルかEMFファイルに出力する機能がある。
が、EMFの編集はOpenOffice.orgのDrawで出来るものの図が崩れる。
PSファイルに致ってはIllustratorでは開くことすら出来ない。

## dev.copy2eps関数
TeXで使う時もそうだがdev.copy2eps関数を使うのが一番らしい。
グラフを表示した段階で

    dev.copy2eps(file="ファイル名.eps")

とすれば良い。

[EPS形式の出力 ](http://www.okada.jp.org/RWiki/?cmd=read&page=EPS%B7%C1%BC%B0%A4%CE%BD%D0%CE%CF&word=%A5%DD%A5%B9%A5%C8%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が詳しい。
