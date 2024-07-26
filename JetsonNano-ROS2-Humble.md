# ([[JetsonNano]]) ROS2 Humble

[RoboStack](https://robostack.github.io/index.html)でROS2 HumbleをJetson Nanoで使う。

[配布パッケージ一覧](https://robostack.github.io/humble.html)の```linux-aarch64```が該当するアーキテクチャで✓のものがバイナリ配布されている。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/mambaROS2Humble.png)


## 利点

* Jetson Nano(20.04LTSが上限)でもHumbleが使える(Windows, macOS等でも動く)
* DockerのHumbleよりも充実したROS2パッケージ群
* 関連ライブラリ込みでcondaの仮想環境で閉じた状態にできる
* Gazeboやらnavigation2やらも動く
* 頻繁にパッケージがビルドされ更新されている(欠点でもある)

## 欠点

* conda環境が強制される
* mambaとはいえconda同様重い
* 通常のROS2の作法と若干異なる(Globalなsetup.bashは使わない)
* 下手にupgradeすると関連ライブラリの更新で依存関係が壊れる
  * [libprotobufのバージョン依存が放置されてる](https://github.com/RoboStack/ros-humble/issues/175) (最新版を使うとgazeboでspawnできない)
  * ```glog==0.6.0```: slam-toolboxが動かなくなった
  * setuptoolsのバージョン(もはや定番)
## インストール
[Qengineeringの配布](https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image)のUbuntu20.04を使う。

```bash
sudo apt install -y curl
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
source ~/.bashrc
conda install mamba -c conda-forge
mamba create -n ros_env python=3.11
mamba activate ros_env
mamba install -c conda-forge mamba-bash-completion
conda config --env --add channels conda-forge
conda config --env --add channels robostack-staging
conda config --env --remove channels defaults
```

で，ROS2-Humbleについては```ros-humble-desktop-full```というお大尽メタパッケージが存在するが，コンフリクトを起こしそうなので```ros-humble-desktop```に必要なものを追加する。

```bash
mamba install ros-humble-desktop glog==0.6.0 \
    compilers cmake pkg-config make ninja libglog-dev \
    colcon-common-extensions catkin_tools rosdep \
    gazebo ros-humble-gazebo-dev ros-humble-gazebo-msgs \
    ros-humble-gazebo-ros-pkgs ros-humble-gazebo-plugins \
    ros-humble-gazebo-ros ros-humble-gazebo-ros2-control \
    ros-humble-navigation2 ros-humble-slam-toolbox \
    ros-humble-cartographer-ros ros-humble-cartographer-ros-msgs \
    libprotobuf==4.25.1 cartographer "setuptools<65"
```
で一通りのインストールが完了する。

## 動作確認(talkerとlistener)

ROS2での作法のsetup.bashをsourceする代わりに，deactivateして再びactivateする。

```bash
mamba deactivate
mamba activate ros_env
```

※グローバルなsourceをするとPYTHONPATH等で色々とグダグダになるらしい

パッケージ群は```~/miniforge3/envs/ros_env/share/```にある。

ターミナルその1で
```bash
mamba activate ros_env
ros2 run demo_nodes_cpp talker
```

ターミナルその2で
```
mamba activate ros_env
ros2 run demo_nodes_cpp listener
```

で動く。

## GazeboでTurtlebot3のシミュレーション

パッケージ群で配布されていないものはwork spaceで作るしかない。ここでは```nav2_bringup```がその例で，欲しいものだけwsのsrcに放り込んでおけば良い。ちなみにwsのsetup.bashはsourceして構わない。

colcon buildの際に，```MAKEFLAGS=-j1```(make時のスレッドを1に)と，```--parallel-workers 1```(同時にビルドするパッケージ数)は両方1にしておく。時間はかかるがビルド中にメモリ不足で死なない。

あとROS_DOMAIN_IDは1以上の値で，同一ネットワーク内で他にROS2を使う人が居る場合は被らないようにする。

```bash
mamba activate ros_env
export ROS_DOMAIN_ID=10
export TURTLEBOT3_MODEL=burger
mkdir -p ~/turtlebot3_ws/src
cd 
git clone -b humble https://github.com/ros-navigation/navigation2.git
cp -r navigation2/nav2_bringup ~/turtlebot3_ws/src/
cd ~/turtlebot3_ws/src/
git clone -b humble-devel https://github.com/ROBOTIS-GIT/DynamixelSDK.git
git clone -b humble-devel https://github.com/ROBOTIS-GIT/turtlebot3.git
git clone -b humble-devel https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git
git clone -b humble-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations
cd ~/turtlebot3_ws/
MAKEFLAGS=-j1 colcon build --symlink-install --parallel-workers 1
```
でビルド完了。

ターミナルその1
```bash
mamba activate ros_env
cd ~/turtlebot3_ws
source install/setup.bash 
export ROS_DOMAIN_ID=10
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

ターミナルその2
```bash
mamba activate ros_env
cd ~/turtlebot3_ws
source install/setup.bash 
export ROS_DOMAIN_ID=10
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_bringup turtlebot3_state_publisher.launch.py
```

ターミナルその3
```bash
mamba activate ros_env
cd ~/turtlebot3_ws
source install/setup.bash 
export ROS_DOMAIN_ID=10
export TURTLEBOT3_MODEL=burger
ros2 launch nav2_bringup navigation_launch.py
```

ターミナルその4
```bash
mamba activate ros_env
cd ~/turtlebot3_ws
source install/setup.bash 
export ROS_DOMAIN_ID=10
export TURTLEBOT3_MODEL=burger
ros2 launch slam_toolbox online_async_launch.py 
```

ターミナルその5
```bash
mamba activate ros_env
cd ~/turtlebot3_ws
source install/setup.bash 
export ROS_DOMAIN_ID=10
export TURTLEBOT3_MODEL=burger
rviz2
```

で```Add```の```By topic```から適当に選んで可視化する。

## 動いた状態の```mamba list```

```
# packages in environment at /home/jetson/miniforge3/envs/ros_env:
#
# Name                    Version                   Build  Channel
_openmp_mutex             4.5                       2_gnu    conda-forge
_sysroot_linux-aarch64_curr_repodata_hack 4                   h57d6b7b_16    conda-forge
aiohttp                   3.9.5           py311hcd402e7_0    conda-forge
aiosignal                 1.3.1              pyhd8ed1ab_0    conda-forge
alsa-lib                  1.2.12               h68df207_0    conda-forge
aom                       3.8.2                h0425590_0    conda-forge
argcomplete               3.4.0              pyhd8ed1ab_0    conda-forge
assimp                    5.3.1                h28f1edd_2    conda-forge
atk-1.0                   2.38.0               hf4e84e4_1    conda-forge
attr                      2.5.1                h4e544f5_1    conda-forge
attrs                     23.2.0             pyh71513ae_0    conda-forge
aws-c-auth                0.7.16               hcac9c52_6    conda-forge
aws-c-cal                 0.6.10               h967b9ec_1    conda-forge
aws-c-common              0.9.13               h31becfc_0    conda-forge
aws-c-compression         0.2.18               h00d1b86_1    conda-forge
aws-c-event-stream        0.4.2                h128c7ac_4    conda-forge
aws-c-http                0.8.1                he0aa6e1_5    conda-forge
aws-c-io                  0.14.5               h2bbb85f_1    conda-forge
aws-c-mqtt                0.10.2               hf974719_4    conda-forge
aws-c-s3                  0.5.2                h170583c_0    conda-forge
aws-c-sdkutils            0.1.15               h00d1b86_1    conda-forge
aws-checksums             0.1.18               h00d1b86_1    conda-forge
aws-crt-cpp               0.26.2               h07bb24a_7    conda-forge
aws-sdk-cpp               1.11.267             hfce6cab_1    conda-forge
azure-core-cpp            1.10.3               hcd87347_1    conda-forge
azure-storage-blobs-cpp   12.10.0              h2a328a1_0    conda-forge
azure-storage-common-cpp  12.5.0               hee0c750_2    conda-forge
bash-completion           2.11                 h8af1aa0_1    conda-forge
benchmark                 1.8.5                h0a1ffab_0    conda-forge
binutils                  2.40                 hf1166c9_7    conda-forge
binutils_impl_linux-aarch64 2.40                 hf54a868_7    conda-forge
binutils_linux-aarch64    2.40                 h1f91aba_0    conda-forge
blosc                     1.21.5               h2f3a684_0    conda-forge
boost                     1.82.0               h37d12f8_6    conda-forge
boost-cpp                 1.82.0               ha990451_6    conda-forge
brotli                    1.1.0                h31becfc_1    conda-forge
brotli-bin                1.1.0                h31becfc_1    conda-forge
bullet                    3.25                 h37d12f8_2    conda-forge
bullet-cpp                3.25            py311h2fc9f9c_2    conda-forge
bzip2                     1.0.8                h68df207_7    conda-forge
c-ares                    1.32.3               h68df207_0    conda-forge
c-compiler                1.7.0                h31becfc_1    conda-forge
ca-certificates           2024.7.4             hcefe29a_0    conda-forge
cairo                     1.18.0               ha13f110_0    conda-forge
cartographer              2.0.0           lua54h0421452_20    conda-forge
catkin_pkg                1.0.0              pyhd8ed1ab_0    conda-forge
catkin_tools              0.9.4              pyhd8ed1ab_0    conda-forge
ceres-solver              2.2.0                h45b26fb_1    conda-forge
certifi                   2024.7.4           pyhd8ed1ab_0    conda-forge
cffi                      1.16.0          py311h7963103_0    conda-forge
cfitsio                   4.3.1                hf28c5f1_0    conda-forge
chrpath                   0.16              hf897c2e_1002    conda-forge
cmake                     3.28.3               hef020d8_0    conda-forge
colcon-argcomplete        0.3.3              pyhd8ed1ab_0    conda-forge
colcon-bash               0.5.0              pyhd8ed1ab_0    conda-forge
colcon-cd                 0.1.1              pyhd8ed1ab_0    conda-forge
colcon-cmake              0.2.28             pyhd8ed1ab_0    conda-forge
colcon-common-extensions  0.3.0           py311hec3470c_1    conda-forge
colcon-core               0.17.1             pyhd8ed1ab_0    conda-forge
colcon-defaults           0.2.8              pyhd8ed1ab_0    conda-forge
colcon-devtools           0.3.0              pyhd8ed1ab_0    conda-forge
colcon-library-path       0.2.1                      py_0    conda-forge
colcon-metadata           0.2.5                      py_0    conda-forge
colcon-output             0.2.13             pyhd8ed1ab_0    conda-forge
colcon-package-information 0.4.0              pyhd8ed1ab_0    conda-forge
colcon-package-selection  0.2.10                     py_0    conda-forge
colcon-parallel-executor  0.2.4                      py_0    conda-forge
colcon-pkg-config         0.1.0                      py_0    conda-forge
colcon-powershell         0.4.0              pyhd8ed1ab_0    conda-forge
colcon-python-setup-py    0.2.7                      py_0    conda-forge
colcon-recursive-crawl    0.2.3              pyhd8ed1ab_0    conda-forge
colcon-ros                0.5.0              pyhd8ed1ab_0    conda-forge
colcon-test-result        0.3.8                      py_0    conda-forge
colcon-zsh                0.5.0              pyhd8ed1ab_0    conda-forge
colorama                  0.4.6              pyhd8ed1ab_0    conda-forge
coloredlogs               15.0.1             pyhd8ed1ab_3    conda-forge
compilers                 1.7.0                h8af1aa0_1    conda-forge
conda-bash-completion     1.7                  h8af1aa0_1    conda-forge
console_bridge            1.0.2                hdd96247_1    conda-forge
contourpy                 1.2.1           py311h098ece5_0    conda-forge
coreutils                 9.5                  h31becfc_0    conda-forge
coverage                  7.6.0           py311h323e239_0    conda-forge
cppcheck                  2.14.2          py311h3ce5689_0    conda-forge
cppzmq                    4.10.0               hf1bdad7_1    conda-forge
cryptography              43.0.0          py311h0290c5f_0    conda-forge
cxx-compiler              1.7.0                h2a328a1_1    conda-forge
cycler                    0.12.1             pyhd8ed1ab_0    conda-forge
dartsim                   6.13.2               haa1888c_1    conda-forge
dav1d                     1.2.1                h31becfc_0    conda-forge
dbus                      1.13.6               h12b9eeb_3    conda-forge
distlib                   0.3.8              pyhd8ed1ab_0    conda-forge
distro                    1.9.0              pyhd8ed1ab_0    conda-forge
docutils                  0.21.2             pyhd8ed1ab_0    conda-forge
double-conversion         3.3.0                h2f0025b_0    conda-forge
eigen                     3.4.0                h2a328a1_0    conda-forge
elfutils                  0.189                h682c91b_1    conda-forge
empy                      3.3.4              pyh9f0ad1d_1    conda-forge
exceptiongroup            1.2.2              pyhd8ed1ab_0    conda-forge
expat                     2.5.0                hd600fc2_1    conda-forge
fcl                       0.7.0                h31587c3_4    conda-forge
ffmpeg                    6.1.1           gpl_hd8c5532_104    conda-forge
flake8                    7.1.0              pyhd8ed1ab_0    conda-forge
flann                     1.9.2                hca413ba_0    conda-forge
fmt                       10.2.1               h2a328a1_0    conda-forge
font-ttf-dejavu-sans-mono 2.37                 hab24e00_0    conda-forge
font-ttf-inconsolata      3.000                h77eed37_0    conda-forge
font-ttf-source-code-pro  2.038                h77eed37_0    conda-forge
font-ttf-ubuntu           0.83                 h77eed37_2    conda-forge
fontconfig                2.14.2               ha9a116f_0    conda-forge
fonts-conda-ecosystem     1                             0    conda-forge
fonts-conda-forge         1                             0    conda-forge
fonttools                 4.53.1          py311hf4892ed_0    conda-forge
foonathan-memory          0.7.2                h4de3ea5_1    conda-forge
fortran-compiler          1.7.0                h7048d53_1    conda-forge
freeglut                  3.2.2                hf4b6fbe_2    conda-forge
freeimage                 3.18.0              h57e7d35_20    conda-forge
freetype                  2.12.1               hf0a5ef3_2    conda-forge
freexl                    2.0.0                h5428426_0    conda-forge
fribidi                   1.0.10               hb9de7d4_0    conda-forge
frozenlist                1.4.1           py311hcd402e7_0    conda-forge
gazebo                    11.14.0              hf1b5139_7    conda-forge
gcc                       12.4.0               h7e62973_0    conda-forge
gcc_impl_linux-aarch64    12.4.0               hfb8d6db_0    conda-forge
gcc_linux-aarch64         12.4.0               heb3b579_0    conda-forge
gdk-pixbuf                2.42.10              h1db8359_5    conda-forge
geos                      3.12.1               h2f0025b_0    conda-forge
geotiff                   1.7.1               h3e58e51_15    conda-forge
gettext                   0.22.5               h2f0025b_2    conda-forge
gettext-tools             0.22.5               h2f0025b_2    conda-forge
gflags                    2.2.2             h54f1f3f_1004    conda-forge
gfortran                  12.4.0               h7e62973_0    conda-forge
gfortran_impl_linux-aarch64 12.4.0               h38ad816_0    conda-forge
gfortran_linux-aarch64    12.4.0               hb03c106_0    conda-forge
ghostscript               10.03.1              h2f0025b_0    conda-forge
giflib                    5.2.2                h31becfc_0    conda-forge
gl2ps                     1.4.2                hdf53a3c_0    conda-forge
glew                      2.1.0                h01db608_2    conda-forge
glib                      2.78.4               hd84c7bf_0    conda-forge
glib-tools                2.78.4               hd84c7bf_0    conda-forge
glog                      0.6.0                h8ab10f1_0    conda-forge
gmock                     1.14.0               h8af1aa0_2    conda-forge
gmp                       6.3.0                h0a1ffab_2    conda-forge
gnuplot                   5.4.8                h1fafa18_0    conda-forge
gnutls                    3.7.9                hb309da9_0    conda-forge
graphicsmagick            1.3.43               h18bc9f7_0    conda-forge
graphite2                 1.3.13            h2f0025b_1003    conda-forge
graphviz                  9.0.0                h65e8cce_1    conda-forge
gst-plugins-base          1.22.9               h6d82d15_0    conda-forge
gstreamer                 1.22.9               hed71854_0    conda-forge
gtest                     1.14.0               h70be974_2    conda-forge
gtk2                      2.24.33              h0d7db29_4    conda-forge
gts                       0.7.6                he293c15_4    conda-forge
gxx                       12.4.0               h7e62973_0    conda-forge
gxx_impl_linux-aarch64    12.4.0               h2df859d_0    conda-forge
gxx_linux-aarch64         12.4.0               h3f57e68_0    conda-forge
harfbuzz                  8.3.0                hebeb849_0    conda-forge
hdf4                      4.2.15               hb6ba311_7    conda-forge
hdf5                      1.14.3          nompi_hd1676c9_105    conda-forge
humanfriendly             10.0               pyhd8ed1ab_6    conda-forge
icu                       73.2                 h787c7f5_0    conda-forge
idna                      3.7                pyhd8ed1ab_0    conda-forge
imath                     3.1.11               hd84c7bf_0    conda-forge
importlib-metadata        8.2.0              pyha770c72_0    conda-forge
importlib_resources       6.4.0              pyhd8ed1ab_0    conda-forge
iniconfig                 2.0.0              pyhd8ed1ab_0    conda-forge
jasper                    4.2.4                ha25e7e8_0    conda-forge
json-c                    0.17                 hf9262ea_1    conda-forge
jsoncpp                   1.9.5                hd62202e_1    conda-forge
jxrlib                    1.1                  h31becfc_3    conda-forge
kealib                    1.5.3                h8e54105_1    conda-forge
kernel-headers_linux-aarch64 4.18.0              h5b4a56d_16    conda-forge
keyutils                  1.6.1                h4e544f5_0    conda-forge
kiwisolver                1.4.5           py311h0d5d7b0_1    conda-forge
krb5                      1.21.3               h50a48e9_0    conda-forge
lame                      3.100             h4e544f5_1003    conda-forge
lark-parser               0.12.0             pyhd8ed1ab_0    conda-forge
lcms2                     2.16                 h922389a_0    conda-forge
ld_impl_linux-aarch64     2.40                 h9fc2d93_7    conda-forge
lerc                      4.0.0                h4de3ea5_0    conda-forge
libabseil                 20230802.1      cxx17_h2f0025b_0    conda-forge
libacl                    2.3.2                h883460d_0    conda-forge
libaec                    1.1.3                h2f0025b_0    conda-forge
libarchive                3.7.4                h2c0effa_0    conda-forge
libasprintf               0.22.5               h7b6a552_2    conda-forge
libasprintf-devel         0.22.5               h7b6a552_2    conda-forge
libass                    0.17.1               h36b5d3b_1    conda-forge
libblas                   3.9.0           23_linuxaarch64_openblas    conda-forge
libboost                  1.82.0               h133f18d_6    conda-forge
libboost-devel            1.82.0               h37bb5a9_6    conda-forge
libboost-headers          1.82.0               h8af1aa0_6    conda-forge
libboost-python           1.82.0          py311hec5c23b_6    conda-forge
libboost-python-devel     1.82.0          py311h37d12f8_6    conda-forge
libbrotlicommon           1.1.0                h31becfc_1    conda-forge
libbrotlidec              1.1.0                h31becfc_1    conda-forge
libbrotlienc              1.1.0                h31becfc_1    conda-forge
libcap                    2.69                 h883460d_0    conda-forge
libcblas                  3.9.0           23_linuxaarch64_openblas    conda-forge
libccd-double             2.1                  h2f0025b_3    conda-forge
libclang                  15.0.7          default_hb368394_5    conda-forge
libclang13                15.0.7          default_hf9b4efe_5    conda-forge
libcrc32c                 1.1.2                h01db608_0    conda-forge
libcups                   2.3.3                h405e4a8_4    conda-forge
libcurl                   8.8.0                h4e8248e_1    conda-forge
libdeflate                1.19                 h31becfc_0    conda-forge
libedit                   3.1.20191231         he28a2e2_2    conda-forge
libev                     4.33                 h31becfc_2    conda-forge
libevent                  2.1.12               h4ba1bb4_1    conda-forge
libexpat                  2.5.0                hd600fc2_1    conda-forge
libffi                    3.4.2                h3557bc0_5    conda-forge
libflac                   1.4.3                h2f0025b_0    conda-forge
libgcc-devel_linux-aarch64 12.4.0             h7b3af7c_100    conda-forge
libgcc-ng                 14.1.0               he277a41_0    conda-forge
libgcrypt                 1.11.0               h68df207_1    conda-forge
libgd                     2.3.3                hcd22fd5_9    conda-forge
libgdal                   3.8.4                h79c3f81_0    conda-forge
libgettextpo              0.22.5               h2f0025b_2    conda-forge
libgettextpo-devel        0.22.5               h2f0025b_2    conda-forge
libgfortran-ng            14.1.0               he9431aa_0    conda-forge
libgfortran5              14.1.0               h9420597_0    conda-forge
libglib                   2.78.4               h311d5f7_0    conda-forge
libglu                    9.0.0             hf4b6fbe_1003    conda-forge
libgomp                   14.1.0               he277a41_0    conda-forge
libgoogle-cloud           2.21.0               h7d2b840_1    conda-forge
libgoogle-cloud-storage   2.21.0               hdb39181_1    conda-forge
libgpg-error              1.50                 hb13efb6_0    conda-forge
libgrpc                   1.60.1               heeb7df3_0    conda-forge
libhwloc                  2.11.1          default_h3030c0e_1000    conda-forge
libiconv                  1.17                 h31becfc_2    conda-forge
libidn2                   2.3.7                h31becfc_0    conda-forge
libignition-cmake2        2.17.2               h0a1ffab_0    conda-forge
libignition-common3       3.15.1               hcd524ad_3    conda-forge
libignition-fuel-tools4   4.6.0                h87fe794_7    conda-forge
libignition-math6         6.15.1          py311h41a1a96_1    conda-forge
libignition-msgs5         5.11.0               h224387d_7    conda-forge
libignition-tools1        1.5.0                h184faee_3    conda-forge
libignition-transport8    8.4.0                hbb8f47e_9    conda-forge
libjpeg-turbo             3.0.0                h31becfc_1    conda-forge
libkml                    1.3.0             h7d16752_1018    conda-forge
liblapack                 3.9.0           23_linuxaarch64_openblas    conda-forge
liblapacke                3.9.0           23_linuxaarch64_openblas    conda-forge
libllvm15                 15.0.7               hb4f23b0_4    conda-forge
libmicrohttpd             0.9.77               h580adf7_0    conda-forge
libnetcdf                 4.9.2           nompi_h9180261_114    conda-forge
libnghttp2                1.58.0               hb0e430d_1    conda-forge
libnsl                    2.0.1                h31becfc_0    conda-forge
libode                    0.16.2          py311h8715677_14    conda-forge
libogg                    1.3.5                h0b9eccb_0    conda-forge
libopenblas               0.3.27          pthreads_h076ed1e_1    conda-forge
libopencv                 4.9.0           py311h5435783_7    conda-forge
libopenvino               2023.3.0             h3e0449b_1    conda-forge
libopenvino-arm-cpu-plugin 2023.3.0             h3e0449b_1    conda-forge
libopenvino-auto-batch-plugin 2023.3.0             hd429f41_1    conda-forge
libopenvino-auto-plugin   2023.3.0             hd429f41_1    conda-forge
libopenvino-hetero-plugin 2023.3.0             hc6dd956_1    conda-forge
libopenvino-ir-frontend   2023.3.0             hc6dd956_1    conda-forge
libopenvino-onnx-frontend 2023.3.0             hb0b24c1_1    conda-forge
libopenvino-paddle-frontend 2023.3.0             hb0b24c1_1    conda-forge
libopenvino-pytorch-frontend 2023.3.0             h2f0025b_1    conda-forge
libopenvino-tensorflow-frontend 2023.3.0             h5dc61ae_1    conda-forge
libopenvino-tensorflow-lite-frontend 2023.3.0             h2f0025b_1    conda-forge
libopus                   1.3.1                hf897c2e_1    conda-forge
libpng                    1.6.43               h194ca79_0    conda-forge
libpq                     16.3                 hcf0348d_0    conda-forge
libprotobuf               4.25.1               h87e877f_2    conda-forge
libraw                    0.21.1               hb6ba311_2    conda-forge
libre2-11                 2023.09.01           hf48c5ca_1    conda-forge
librsvg                   2.56.3               h4341b47_1    conda-forge
librttopo                 1.1.0               hd8968fb_15    conda-forge
libsanitizer              12.4.0               h469570c_0    conda-forge
libsdformat               9.8.0                h81027c5_6    conda-forge
libsndfile                1.2.2                h79657aa_1    conda-forge
libsodium                 1.0.18               hb9de7d4_1    conda-forge
libspatialite             5.1.0                h896d346_4    conda-forge
libsqlite                 3.46.0               hf51ef55_0    conda-forge
libssh2                   1.11.0               h492db2e_0    conda-forge
libstdcxx-devel_linux-aarch64 12.4.0             h7b3af7c_100    conda-forge
libstdcxx-ng              14.1.0               h3f4de04_0    conda-forge
libsystemd0               255                  h91e93f8_1    conda-forge
libtar                    1.2.20            hf897c2e_1004    conda-forge
libtasn1                  4.19.0               h4e544f5_0    conda-forge
libtheora                 1.1.1             h68df207_1006    conda-forge
libtiff                   4.6.0                h1708d11_2    conda-forge
libudev1                  255                  h31becfc_1    conda-forge
libunistring              0.9.10               hf897c2e_0    conda-forge
libusb                    1.0.27             hfa5f0b2_100    conda-forge
libuuid                   2.38.1               hb4cce97_0    conda-forge
libuv                     1.48.0               h31becfc_0    conda-forge
libvorbis                 1.3.7                h01db608_0    conda-forge
libvpx                    1.13.1               h2f0025b_0    conda-forge
libwebp                   1.4.0                h8b4e01b_0    conda-forge
libwebp-base              1.4.0                h31becfc_0    conda-forge
libxcb                    1.15                 h2a766a3_0    conda-forge
libxcrypt                 4.4.36               h31becfc_1    conda-forge
libxkbcommon              1.7.0                h2555907_0    conda-forge
libxml2                   2.12.7               h49dc7a2_1    conda-forge
libxslt                   1.1.39               h1cc9640_0    conda-forge
libzip                    1.10.1               h4156a30_3    conda-forge
libzlib                   1.2.13               h68df207_6    conda-forge
loguru                    0.7.2           py311hfecb2dc_1    conda-forge
lua                       5.4.6                h6e35974_1    conda-forge
lxml                      5.2.2           py311h8f0c70e_0    conda-forge
lz4-c                     1.9.4                hd600fc2_0    conda-forge
lzo                       2.10              h31becfc_1001    conda-forge
make                      4.3                  h309ac5b_1    conda-forge
mamba-bash-completion     1.0                  h8af1aa0_1    conda-forge
matplotlib-base           3.9.1           py311ha1793d2_0    conda-forge
mccabe                    0.7.0              pyhd8ed1ab_0    conda-forge
metis                     5.1.0             h2f0025b_1007    conda-forge
minizip                   4.0.6                h8bbf78b_0    conda-forge
mpfr                      4.2.1                ha2d0fc4_1    conda-forge
mpg123                    1.32.6               h2f0025b_0    conda-forge
msgpack-python            1.0.8           py311hdc7ef93_0    conda-forge
multidict                 6.0.5           py311hcd402e7_0    conda-forge
munkres                   1.1.4              pyh9f0ad1d_0    conda-forge
mysql-common              8.0.33               hb6794ad_6    conda-forge
mysql-libs                8.0.33               hf629957_6    conda-forge
ncurses                   6.5                  h0425590_0    conda-forge
netifaces                 0.11.0          py311hcd402e7_2    conda-forge
nettle                    3.9.1                h9d1147b_0    conda-forge
ninja                     1.12.1               h70be974_0    conda-forge
nlohmann_json             3.11.3               h2f0025b_0    conda-forge
nspr                      4.35                 h4de3ea5_0    conda-forge
nss                       3.100                h8c4e863_0    conda-forge
numpy                     1.26.4          py311h69ead2a_0    conda-forge
octomap                   1.9.8                hdd96247_0    conda-forge
ogre                      1.10.12.1            h70aca81_1    conda-forge
ompl                      1.5.2           py311h85fea53_7    conda-forge
openal-soft               1.23.1               h2a328a1_0    conda-forge
openexr                   3.2.2                hdf561d4_1    conda-forge
openh264                  2.4.1                h2f0025b_0    conda-forge
openjpeg                  2.5.2                h0d9d63b_0    conda-forge
openssl                   3.3.1                h68df207_2    conda-forge
orocos-kdl                1.5.1                h2f0025b_5    conda-forge
osrf_pycommon             0.2.1              pyhd8ed1ab_0    conda-forge
p11-kit                   0.24.1               h9f2702f_0    conda-forge
packaging                 24.1               pyhd8ed1ab_0    conda-forge
pango                     1.52.1               h11ef544_0    conda-forge
pcl                       1.13.1               hce2f738_3    conda-forge
pcre                      8.45                 h01db608_0    conda-forge
pcre2                     10.42                hd0f9c67_0    conda-forge
pep517                    0.13.0             pyhd8ed1ab_0    conda-forge
pillow                    10.3.0          py311h26f1aac_0    conda-forge
pip                       24.0               pyhd8ed1ab_0    conda-forge
pixman                    0.43.4               h2f0025b_0    conda-forge
pkg-config                0.29.2            hb9de7d4_1008    conda-forge
pluggy                    1.5.0              pyhd8ed1ab_0    conda-forge
ply                       3.11               pyhd8ed1ab_2    conda-forge
poppler                   24.02.0              h3cd87ed_0    conda-forge
poppler-data              0.4.12               hd8ed1ab_0    conda-forge
postgresql                16.3                 h2294c5c_0    conda-forge
proj                      9.3.1                h7b42f86_0    conda-forge
psutil                    6.0.0           py311hf4892ed_0    conda-forge
pthread-stubs             0.4               hb9de7d4_1001    conda-forge
pugixml                   1.14                 h2f0025b_0    conda-forge
pulseaudio-client         16.1                 h729494f_5    conda-forge
py-opencv                 4.9.0           py311h63cc119_7    conda-forge
pybind11                  2.13.1          py311hdc7ef93_0    conda-forge
pybind11-abi              4                    hd8ed1ab_3    conda-forge
pybind11-global           2.13.1          py311hdc7ef93_0    conda-forge
pybullet                  3.25            py311h2fc9f9c_2    conda-forge
pycairo                   1.26.1          py311h43cccfa_0    conda-forge
pycodestyle               2.12.0             pyhd8ed1ab_0    conda-forge
pycparser                 2.22               pyhd8ed1ab_0    conda-forge
pydocstyle                6.3.0              pyhd8ed1ab_0    conda-forge
pydot                     3.0.1           py311hec3470c_0    conda-forge
pyflakes                  3.2.0              pyhd8ed1ab_0    conda-forge
pygments                  2.18.0             pyhd8ed1ab_0    conda-forge
pyparsing                 3.1.2              pyhd8ed1ab_0    conda-forge
pyqt                      5.15.9          py311hc287a7b_5    conda-forge
pyqt-builder              1.15.4             pyhd8ed1ab_0    conda-forge
pyqt5-sip                 12.12.2         py311h8715677_5    conda-forge
pytest                    8.3.2              pyhd8ed1ab_0    conda-forge
pytest-cov                5.0.0              pyhd8ed1ab_0    conda-forge
pytest-repeat             0.9.2              pyhd8ed1ab_0    conda-forge
pytest-rerunfailures      14.0               pyhd8ed1ab_0    conda-forge
python                    3.11.8          h43d1f9e_0_cpython    conda-forge
python-dateutil           2.9.0              pyhd8ed1ab_0    conda-forge
python_abi                3.11                    4_cp311    conda-forge
pyyaml                    6.0.1           py311hcd402e7_1    conda-forge
qhull                     2020.2               h70be974_5    conda-forge
qt-main                   5.15.8              h5992497_18    conda-forge
qwt                       6.2.0                h68c53dc_6    conda-forge
re2                       2023.09.01           h9caee61_1    conda-forge
readline                  8.2                  h8fc344f_1    conda-forge
rhash                     1.4.4                h31becfc_0    conda-forge
ros-humble-action-msgs    1.2.1           py311h7640da0_4    robostack-staging
ros-humble-action-tutorials-cpp 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-action-tutorials-interfaces 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-action-tutorials-py 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-actionlib-msgs 4.2.3           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake    1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-auto 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-copyright 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-core 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-cppcheck 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-cpplint 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-definitions 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-dependencies 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-include-directories 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-interfaces 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-libraries 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-link-flags 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-export-targets 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-flake8 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-gen-version-h 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-gmock 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-gtest 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-include-directories 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-libraries 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-lint-cmake 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-pep257 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-pytest 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-python 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-ros 0.10.0          py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-target-dependencies 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-test 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-uncrustify 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-version 1.3.7           py311h7640da0_4    robostack-staging
ros-humble-ament-cmake-xmllint 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-copyright 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cppcheck 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-cpplint  0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-flake8   0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-index-cpp 1.4.0           py311h7640da0_4    robostack-staging
ros-humble-ament-index-python 1.4.0           py311h7640da0_4    robostack-staging
ros-humble-ament-lint     0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-lint-auto 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-lint-cmake 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-lint-common 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-package  0.14.0          py311h7640da0_4    robostack-staging
ros-humble-ament-pep257   0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-uncrustify 0.12.10         py311h7640da0_4    robostack-staging
ros-humble-ament-xmllint  0.12.10         py311h7640da0_4    robostack-staging
ros-humble-angles         1.15.0          py311h7640da0_4    robostack-staging
ros-humble-backward-ros   1.0.2           py311hefb7d5a_4    robostack-staging
ros-humble-behaviortree-cpp-v3 3.8.6           py311h30e1c4c_4    robostack-staging
ros-humble-bond           3.0.2           py311h7640da0_4    robostack-staging
ros-humble-bondcpp        3.0.2           py311h95a05d6_4    robostack-staging
ros-humble-builtin-interfaces 1.2.1           py311h7640da0_4    robostack-staging
ros-humble-camera-calibration-parsers 3.1.8           py311h7640da0_4    robostack-staging
ros-humble-camera-info-manager 3.1.8           py311h7640da0_4    robostack-staging
ros-humble-cartographer-ros 2.0.9000        py311h24debb8_4    robostack-staging
ros-humble-cartographer-ros-msgs 2.0.9000        py311h7640da0_4    robostack-staging
ros-humble-class-loader   2.2.0           py311h299a199_4    robostack-staging
ros-humble-common-interfaces 4.2.3           py311h7640da0_4    robostack-staging
ros-humble-composition    0.20.3          py311h7640da0_4    robostack-staging
ros-humble-composition-interfaces 1.2.1           py311h7640da0_4    robostack-staging
ros-humble-console-bridge-vendor 1.4.1           py311h299a199_4    robostack-staging
ros-humble-control-msgs   4.4.0           py311h7640da0_4    robostack-staging
ros-humble-controller-interface 2.38.0          py311h7640da0_4    robostack-staging
ros-humble-controller-manager 2.38.0          py311h7640da0_4    robostack-staging
ros-humble-controller-manager-msgs 2.38.0          py311h7640da0_4    robostack-staging
ros-humble-costmap-queue  1.1.13          py311h7640da0_4    robostack-staging
ros-humble-cv-bridge      3.2.1           py311ha4c4da5_4    robostack-staging
ros-humble-cyclonedds     0.10.4          py311h69d745b_4    robostack-staging
ros-humble-demo-nodes-cpp 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-demo-nodes-cpp-native 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-demo-nodes-py  0.20.3          py311h7640da0_4    robostack-staging
ros-humble-depthimage-to-laserscan 2.5.1           py311ha4c4da5_4    robostack-staging
ros-humble-desktop        0.10.0          py311h7640da0_4    robostack-staging
ros-humble-diagnostic-msgs 4.2.3           py311h7640da0_4    robostack-staging
ros-humble-diagnostic-updater 3.1.2           py311h7640da0_4    robostack-staging
ros-humble-domain-coordinator 0.10.0          py311h7640da0_4    robostack-staging
ros-humble-dummy-map-server 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-dummy-robot-bringup 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-dummy-sensors  0.20.3          py311h7640da0_4    robostack-staging
ros-humble-dwb-core       1.1.13          py311h7640da0_4    robostack-staging
ros-humble-dwb-critics    1.1.13          py311h7640da0_4    robostack-staging
ros-humble-dwb-msgs       1.1.13          py311h7640da0_4    robostack-staging
ros-humble-dwb-plugins    1.1.13          py311h7640da0_4    robostack-staging
ros-humble-eigen3-cmake-module 0.1.1           py311h7640da0_4    robostack-staging
ros-humble-example-interfaces 0.9.3           py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-action-client 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-action-server 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-client 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-composition 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-publisher 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-service 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-subscriber 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-minimal-timer 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclcpp-multithreaded-executor 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-executors 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-minimal-action-client 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-minimal-action-server 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-minimal-client 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-minimal-publisher 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-minimal-service 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-examples-rclpy-minimal-subscriber 0.15.1          py311h7640da0_4    robostack-staging
ros-humble-fastcdr        1.0.24          py311h7640da0_4    robostack-staging
ros-humble-fastrtps       2.6.7           py311h645e75a_4    robostack-staging
ros-humble-fastrtps-cmake-module 2.2.2           py311h7640da0_4    robostack-staging
ros-humble-foonathan-memory-vendor 1.2.0           py311h7640da0_4    robostack-staging
ros-humble-gazebo-dev     3.7.0           py311h400097b_4    robostack-staging
ros-humble-gazebo-msgs    3.7.0           py311h7640da0_4    robostack-staging
ros-humble-gazebo-plugins 3.7.0           py311h7640da0_4    robostack-staging
ros-humble-gazebo-ros     3.7.0           py311h7640da0_4    robostack-staging
ros-humble-gazebo-ros-pkgs 3.7.0           py311h7640da0_4    robostack-staging
ros-humble-gazebo-ros2-control 0.4.6           py311h7640da0_4    robostack-staging
ros-humble-geometry-msgs  4.2.3           py311h7640da0_4    robostack-staging
ros-humble-geometry2      0.25.5          py311h7640da0_4    robostack-staging
ros-humble-gmock-vendor   1.10.9004       py311h7640da0_4    robostack-staging
ros-humble-gtest-vendor   1.10.9004       py311h7640da0_4    robostack-staging
ros-humble-hardware-interface 2.38.0          py311h7640da0_4    robostack-staging
ros-humble-iceoryx-binding-c 2.0.5           py311h7640da0_4    robostack-staging
ros-humble-iceoryx-hoofs  2.0.5           py311h7640da0_4    robostack-staging
ros-humble-iceoryx-posh   2.0.5           py311h7640da0_4    robostack-staging
ros-humble-ignition-cmake2-vendor 0.0.2           py311ha2a2c18_4    robostack-staging
ros-humble-ignition-math6-vendor 0.0.2           py311h7640da0_4    robostack-staging
ros-humble-image-geometry 3.2.1           py311ha4c4da5_4    robostack-staging
ros-humble-image-tools    0.20.3          py311ha4c4da5_4    robostack-staging
ros-humble-image-transport 3.1.8           py311h7640da0_4    robostack-staging
ros-humble-interactive-markers 2.3.2           py311h7640da0_4    robostack-staging
ros-humble-intra-process-demo 0.20.3          py311ha4c4da5_4    robostack-staging
ros-humble-joy            3.3.0           py311h7640da0_4    robostack-staging
ros-humble-kdl-parser     2.6.4           py311h7640da0_4    robostack-staging
ros-humble-keyboard-handler 0.0.5           py311h7640da0_4    robostack-staging
ros-humble-laser-geometry 2.4.0           py311h7640da0_4    robostack-staging
ros-humble-launch         1.0.4           py311h7640da0_4    robostack-staging
ros-humble-launch-ros     0.19.7          py311h7640da0_4    robostack-staging
ros-humble-launch-testing 1.0.4           py311h7640da0_4    robostack-staging
ros-humble-launch-testing-ament-cmake 1.0.4           py311h7640da0_4    robostack-staging
ros-humble-launch-testing-ros 0.19.7          py311h7640da0_4    robostack-staging
ros-humble-launch-xml     1.0.4           py311h7640da0_4    robostack-staging
ros-humble-launch-yaml    1.0.4           py311h7640da0_4    robostack-staging
ros-humble-libcurl-vendor 3.1.1           py311h8b96f46_4    robostack-staging
ros-humble-libstatistics-collector 1.3.1           py311h7640da0_4    robostack-staging
ros-humble-libyaml-vendor 1.2.2           py311h7640da0_4    robostack-staging
ros-humble-lifecycle      0.20.3          py311h7640da0_4    robostack-staging
ros-humble-lifecycle-msgs 1.2.1           py311h7640da0_4    robostack-staging
ros-humble-logging-demo   0.20.3          py311h7640da0_4    robostack-staging
ros-humble-map-msgs       2.1.0           py311h7640da0_4    robostack-staging
ros-humble-message-filters 4.3.3           py311h7640da0_4    robostack-staging
ros-humble-nav-2d-msgs    1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav-2d-utils   1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav-msgs       4.2.3           py311h7640da0_4    robostack-staging
ros-humble-nav2-amcl      1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-behavior-tree 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-behaviors 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-bt-navigator 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-collision-monitor 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-common    1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-constrained-smoother 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-controller 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-core      1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-costmap-2d 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-dwb-controller 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-lifecycle-manager 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-map-server 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-mppi-controller 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-msgs      1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-navfn-planner 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-planner   1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-regulated-pure-pursuit-controller 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-rotation-shim-controller 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-rviz-plugins 1.1.13          py311hdb71661_4    robostack-staging
ros-humble-nav2-simple-commander 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-smac-planner 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-smoother  1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-theta-star-planner 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-util      1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-velocity-smoother 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-voxel-grid 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-nav2-waypoint-follower 1.1.13          py311h7640da0_4    robostack-staging
ros-humble-navigation2    1.1.13          py311h7640da0_4    robostack-staging
ros-humble-ompl           1.6.0           py311hb70a8ee_4    robostack-staging
ros-humble-orocos-kdl-vendor 0.2.5           py311h7640da0_4    robostack-staging
ros-humble-osrf-pycommon  2.0.2           py311h7640da0_4    robostack-staging
ros-humble-pcl-conversions 2.4.0           py311h0384812_4    robostack-staging
ros-humble-pcl-msgs       1.0.0           py311h7640da0_4    robostack-staging
ros-humble-pendulum-control 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-pendulum-msgs  0.20.3          py311h7640da0_4    robostack-staging
ros-humble-pluginlib      5.1.0           py311h7640da0_4    robostack-staging
ros-humble-pybind11-vendor 2.4.2           py311h7640da0_4    robostack-staging
ros-humble-python-cmake-module 0.10.0          py311h7640da0_4    robostack-staging
ros-humble-python-qt-binding 1.1.2           py311h0197973_4    robostack-staging
ros-humble-qt-dotgraph    2.2.3           py311h7640da0_4    robostack-staging
ros-humble-qt-gui         2.2.3           py311h0197973_4    robostack-staging
ros-humble-qt-gui-cpp     2.2.3           py311hdb71661_4    robostack-staging
ros-humble-qt-gui-py-common 2.2.3           py311h7640da0_4    robostack-staging
ros-humble-quality-of-service-demo-cpp 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-quality-of-service-demo-py 0.20.3          py311h7640da0_4    robostack-staging
ros-humble-rcl            5.3.7           py311h7640da0_4    robostack-staging
ros-humble-rcl-action     5.3.7           py311h7640da0_4    robostack-staging
ros-humble-rcl-interfaces 1.2.1           py311h7640da0_4    robostack-staging
ros-humble-rcl-lifecycle  5.3.7           py311h7640da0_4    robostack-staging
ros-humble-rcl-logging-interface 2.3.1           py311h7640da0_4    robostack-staging
ros-humble-rcl-logging-spdlog 2.3.1           py311h26656cc_4    robostack-staging
ros-humble-rcl-yaml-param-parser 5.3.7           py311h7640da0_4    robostack-staging
ros-humble-rclcpp         16.0.8          py311h7640da0_4    robostack-staging
ros-humble-rclcpp-action  16.0.8          py311h7640da0_4    robostack-staging
ros-humble-rclcpp-components 16.0.8          py311h7640da0_4    robostack-staging
ros-humble-rclcpp-lifecycle 16.0.8          py311h7640da0_4    robostack-staging
ros-humble-rclpy          3.3.11          py311h7640da0_4    robostack-staging
ros-humble-rcpputils      2.4.1           py311h7640da0_4    robostack-staging
ros-humble-rcutils        5.1.4           py311h7640da0_4    robostack-staging
ros-humble-realtime-tools 2.5.0           py311h7640da0_4    robostack-staging
ros-humble-resource-retriever 3.1.1           py311h7640da0_4    robostack-staging
ros-humble-rmw            6.1.1           py311h7640da0_4    robostack-staging
ros-humble-rmw-connextdds 0.11.2          py311h7640da0_4    robostack-staging
ros-humble-rmw-connextdds-common 0.11.2          py311h7640da0_4    robostack-staging
ros-humble-rmw-cyclonedds-cpp 1.3.4           py311h7640da0_4    robostack-staging
ros-humble-rmw-dds-common 1.6.0           py311h7640da0_4    robostack-staging
ros-humble-rmw-fastrtps-cpp 6.2.6           py311h7640da0_4    robostack-staging
ros-humble-rmw-fastrtps-dynamic-cpp 6.2.6           py311h7640da0_4    robostack-staging
ros-humble-rmw-fastrtps-shared-cpp 6.2.6           py311h7640da0_4    robostack-staging
ros-humble-rmw-implementation 2.8.2           py311h7640da0_4    robostack-staging
ros-humble-rmw-implementation-cmake 6.1.1           py311h7640da0_4    robostack-staging
ros-humble-robot-state-publisher 3.0.3           py311h7640da0_4    robostack-staging
ros-humble-ros-base       0.10.0          py311h7640da0_4    robostack-staging
ros-humble-ros-core       0.10.0          py311h7640da0_4    robostack-staging
ros-humble-ros-environment 3.2.2           py311h7640da0_4    robostack-staging
ros-humble-ros-workspace  1.0.2           py311h7640da0_4    robostack-staging
ros-humble-ros2-control-test-assets 2.38.0          py311h7640da0_4    robostack-staging
ros-humble-ros2action     0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2bag        0.15.9          py311h7640da0_4    robostack-staging
ros-humble-ros2cli        0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2cli-common-extensions 0.1.1           py311h7640da0_4    robostack-staging
ros-humble-ros2component  0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2doctor     0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2interface  0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2launch     0.19.7          py311h7640da0_4    robostack-staging
ros-humble-ros2lifecycle  0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2multicast  0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2node       0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2param      0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2pkg        0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2run        0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2service    0.18.8          py311h7640da0_4    robostack-staging
ros-humble-ros2topic      0.18.8          py311h7640da0_4    robostack-staging
ros-humble-rosbag2        0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-compression 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-compression-zstd 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-cpp    0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-interfaces 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-py     0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-storage 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-storage-default-plugins 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosbag2-transport 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-rosgraph-msgs  1.2.1           py311h7640da0_4    robostack-staging
ros-humble-rosidl-adapter 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-cli     3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-cmake   3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-default-generators 1.2.0           py311h7640da0_4    robostack-staging
ros-humble-rosidl-default-runtime 1.2.0           py311h7640da0_4    robostack-staging
ros-humble-rosidl-generator-c 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-generator-cpp 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-generator-py 0.14.4          py311h7640da0_4    robostack-staging
ros-humble-rosidl-parser  3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-runtime-c 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-runtime-cpp 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-runtime-py 0.9.3           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-c 2.0.1           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-cpp 2.0.1           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-fastrtps-c 2.2.2           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-fastrtps-cpp 2.2.2           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-interface 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-introspection-c 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rosidl-typesupport-introspection-cpp 3.1.5           py311h7640da0_4    robostack-staging
ros-humble-rpyutils       0.2.1           py311h7640da0_4    robostack-staging
ros-humble-rqt-action     2.0.1           py311h7640da0_4    robostack-staging
ros-humble-rqt-bag        1.1.4           py311h7640da0_4    robostack-staging
ros-humble-rqt-bag-plugins 1.1.4           py311h7640da0_4    robostack-staging
ros-humble-rqt-common-plugins 1.2.0           py311h7640da0_4    robostack-staging
ros-humble-rqt-console    2.0.2           py311h7640da0_4    robostack-staging
ros-humble-rqt-graph      1.3.0           py311h7640da0_4    robostack-staging
ros-humble-rqt-gui        1.1.6           py311h7640da0_4    robostack-staging
ros-humble-rqt-gui-cpp    1.1.6           py311hdb71661_4    robostack-staging
ros-humble-rqt-gui-py     1.1.6           py311h7640da0_4    robostack-staging
ros-humble-rqt-image-view 1.2.0           py311hdb71661_4    robostack-staging
ros-humble-rqt-msg        1.2.0           py311h7640da0_4    robostack-staging
ros-humble-rqt-plot       1.1.2           py311h7640da0_4    robostack-staging
ros-humble-rqt-publisher  1.5.0           py311h7640da0_4    robostack-staging
ros-humble-rqt-py-common  1.1.6           py311hdb71661_4    robostack-staging
ros-humble-rqt-py-console 1.0.2           py311h7640da0_4    robostack-staging
ros-humble-rqt-reconfigure 1.1.2           py311h7640da0_4    robostack-staging
ros-humble-rqt-service-caller 1.0.5           py311h7640da0_4    robostack-staging
ros-humble-rqt-shell      1.0.2           py311h7640da0_4    robostack-staging
ros-humble-rqt-srv        1.0.3           py311h7640da0_4    robostack-staging
ros-humble-rqt-topic      1.5.0           py311h7640da0_4    robostack-staging
ros-humble-rti-connext-dds-cmake-module 0.11.2          py311h7640da0_4    robostack-staging
ros-humble-rttest         0.13.0          py311h7640da0_4    robostack-staging
ros-humble-rviz-assimp-vendor 11.2.10         py311he0991e2_4    robostack-staging
ros-humble-rviz-common    11.2.10         py311hdb71661_4    robostack-staging
ros-humble-rviz-default-plugins 11.2.10         py311hdb71661_4    robostack-staging
ros-humble-rviz-ogre-vendor 11.2.10         py311haa7855b_4    robostack-staging
ros-humble-rviz-rendering 11.2.10         py311h6317113_4    robostack-staging
ros-humble-rviz2          11.2.10         py311hdb71661_4    robostack-staging
ros-humble-sdl2-vendor    3.3.0           py311hebc38dc_4    robostack-staging
ros-humble-sensor-msgs    4.2.3           py311h7640da0_4    robostack-staging
ros-humble-sensor-msgs-py 4.2.3           py311h7640da0_4    robostack-staging
ros-humble-shape-msgs     4.2.3           py311h7640da0_4    robostack-staging
ros-humble-shared-queues-vendor 0.15.9          py311h7640da0_4    robostack-staging
ros-humble-slam-toolbox   2.6.8           py311h99f9ec8_4    robostack-staging
ros-humble-smclib         3.0.2           py311h7640da0_4    robostack-staging
ros-humble-spdlog-vendor  1.3.1           py311h26656cc_4    robostack-staging
ros-humble-sqlite3-vendor 0.15.9          py311h9db0711_4    robostack-staging
ros-humble-sros2          0.10.4          py311h7640da0_4    robostack-staging
ros-humble-sros2-cmake    0.10.4          py311h7640da0_4    robostack-staging
ros-humble-statistics-msgs 1.2.1           py311h7640da0_4    robostack-staging
ros-humble-std-msgs       4.2.3           py311h7640da0_4    robostack-staging
ros-humble-std-srvs       4.2.3           py311h7640da0_4    robostack-staging
ros-humble-stereo-msgs    4.2.3           py311h7640da0_4    robostack-staging
ros-humble-tango-icons-vendor 0.1.1           py311h7640da0_4    robostack-staging
ros-humble-teleop-twist-joy 2.4.5           py311h7640da0_4    robostack-staging
ros-humble-teleop-twist-keyboard 2.3.2           py311h7640da0_4    robostack-staging
ros-humble-tf2            0.25.5          py311h299a199_4    robostack-staging
ros-humble-tf2-bullet     0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-eigen      0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-eigen-kdl  0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-geometry-msgs 0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-kdl        0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-msgs       0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-py         0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-ros        0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-ros-py     0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-sensor-msgs 0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tf2-tools      0.25.5          py311h7640da0_4    robostack-staging
ros-humble-tinyxml-vendor 0.8.3           py311h7640da0_4    robostack-staging
ros-humble-tinyxml2-vendor 0.7.6           py311hc77849f_4    robostack-staging
ros-humble-tlsf           0.7.0           py311h7640da0_4    robostack-staging
ros-humble-tlsf-cpp       0.13.0          py311h7640da0_4    robostack-staging
ros-humble-topic-monitor  0.20.3          py311h7640da0_4    robostack-staging
ros-humble-tracetools     4.1.1           py311h7640da0_4    robostack-staging
ros-humble-trajectory-msgs 4.2.3           py311h7640da0_4    robostack-staging
ros-humble-turtlesim      1.4.2           py311hdb71661_4    robostack-staging
ros-humble-uncrustify-vendor 2.0.2           py311h7640da0_4    robostack-staging
ros-humble-unique-identifier-msgs 2.2.1           py311h7640da0_4    robostack-staging
ros-humble-urdf           2.6.0           py311h7640da0_4    robostack-staging
ros-humble-urdf-parser-plugin 2.6.0           py311h7640da0_4    robostack-staging
ros-humble-urdfdom        3.0.2           py311h299a199_4    robostack-staging
ros-humble-urdfdom-headers 1.0.6           py311h7640da0_4    robostack-staging
ros-humble-visualization-msgs 4.2.3           py311h7640da0_4    robostack-staging
ros-humble-yaml-cpp-vendor 8.0.2           py311h7640da0_4    robostack-staging
ros-humble-zstd-vendor    0.15.9          py311h592a65a_4    robostack-staging
ros2-distro-mutex         0.5.0                    humble    robostack-staging
rosdep                    0.24.0             pyhd8ed1ab_0    conda-forge
rosdistro                 0.9.0           py311hec3470c_1    conda-forge
rospkg                    1.5.1              pyhd8ed1ab_0    conda-forge
ruby                      3.2.2                hcdc5f17_1    conda-forge
s2n                       1.4.5                h5a25046_0    conda-forge
sdl2                      2.28.5               h4e7748e_0    conda-forge
setuptools                59.8.0          py311hec3470c_1    conda-forge
simbody                   3.7                  h43d9ae1_3    conda-forge
sip                       6.8.3           py311h1bf5055_0    conda-forge
six                       1.16.0             pyh6c4a22f_0    conda-forge
snappy                    1.1.10               h8d0c38d_1    conda-forge
snowballstemmer           2.2.0              pyhd8ed1ab_0    conda-forge
spdlog                    1.12.0               h6b8df57_2    conda-forge
sqlite                    3.46.0               hdc7ab3c_0    conda-forge
suitesparse               5.10.1               h852e1e7_3    conda-forge
svt-av1                   1.8.0                h2f0025b_0    conda-forge
sysroot_linux-aarch64     2.17                h5b4a56d_16    conda-forge
tbb                       2021.12.0            h70be974_3    conda-forge
tbb-devel                 2021.12.0            h5666d2e_3    conda-forge
tiledb                    2.20.1               h13462af_1    conda-forge
tinyxml                   2.6.2                hd62202e_2    conda-forge
tinyxml2                  10.0.0               h2f0025b_0    conda-forge
tk                        8.6.13               h194ca79_0    conda-forge
toml                      0.10.2             pyhd8ed1ab_0    conda-forge
tomli                     2.0.1              pyhd8ed1ab_0    conda-forge
tzcode                    2024a                h31becfc_0    conda-forge
tzdata                    2024a                h0c530f3_0    conda-forge
uncrustify                0.74.0               h4de3ea5_0    conda-forge
urdfdom                   4.0.0                h3cf2b7b_1    conda-forge
urdfdom_headers           1.1.1                h2a328a1_0    conda-forge
uriparser                 0.9.8                h0a1ffab_0    conda-forge
utfcpp                    4.0.4                h8af1aa0_0    conda-forge
vtk                       9.2.6           qt_py311h1234567_223    conda-forge
vtk-base                  9.2.6           qt_py311h1234567_223    conda-forge
vtk-io-ffmpeg             9.2.6           qt_py311h1234567_223    conda-forge
wheel                     0.43.0             pyhd8ed1ab_1    conda-forge
wslink                    2.1.1              pyhd8ed1ab_0    conda-forge
x264                      1!164.3095           h4e544f5_2    conda-forge
x265                      3.5                  hdd96247_3    conda-forge
xcb-util                  0.4.0                h31becfc_1    conda-forge
xcb-util-image            0.4.0                hcb25cf1_1    conda-forge
xcb-util-keysyms          0.4.0                hcb25cf1_1    conda-forge
xcb-util-renderutil       0.3.9                h31becfc_1    conda-forge
xcb-util-wm               0.4.1                hcb25cf1_1    conda-forge
xerces-c                  3.2.5                hf13c1fb_0    conda-forge
xkeyboard-config          2.42                 h68df207_0    conda-forge
xorg-fixesproto           5.0               h3557bc0_1002    conda-forge
xorg-inputproto           2.3.2             h3557bc0_1002    conda-forge
xorg-kbproto              1.0.7             h3557bc0_1002    conda-forge
xorg-libice               1.1.1                h7935292_0    conda-forge
xorg-libsm                1.2.4                h5a01bc2_0    conda-forge
xorg-libx11               1.8.9                h055a233_0    conda-forge
xorg-libxau               1.0.11               h31becfc_0    conda-forge
xorg-libxaw               1.0.14               hf897c2e_1    conda-forge
xorg-libxdmcp             1.1.3                h3557bc0_0    conda-forge
xorg-libxext              1.3.4                h2a766a3_2    conda-forge
xorg-libxfixes            5.0.3             h3557bc0_1004    conda-forge
xorg-libxi                1.7.10               h3557bc0_0    conda-forge
xorg-libxmu               1.1.3                h68df207_1    conda-forge
xorg-libxpm               3.5.17               h31becfc_0    conda-forge
xorg-libxrandr            1.5.2                hf897c2e_1    conda-forge
xorg-libxrender           0.9.11               h7935292_0    conda-forge
xorg-libxt                1.3.0                h7935292_1    conda-forge
xorg-randrproto           1.5.0             hf897c2e_1001    conda-forge
xorg-renderproto          0.11.1            h3557bc0_1002    conda-forge
xorg-xextproto            7.3.0             h2a766a3_1003    conda-forge
xorg-xf86vidmodeproto     2.3.1             hf897c2e_1002    conda-forge
xorg-xproto               7.0.31            h3557bc0_1007    conda-forge
xsimd                     13.0.0               h70be974_0    conda-forge
xtensor                   0.23.9               hd62202e_0    conda-forge
xtl                       0.7.7                h2a328a1_0    conda-forge
xz                        5.2.6                h9cdd2b7_0    conda-forge
yaml                      0.2.5                hf897c2e_2    conda-forge
yaml-cpp                  0.8.0                h2f0025b_0    conda-forge
yarl                      1.9.4           py311hcd402e7_0    conda-forge
zeromq                    4.3.5                h28faeed_4    conda-forge
zipp                      3.19.2             pyhd8ed1ab_0    conda-forge
zlib                      1.2.13               h68df207_6    conda-forge
zstd                      1.5.6                h02f22dd_0    conda-forge
zziplib                   0.13.69              hd8af866_1    conda-forge
```