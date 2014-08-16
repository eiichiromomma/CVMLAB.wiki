# ([[Scilab]]) MATLABとの互換性
MATLABの関数がScilabに無かった場合のメモ

## ヒストグラム
hist()が無い。dsearchで代替可能。

    [N, X] = hist(data, nB);

の場合

    [Ind, N] = dsearch(data, nB);

ビンの値は

    linspace(最小ビン, 最大ビン, nB);

とでもする。

## 窓関数
hanning()が無い。windowが代替。

    hanning(nP);
は

    window('hn',nP);

となる。
