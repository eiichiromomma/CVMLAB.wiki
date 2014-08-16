# ([[Ubuntu]]) gnome-ppp
gnome-pppで WX321J (WILLCOM) のダイヤルアップ接続

## ポイント
* Remember PasswordをチェックしてPasswordを入力しておく
	* チェックしておかないと裏でパスワードの入力待ちになってしまう
* ModemのTypeは ISDN にする (USBだと余計なコマンドがATとDTの間に付く)
	* Dial Commandが「AT」になるので、電話番号の頭にDTを付ける (ATDTxxxxxxxになる)
* prinの場合はstupid modeにする
* 接続はメニューからではなく以下のコマンドで(ログがSTDERRに出る)


    sudo gnome-ppp


## 前提

* 接続はPrin ( [PRIN by WILLCOM](http://www.prin.ne.jp/) )
* 番号は0570570611##64
* ID/PASS共にprin
* ポートは/dev/ttyACM0

## 設定画面

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/gnome-ppp01.png)

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/gnome-ppp02.png)

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/gnome-ppp03.png)

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/gnome-ppp04.png)
