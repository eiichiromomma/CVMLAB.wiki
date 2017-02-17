# ([[nvidia-docker]]) unsupported Docker version

```
Error: unsupported Docker version
```

エラーへの対処。

## 原因

nvidia-dockerが古い。

## 解決法

古いnvidia-dockerを消す

```bash
sudo dpkg --purge nvidia-docker
```

新しいnvidia-dockerを入手してインストール

```bash
 wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.0/nvidia-docker_1.0.0-1_amd64.deb
sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb
```
