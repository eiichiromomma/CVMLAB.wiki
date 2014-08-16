# ([[Ubuntu]]) Synapticsタッチパッド
10.10だとSynapticsタッチパッドが動作しない場合がある

## 確認した機種
VAIO Type T (TZ90NS)

## 症状
カーソルの移動、クリックは可能だがスクロールが機能しない。

## 対処法
viやgeditなどのテキストエディタでgrubに起動オプションを追加する。

    sudo gedit /etc/default/grub

として

    GRUB_CMDLINE_LINUX=""

の行を

    GRUB_CMDLINE_LINUX="i8042.reset i8042.nomux i8042.nopnp i8042.noloop"

とする。

内容を反映

    sudo update-grub

再起動すると使えるようになる。


