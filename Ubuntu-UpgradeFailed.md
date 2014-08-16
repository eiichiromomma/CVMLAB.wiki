# ([[Ubuntu]]) アップグレード失敗
アップグレードで何故かコケて起動不能になった時の対策

## Waiting for root file system
アップグレード中に再起動がかかったものの、ロゴが出たままウンともスンとも言わなくなった。
シングルユーザで起動すると

    Waiting for root file system

で停止。

## 復旧法

1. UbuntuのインストールCDでbootする
1. 端末を開きfdiskでファイルシステムを確認
1. /mntにでもmountし、chrootする
1. とりあえずapt-get updateしてみる
1. エラーメッセージに従ってdpkgコマンドを入力
1. シングルユーザで再起動
1. apt-get update;apt-get installで再起動
1. さらにしつこくsudo apt-get update;sudo apt-get dist-upgrade
1. 再起動

とするとアップグレード作業が完結

コマンドは以下のようになる

    sudo fdisk /dev/hda (IDE HDD1台の場合)
    sudo mount /dev/hda1 /mnt (/dev/hda1がルートの場合)
    sudo chroot /mnt /bin/sh
    apt-get update
    dpkg ほにゃらら

でシングルユーザ再起動

    apt-get update; apt-get install

再起動し普通にログイン

    sudo apt-get update; sudo apt-get dist-upgrade

最後に再起動
