# ([[Ubuntu]]) apt-get で GPG errorが発生した場合の対処法

## Japanese Teamのパッケージを追加できない
amd64の場合には本家のを入れてからJapanese Teamのパッケージを入れる訳だが[ダウンロード—Ubuntu Japanese Team](http://www.ubuntulinux.jp/download)に記載されている手順を踏んでも

    W: GPG error: http://xxxx Release: 公開鍵を利用できないため、以下の署名は検証できませんでした: NO_PUBKEY 鍵の文字列

と出てパッケージが追加出来ないことがある。

要は認証鍵の賞味期限なので以下のコマンドを実行する。

    gpg --keyserver pgp.nic.ad.jp --recv-keys 鍵の文字列
    sudo gpg --armor --export 鍵の文字列 | sudo apt-key add -

これで

    sudo apt-get update

すればJapanese Teamのパッケージが導入可能になる。
