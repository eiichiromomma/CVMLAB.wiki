# WSL2

最近(2024/6)，Numpyがver.2.0になったために動かないことが多々発生しているので，何かおかしな挙動を示したときは
```bash
python3 -m pip install "numpy<2"
```
でnumpyのバージョンを下げると動くようになる。
* [[Docker|WSL2-Docker]] WSL2に限った話ではないが+αするための話
* [[setup|WSL2-setup]] DockerとGPU回り含めたインストール
* [[Docker-Open3D|WSL2-Docker-Open3D]] WSL2とDockerでOpen3D
* [[Docker-ROS2-Gazebo|WSL2-Docker-ROS2-Gazebo]] WSL2とDockerでROS2のシミュレーション
* [[Docker-ROS2|WSL2-Docker-ROS2]] WSL2とDockerでROS2(rviz2が使えない)
* [[Docker-YOLOv8|WSL2-Docker-YOLOv8]] WSL2とDockerでYOLOv8
* [[portforwarding|WSL2-portforwarding]] WSL2と外部ネットワークの通信(ROS2を例にポート転送)


## 旧情報

* [[VcXsrv|WSL2-VcXsrv]] X Window SystemはWSLgで使えるので[[setup|WSL2-setup]]の方参照
