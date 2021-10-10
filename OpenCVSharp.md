# OpenCVSharp
[[OpenCV]]の.Net Frameworkラッパー。C#は勿論の事IronPythonやC++/CLIで使える。

* [配布ページ(GitHub)](https://github.com/shimat/opencvsharp)

# Table of Contents

* [[GPU|OpenCVSharp-GPU]]

# 基本的な使い方

[作者のgithubのwiki](https://github.com/shimat/opencvsharp/wiki)にC#での要点が載っているのでC++ APIをC++/CLIに翻訳すると使える。

## C++/CLI
OpenCVSharpの配布ファイルのOpenCVを含めdll一式を作成している実行形式ファイルと同じフォルダに置けば使える。(OpenCVのdllはパスを通した場所に置いても良い)
あとは#usingでdllを参照指定する。

### サンプル
MATLABで作られてたアインシュタイン+FFTのアレ。動画も試したかったのでカメラの画像を使う。

* [サンプルソース](https://github.com/eiichiromomma/CVMLAB/blob/master/src/CLIDFT.cpp)
* [Visual Studioな人向け](https://github.com/eiichiromomma/FFTCS)

ポイントは下記の通り


* C++ I/FでのMatのAtの代わりにMat::Indexer<T>を使う

```C++
Mat chkMask = gcnew Mat(padded->Size(), MatType::CV_32F);
Mat::Indexer<float>^ negid = chkMask->GetGenericIndexer<float>();
for (int y = 0; y < chkMask->Rows; y++){
	for (int x = 0; x < chkMask->Cols; x++){
		negid[y, x] = (float)Math::Pow(-1, x + y);
	}
}
```

* MATLABやnumpyのようなfftshiftは存在しないので原画像に[-1,1]の市松模様を乗算して最高周波数から減衰させることで代用している

流れは下記の通り

1. 原画像の実部に(-1)^(x+y)を乗算(虚部は全部ゼロ)
2. DFT
3. 周波数ドメインでフィルタ処理
4. IDFT
5. 実部は(-1)^(x+y)が乗算された状態なので再度(-1)^(x+y)を乗算

## 結果

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/CLIDFT1.png)
![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/CLIDFT2.png)

