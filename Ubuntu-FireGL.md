# ([[Ubuntu]]) FireGLのドライバを使う

## 入れるもの

    xorg-driver-fglrx

## 設定
    sudo rmmod radeon
    sudo rmmod drm
    sudo modprobe fglrx

## API ERROR: could not register entrypoint for

    [fglrx] API ERROR: could not register entrypoint for ClientActiveVertexStreamATI
    [fglrx] API ERROR: could not register entrypoint for VertexBlendEnviATI
    [fglrx] API ERROR: could not register entrypoint for VertexBlendEnvfATI

のようなエラーが出たら

[fglrx just recently went very wrong... broke Open Office?! - Ubuntu Forums](http://www.ubuntuforums.org/showthread.php?t=185033)で配布されているlibGL.so.1.2を/usr/libに置く。

    fglrxinfo

を実行してエラーが出なければ完了。
