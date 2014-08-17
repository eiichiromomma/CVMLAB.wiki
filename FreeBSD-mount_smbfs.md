# ([[FreeBSD]]) mount_smbfs
## 導入
いちいちsmbclientを使うのも面倒なのでマウントさせるのがmount_smbfs。Linuxだとsmbmountに対応する。FreeBSD 5.xから(?)標準で搭載。rootで

    mount_smbfs //共有マシン/フォルダ /mnt

で/mntにマウントされるが、文字化け。
## 文字化け対策
mount_smbfsの-Eオプションを使うのだが、charsetはsambaで使っている形式。iconvではないらしい。

    mount_smbfs  -Eeucjp:cp932 //共有マシン/フォルダ /mnt

で文字化けもしなくなる。
## IP直打ち
それでも上手く接続できない場合は-Iオプション

    -I 共有マシンのIP

を入れる。
## パス無し
玄箱や白箱のようなsambaを使ったファイルサーバではパスをかけてないので-Nオプションを付ける。
