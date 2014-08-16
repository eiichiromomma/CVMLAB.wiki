# ([[Ubuntu]]) ifort
Intelが非商用に限定して無償配布しているFortran95コンパイラの導入(EM64T)

## 入手
[[IntelCCompiler]]と同様。

## インストール
展開してrpmをdebに変換し、インストール

    sudo alien intel-iforte9-9.0-031.em64t.rpm
    sudo dpkg -i intel-iforte9_9.0-32_amd64.deb

## スクリプトの加工
IntelCCompilerと同様に

    ifc
    ifort
    ifortvars.sh

を加工する。
具体的には<INSTALLDIR>を/opt/intel/fce/9.0に置き換える。

### execでエラー
Ubuntuのバージョンが上がるとエラーが出るようになった。
行頭の

    #!/bin/sh

を

    #!/bin/bash

に置き換えると良い。
## ライセンスファイルの移動
メールに添付されてきたライセンスファイルを/opt/intel/licensesに移動。

## 環境設定

    source /opt/intel/fce/9.0/bin/ifortvars.sh

## コンパイル

    LC_ALL=C ifort ソースファイル

