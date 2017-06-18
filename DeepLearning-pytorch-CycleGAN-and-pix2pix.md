# ([[DeepLearning]]) pytorch CycleGAN and pix2pix


[pytorch CycleGAN and pix2pix](https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix)を動かしてみる。
(Ubuntu+CUDA8)

## 導入
```bash
conda install -c conda-forge dominate
conda install pytorch torchvision cuda80 -c soumith
conda install -c conda-forge dominate
git clone https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix
cd pytorch-CycleGAN-and-pix2pix
```
torchvisionが古いらしい。2回アンインストールでとどめを刺してる。([元ネタ](https://discuss.pytorch.org/t/solved-unsupported-operand-type-s-for-list-and-int-when-using-transforms-scale-function/1927/5))

```bash
pip uninstall -y torchvision
pip uninstall -y torchvision # yes run the command again
pip install https://github.com/pytorch/vision/archive/master.zip
```

visdomを入れる
```bash
pip install visdom
```

## CycleGAN

データセットを持ってくる。かなりデカい。
```bash
bash ./datasets/download_cyclegan_dataset.sh maps
```

train開始
```bash
python train.py --dataroot ./datasets/maps --name maps_cyclegan --model cycle_gan
```
で、エラーがドバドバ出るが慌てずに別ウィンドウで
```bash
python -m visdom.server
```
でサーバーを起動し、[http://localhost:8097/](http://localhost:8097/)に接続すると、学習の様子が見られる。

mapsでの例
![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/pytorch-CycleGAN01.png)

datasetをhorse2zebraにすると例の馬がしまうまに変わるのも試せる

epochが少ないころはあちこち間違えてグロくなる

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/pytorch-CycleGAN02.png)

200 epochの後。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/pytorch-CycleGAN03.png)


## pix2pix
データセットのダウンロード
```bash
bash ./datasets/download_pix2pix_dataset.sh facades
```
train開始前にvisdom.serverを動かしておいた方がエラーも出ない
```bash
python -m visdom.server
```
別ウィンドウでtrain開始
```bash
python train.py --dataroot ./datasets/facades --name facades_pix2pix --model pix2pix --which_model_netG unet_256 --which_direction BtoA --lambda_A 100 --dataset_mode aligned --use_dropout --no_lsgan
```
同じく[http://localhost:8097/](http://localhost:8097/)に接続すると、学習の様子が見られる。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/pytorch-pix2pix01.png)
