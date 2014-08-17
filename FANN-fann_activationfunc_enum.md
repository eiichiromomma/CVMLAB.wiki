# ([[FANN]]) fann_activationfunc_enum

ニューロンの関数の定義

* x:入力
* y:出力
* s:傾き
* d:derivation

## FANN_LINEAR
線形関数

* 範囲: -inf < y < inf
* y = x*s, d = 1*s
* fixed pointには使えない

## FANN_THRESHOLD
閾値関数

* x < 0 -> y = 0, x >= 0 -> y = 1
* 学習には使えない

## FANN_THRESHOLD_SYMMETRIC
symmetricな閾値関数

* x < 0 -> y = 0(たぶんy=-1の間違い), x >= 0 -> y = 1
* 学習には使えない

## FANN_SIGMOID
シグモイド関数

* よく使われる関数
* 範囲: 0 < y < 1
* y = 1/(1 + exp(-2*s*x))
* d = 2*s*y*(1 - y)

## FANN_SIGMOID_STEPWISE
線形近似シグモイド関数

* シグモイド関数より高速だが雑

## FANN_SIGMOID_SYMMETRIC
symmetricなシグモイド関数

* 範囲: -1 < y < 1
* y = tanh(s*x) = 2/(1 + exp(-2*s*x)) - 1
* d = s*(1-(y*y))

## FANN_SIGMOID_SYMMETRIC_STEPWISE
symmetricなFANN_SIGMOID_STEPWISE

## FANN_GAUSSIAN
ガウシアン関数

* 0 when x = -inf, 1 when x = 0 and 0 when x = inf
* 範囲: 0 < y < 1
* y = exp(-x*s*x*s)
* d = -2*x*s*y*s

## FANN_GAUSSIAN_SYMMETRIC
Symmetricなガウシアン関数

*    -1 when x = -inf, 1 when x = 0 and 0 when x = inf
* 範囲: -1 < y < 1
* y = exp(-x*s*x*s)*2-1
* d = -2*x*s*(y+1)*s

## FANN_ELLIOT
David Elliott考案のシグモイド関数に似て高速な関数

* span: 0 < y < 1
* y = ((x*s) / 2) / (1 + |x*s|) + 0.5
* d = s*1/(2*(1+|x*s|)*(1+|x*s|))

## FANN_ELLIOT_SYMMETRIC
symmetricなFANN_ELLIOT

* span: -1 < y < 1
* y = (x*s) / (1 + |x*s|)
* d = s*1/((1+|x*s|)*(1+|x*s|))

## FANN_LINEAR_PIECE
境界付き線形関数

* span: 0 < y < 1
* y = x*s, d = 1*s

## FANN_LINEAR_PIECE_SYMMETRIC
SymmetricなFANN_LINEAR_PIECE

* span: -1 < y < 1
* y = x*s, d = 1*s
