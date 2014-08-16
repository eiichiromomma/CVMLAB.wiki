# ([[Ubuntu]]) コアの認識
Ubuntu 10.04で発生した現象。16コアが1コアになった。

## dmesgの内容

    dmesg | grep CPU

したら

    ﻿﻿SMP: Allowing 1 CPUs, 0 hotplug CPUs

なんてメッセージが。

## 解決策
boot時のacpi=offが駄目らしい。

    sudo grub-mkconfig -o /boot/grub/grub.cfg

でgrubのメニューを書き出して acpi=off を削る。
    
    sudo chmod u+w /boot/grub/grub.cfg
    sudo vi /boot/grub/grub.cfg
    sudo chmod u-w /boot/grub/grub.cfg

で再起動。
