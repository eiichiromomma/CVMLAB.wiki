# ([[Ubuntu]]) 9.10でsun-java5を使う方法

## 方法1
aptのソースを一時的に9.04に戻すとか。
気持ち悪いので別の手段で。

## 方法2
[配布ページ](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase5-419410.html)からインストーラを拾って入れる。

規約に同意して、jdk-1_5_0_21-linux-i586.binをダウンロードしてから実行する。

    cd /usr/local
    sudo sh ~/Download/jdk-1_5_0_21-linux-i586.bin

あとは/usr/local/jdk-1_5_0_21/binにパスを通して完了。
ただし、パスの指定は先頭に入れておかないとシステムで入れた方が優先されるので注意。

