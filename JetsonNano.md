# Jetson Nano

標準のJetPackは4.6だがUbuntu 18.04でPython3.6で諸々破綻する。

* [日本語でのJetson Nano+ROS2(foxy)の説明](https://koi.mashykom.com/jetson_ros2.html)

[Qengineeringの配布](https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image)からUbuntu20.04を使える。同サイトの```Installation```のところに配布サイトのリンクがあるので```.xz```ファイルをダウンロードする。アーカイブファイルだが展開はせずにEtcher等でmicroSDにFlashする(展開しないとエラーになる場合もある)。その後はJetson Nanoに刺して起動すればUbuntu 20.04が使える。

ただ，結構なサイズなので64GB以上のmicroSDが推奨されている。(要 gpartedでの拡張)

## Topic ([Qengineeringの配布](https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image)のUbuntu20.04)

* [[ROS2-Humble|JetsonNano-ROS2-Humble]] RoboStackでROS2 Humble

### USB起動

microSDはV30等にしないと遅くて使いものにならない。
[Jetson Nano外付けUSB(SSD)起動](https://zenn.dev/ainellc/articles/4172c0cffd5633)の通り実行するとUSBフラッシュメモリでも同様にブートできる。

### CPUファンの制御

[jetson-fan-ctl](https://github.com/Pyrestone/jetson-fan-ctl)をインストールすれば温度制御してくれる。


## 旧情報 (標準のJetPack4.3あたり)

* [[ORB_SLAM2|JetsonNano-ORB_SLAM2]]
* [[OpenVSLAM]] ([[WSL2]]との合わせ技)
* [[trt_pose|JetsonNano-trt_pose]] ボーン抽出