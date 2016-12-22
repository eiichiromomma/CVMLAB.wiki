# ([[nvidia-docker]]) Setup

nvidia-dockerが使えるようになるまでの作業メモ

## 環境

* Ubuntu 16.04 LTS 64bit
* nVidia Geforce 1080

## Ubuntuの環境構築手順(CUDA)

Ubuntuを入れる。nvidiaのドライバを入れるまではオンボードVGAがあるならそっちを使っていた方がトラブル対処しやすい。

```bash
sudo apt install aptitude
sudo aptitude update
sudo aptitude upgrade
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install linux-headers-$(uname -r)
sudo apt-get install nvidia-367
sudo aptitude install ssh
sudo aptitude install mesa-common-dev
sudo aptitude install freeglut3-dev
```

ツール関係のインストール

```bash
sudo aptitude install chromium-browser
sudo aptitude install gnome-tweak-tool 
sudo aptitude install ntpdate
gnome-tweak-tool 
sudo aptitude install git python-pip vim fcitx-skk
LANG=C xdg-user-dirs-gtk-update 
```

CUDAのインストール。ファイルはnVidiaから拾ってくる(Ubuntuのdebファイル)
```bash
sudo dpkg -i cuda-repo-ubuntu1604-8-0-local_8.0.44-1_amd64.deb 
sudo aptitude update
sudo aptitude install cuda
```

nouveauの無効化
```bash
cd /etc/modprobe.d/
sudo vim blacklist-nouveau.conf
```
で中身を
```
blacklist nouveau
blacklist lbm-nouveau
options nouveau modeset=0
alias nouveau off
alias lbm-nouveau off
```
とする。
```bash
sudo vim blacklist-kms.conf
```
で中身を
```
options nouveau modeset=0
```
とする。
```bash
sudo update-initramfs -u
```

cuDnnの入手とインストール。CUDA同様にnVidiaから拾ってくる(要ログイン)
```bash
tar xvzf cudnn-8.0-linux-x64-v5.1.tgz 
sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64/
sudo cp cuda/include/cudnn.h /usr/local/cuda/include/
sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*
```

環境変数の設定

```bash
vim ~/.bashrc
```
で最後に

```
export PATH=/usr/local/nvidia/bin:/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/nvidia/lib:/usr/local/nvidia/lib64
```
を追加する。

CUDAのサンプルをビルドして動作確認
```bash
cp -r /usr/local/cuda/samples ./
cd samples/
make -j8
cd bin/x86_64/linux/release/
./deviceQuery
```

## Dockerのインストール

```bash
sudo apt-get install apt-transport-https ca-certificates
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
sudo vim /etc/apt/sources.list.d/docker.list
```
中身は
```
deb https://apt.dockerproject.org/repo ubuntu-xenial main
```
にする。あとはインストール

```bash
sudo aptitude update
sudo aptitude install docker-engine
sudo service docker start
```

## nvidia-dockerのインストール

```bash
wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.0-rc.3/nvidia-docker_1.0.0.rc.3-1_amd64.deb
sudo dpkg -i /tmp/nvidia-docker_1.0.0.rc.3-1_amd64.deb 
sudo nvidia-docker run --rm nvidia/cuda nvidia-smi
```
でnvidia-smiの結果が出てくれば成功。

## 使い方

基本的にdockerと同じ。Ubuntuではsudoが必要。

