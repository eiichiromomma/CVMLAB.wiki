# ([[Ubuntu]]) Emacsキーバインド
Ubuntuに限った話ではないがGnomeを使うのがUbuntu環境だけなので。

## 設定方法

    gconf-editor

を起動する。
Windowsのレジストリエディタみたいなもの。

    desktop->gnome->interface->gtk_key_theme

をEmacsに書き換える。
これでCtrl-*のキーバインドが使えるようになる。
