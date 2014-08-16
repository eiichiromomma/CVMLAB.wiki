# ([[Ubuntu]]) FeistyにGeForce8500を導入してみた

## nvでしかXが立ち上がらない
nvidiaドライバではno screen foundと、XFree86時代ではお約束のドライバ未対応のメッセージ。
nvドライバでは起動するがクソ重い。

## Envyの導入
* [Envy配布サイト](http://albertomilone.com/nvidia_scripts1.html)

Envyは自動的にATIやNvidiaの最新ドライバをビルドしてインストールしてくれるスクリプト+GUI。
但し事前にnvidia-glx関連のパッケージを削除しておく必要がある。

導入は簡単で選択してApplyを押すだけ。

これであっさりとGeForce8500に対応した最新ドライバが導入された。
当たり前だが最新のドライバを追っ掛けるにはまたApplyする必要がある。
