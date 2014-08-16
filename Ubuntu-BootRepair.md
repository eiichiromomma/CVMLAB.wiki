# ([[Ubuntu]]) インストール時にGrub2が正しくインストールされなかった場合の対処法

## Boot-Repair
便利なツールでインストールに使ったLiveCDからもインストール&利用が可能。

* [Boot Repair](https://help.ubuntu.com/community/Boot-Repair)

下記の通り実行すれば起動する。

    sudo add-apt-repository ppa:yannubuntu/boot-repair
    sudo apt-get update && sudo apt-get install -y boot-repair && boot-repair


