# ([[Ubuntu]]) MATLABのインストール等


## インストール

    sudo sh
    mkdir /usr/local/matlab200x
    cd /usr/local/matlab200x

この場所にlicense.datファイルを置く。

自動的にマウントされた状態だとコケる。

    umount /media/cdrom0
    mount -t iso9660 /dev/cdrom /media/cdrom0
    sh /media/cdrom0/install

でインストーラが起動する。

