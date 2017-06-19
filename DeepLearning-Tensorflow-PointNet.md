# ([[DeepLearning]]  [[Tensorflow]]) PointNet

* [PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation](https://github.com/charlesq34/pointnet)

特に何の苦労も無く動いた

## インストール

python2.7という指示なので仮想環境を作る。

```bash
conda create -n pointnet python=2.7 h5py numpy scipy matplotlib tensorflow-gpu jupyter
source activate pointnet
git clone https://github.com/charlesq34/pointnet.git
```

特にビルド無し

## テスト

データセットも勝手に準備してくれる

```bash
cd pointnet
python train.py
```

でtrainが始まる。半日くらい待つ(1080)。

```bash
python evaluate.py --visu
```

でdumpディレクトリに失敗例を書き出してくれる。ファイル名を見ると何をどう誤検知したかわかる。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/openpoint40_label_desk_pred_piano.jpg)

label: desk, pred: piano

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/openpose62_label_bookshelf_pred_bottle.jpg)

label: bookshelf, pred: bottle

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/openpose83_label_plant_pred_flower_pot.jpg)

label: plant, pred: flower_pot
