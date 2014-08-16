# ([[Ubuntu]]) TeX環境の構築

## 必要なアプリ

* ptex-base
* ptex-bin
* ptex-jisfonts
* jbibtex-bin
* jmpost
* mendexk
* dvipsk-ja
* dvi2ps
* xdvik-ja
* gv
* gnome-gv
* okumura-clsfiles
* vfdata-morisawa5
* dvi2ps-fontdesc-morisawa5
* dvipdfmx
* cmap-adobe-cns1
* cmap-adobe-gb1
* cmap-adobe-japan1
* cmap-adobe-japan2
* adobereader-jpn
* xpdf
* gs
* gs-esp
* gs-cjk-resource

## mkcfmがない
下のコマンドを実行するとmkcfmが無いと文句を言われるのでDebianのsargeから貰ってくる。

* [Debian -- xutils]()http://packages.debian.org/oldstable/x11/xutils)

ネットでxutils_4.3.0.dfsg.1-14sarge3_i386.debを探して拾ってくる

    dpkg -X xutils_4.3.0.dfsg.1-14sarge3_i386.deb ./
    sudo cp ./usr/X11R6/bin/mkcfm /usr/X11R6/bin/

## 一括インストール用コマンド
    sudo aptitude install ptex-base ptex-bin ptex-jisfonts jbibtex-bin jmpost mendexk dvipsk-ja\
     dvi2ps xdvik-ja gv gnome-gv okumura-clsfiles vfdata-morisawa5 dvi2ps-fontdesc-morisawa5\
     dvipdfmx cmap-adobe-cns1 cmap-adobe-gb1 cmap-adobe-japan1 cmap-adobe-japan2 \
     adobereader-jpn xpdf gs gs-esp gs-cjk-resource
    sudo jisftconfig add

ついでにyatexも使えると便利

    sudo aptitude install yatex
