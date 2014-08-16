# ([[Ubuntu]]) インストーラのBoot時にBusyBoxに落ちる問題

## エラー
SATA周りで

    I/O error, err_mask=0x4

が発生

## 対処法
インストーラのメニューでF6を押して、オプションに

    pci=nomsi

を書き加える。

インストール終了後、再起動の際もgrubの画面で"e"を押してkernelの行に

    pci=nomsi

を同様に書き加える。

バグらしくdist-upgradeするとこの変更は不要になった。
