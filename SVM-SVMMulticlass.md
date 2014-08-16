# ([[SVM]]) SVMMulticlass
マルチクラス対応のSVM

* [SVM-Multiclass: Multi-Class Support Vector Machine ](http://www.cs.cornell.edu/People/tj/svm_light/svm_multiclass.html)

## 導入、使い方
SVMlightと同じ。

## データ形式

    <target> <feature>:<value> <feature>:<value> ... <feature>:<value> # <info>

SVMlightと同じだが、<target>がクラスを指す。例えば4種のデータを分類したければ各々が1,2,3,4で始まる行になる。

## 実行例
"Getting started: an Example Problem"について。

example4.tar.gzを持ってきて展開。

    ./svm_multiclass_learn -c 0.1 example4/train.dat example4/model
    ./svm_multiclass_classify example4/test.dat example4/model     example4/predictions

でexample4/predictionsに分類結果が出る。
