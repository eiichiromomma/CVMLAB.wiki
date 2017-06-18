# ([[OpenAI]]) DQN

[OpenAIのBaselines](https://github.com/openai/baselines)でDQNを試してみた。(ほぼReadme)


## 導入

baselineを入れろとのことだがtensorflowがgpu版ではないので、後で入れ替える。
あとopencvとgym[atari]も必要。

```bash
pip install baseline
pip uninstall tensorflow
pip install tensorflow-gpu
conda install --channel https://conda.anaconda.org/menpo opencv3
pip install gym[atari]
```

## テスト

### cartpole
```
python -m baselines.deepq.experiments.train_cartpole
```
で学習、
```
python -m baselines.deepq.experiments.enjoy_cartpole
```
でテスト。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/OpenAI01.png)


### pong


```
python -m baselines.deepq.experiments.train_pong
```
で学習、
```
python -m baselines.deepq.experiments.enjoy_pong
```
でテスト。

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/OpenAI02.png)
