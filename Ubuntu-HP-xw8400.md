# ([[Ubuntu]]) Dual CoreなXeon x2 のマシン(HP xw8400)に入れてみた

## kernelはどれ？
同じ疑問を抱いた人が居たようで、[Which kernel to use on a server with 2 x 64-Bit Xeon processors? [Archive]    - Ubuntu Forums](http://www.ubuntuforums.org/archive/index.php/t-197389.html)に答えが出てた。
linux-image-2.6.15-xx-amd64-xeonが正解。

PentiumDについても同様なようで、[Which kernel should I choose for Pentium D processor? [Archive]    - Ubuntu Forums](http://www.ubuntuforums.org/archive/index.php/t-186419.html)に正解。

## Windowsとどっちが速い？
2台買ったのでデフォルトで入ってるXPと比べてみた。
比較したのは[FDS/Smokeview Pages](http://fire.nist.gov/fds/)で、時間は測ってないがXPの方が計算は速い。最適化の違いかも？

で、問題はグラフィック周りでどちらもNDIVIA Quadro FX 1500なのだが、nvidiaドライバを入れたUbuntuの方がSmokeviewでの描画が鬼のように速い。
XPでは？？？となる程遅い。ドライバが煮詰ってないのか？
