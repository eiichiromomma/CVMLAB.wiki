# ([[EyeX]]) MATLABから使う方法

* [元ネタ](http://developer.tobii.com/community/forums/topic/eyex-gaze-data-stream-in-matlab/) 

## 導入

1. SDKのlibからTobii.EyeX.Client.dllとTobii.EyeX.Client.libをプロジェクトのフォルダにコピー
2. SDKのincludeからeyexフォルダをプロジェクトのフォルダにコピー
3. [ここ](https://github.com/eiichiromomma/CVMLAB/tree/master/src/EyeX)からmyex.cとmyexDemo.mをダウンロードしてプロジェクトのフォルダに
4. myexDemoを実行してグラフが出れば成功


## 使い方

```MATLAB
n=5 % wait 5 seconds
myex('connect')
pause(n);
x = myex('getdata');
pause(.1);
myex('disconnect')
```

でデータ取得。データの使い方は3. show results参照

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/EyeXMATLAB01.png)