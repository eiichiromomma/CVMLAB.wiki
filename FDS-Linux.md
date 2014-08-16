# ([[FSD]]4) Linux
LinuxでのFDSのセットアップ

## ファイルの入手
[FDS](http://www.fire.nist.ov/fds/)のDownloadsからDatabase FilesとSample Input Files、FDS/Smokeview Other Systemsのページからfds4_linuxを持ってくる。 

Smokeviewは現行のは動作が怪しいのでTest Versionsからsv4_linuxを持ってくる。



## サンプルの解析
適当なディレクトリにfds4_linuxとsv4_linuxを置き、同じディレクトリでdatabase4.tarとsamples4.tarを展開する。
以後作業はSAMPLESに移動して行なう。

    cd SAMPLES
    ../fds4_linux < silly4.data

で計算が始まる。
結果の表示は

    ../sv4_linux silly4

とする。

## database4.dataの指定
.dataファイルでdatabase4.dataを使うよう宣言している場合、database4.dataが同じ場所にないとエラーになる。

    DATABASE='database4.data'

の行を

    DATABASE_DIRECTORY='(database4.data)の置いてあるディレクトリのフルパス'

と置き換えれば良い。
