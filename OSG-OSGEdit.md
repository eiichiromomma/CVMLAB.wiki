# ([[OSG]]) OSGEdit
SceneGraphエディタ。名前の通り、OpenSceneGraphの標準であるOSG形式のSceneGraphを作れる。

## 準備(FreeBSD)
* [配布場所](http://osgedit.sourceforge.net/) 

Readmeにある通り

    gtk 2.0
    gtkglext 2.0
    gtksourceview 1.0

が必要。portsにあるのでそれぞれ入れておく。
## インストール(FreeBSD)
展開して

    ./configure

srcにMakefileが作られるがそのままmakeするとpthreadがundefined referenceになるのでosgedit_LDADDに

    -pthread

を追加する。
その後は

    gmake

でいける。
gmakeが無かったらこれまたportsで入れておく。

    gmake install

でインストール。
