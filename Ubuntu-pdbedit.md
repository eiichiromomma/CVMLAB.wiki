# ([[Ubuntu]]) pdbedit
UbuntuでWindowsドメインを管理する際のコマンド

マシン名はuseradd、userdel(Ubuntuへのログイン名)は末尾に$を付ける。
pdbeditでは$は不要だがmachineオプションの-mを付ける。

## ユーザ(マシン含む)の一覧

    sudo /usr/local/samba/bin/pdbedit -L

## ユーザの登録 (user1 を追加)

    sudo useradd -m -s /bin/false user1
    ※初期パスワードを付与
    sudo /usr/local/samba/bin/pdbedit -a -u user1

## ユーザの削除 (user0 を削除)

    sudo /usr/local/samba/bin/pdbedit -x user0
    sudo userdel user0
    
## マシンの登録 (machine1を追加)

    sudo useradd -s /bin/false machine1$
    sudo /usr/local/samba/bin/pdbedit -a -m machine1

## マシンの削除 (machine0を削除)

    sudo /usr/local/samba/bin/pdbedit -x -m machine0
    sudo userdel machine0$
    
