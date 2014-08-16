# ([[3ds max]]) BodyStudio

日本語版Poser7と日本語版3ds max9でBodyStudio 2.7 for 3ds maxを使う

* [BodyStudio for 3ds max ](http://www.3dxo.com/software/6736_bodystudio_for_3ds_max)

## インストール
普通にコケる。

Reiss Studioに聞いてみたところ

    PoserJ.exeをPoser.exe
    PoserJ.rsrをPoser.rsr

にリネームすれば入らない？
との回答。

    C:\Program Files\e-frontier\Poser 7J\

を開くがいきなりリネームするのは怖いのでPoser.exeとPoser.rsrを同一フォルダに同居させ、Poser.exeの方を起動させてみるとちゃんと動く。

が、またインストール失敗。
とにかくPoserJ.*の存在はダメらしい。

    C:\Program Files\e-frontier\Poser 7J\backup.org

を作成し、PoserJ.exeとPoserJ.rsrを退避させる。


再びインストール。
今度は途中まで到達するが、

    \pluginsへのコピーに失敗

と言われる。
なぜか

    C:\Program Files\ReissStudio\BodyStudio 2.6 3dsmax\

がデフォルトのインストール先になっているので、この中にpluginsフォルダを作ってみる。

ようやくインストール成功。

## プラグイン呼び出し
このプラグインは3ds maxでオブジェクトとしてPoser Objectを選択すると起動する。

が、今度はiniファイルがらみでエラーが発生。
そんなファイルは見当らない。

インストールファイル一覧が入っている

    C:\Program Files\ReissStudio\BodyStudio 2.7 3dsmax\uninstall.log

を見ると

    2=Poser,POSER_LOCATION,C:\DOCUME~1\myname\LOCALS~1\APPLIC~1\Autodesk\3dsmax\9-32BI~1\enu\plugcfg\BODYST~1.INI,C:\Program Files\e-frontier\Poser 7J

    3=Poser,BODYSTUDIO_LOCATION,C:\DOCUME~1\myname\LOCALS~1\APPLIC~1\Autodesk\3dsmax\9-32BI~1\enu\plugcfg\BODYST~1.INI,C:\Program Files\ReissStudio\BodyStudio 2.7 3dsmax\9.0

の2行がある。これが怪しい。
※隠しファイル、フォルダを表示できるようにすると現われるフォルダ

    C:\Documents and Settings\myname\Local Settings\Application Data\Autodesk\3dsmax\9 - 32bit\enu\plugcfg\BodyStudio_2_7.ini

このフォルダは日本語版の置き場所ではないのでBodyStudio_2_7.iniを

    C:\Documents and Settings\myname\Local Settings\Application     Data\Autodesk\3dsmax\9 - 32bit\jpn\plugcfg

にコピーしたら無事Poser Objectの作成に成功。

このプラグイン凄いわ。

## Administratorでインストールしてしまった場合
AdministratorのBodyStudio_2_7.iniを自分のjpn\plugcfgフォルダにコピーすれば無事使える。
それかenu\plugcfgフォルダを掘っておいても良いかも？
