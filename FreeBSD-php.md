# ([[FreeBSD]]) php
phpの設定に関するトピック

## Function registration failed - duplicate name - gzdeflate みたいなエラー
/usr/local/etc/php.confと/usr/local/etc/php/extensions.iniで*.soが重複して登録されているのが原因。
php.confで
    PHP_EXT_INC=openssl zlib
とあればextensions.iniで
    ;extension=openssl.so
    ;extension=zlib.so
のように;でコメントアウトする。
