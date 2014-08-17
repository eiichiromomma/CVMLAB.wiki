# ([[FreeBSD]]) imap-uw

## - ERR Unknown AUTHORIZATION state command

sslの認証をやってないからかと思うけどcram-md5を使いたいだけなので/usr/ports/mail/imap-uwで

    make -DWITHOUT_SSL install

するだけ。/usr/local/etc/pkgtools.confにもオプションを忘れずに入れておく。
