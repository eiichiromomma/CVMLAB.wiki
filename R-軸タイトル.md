# ([[R]]) 軸タイトル
詰めて書こうとすると苦労する軸タイトル

## mgp[3]
mgpは軸タイトル、軸ラベル、軸線の余白という指定方式のため、x軸とy軸の個別に指定できない。

## titleでmgp指定

    plot(..., xlab="", ylab="")
    title(xlab="x title", mgp=c(2,1,0))
    tilte(xlab="y title", mgp=c(1,1,0))

のように指定すると軸ごとタイトルの位置を調整出来る。
