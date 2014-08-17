# ([[OpenCV]]) cvMinMaxLoc

画像の最小・最大値とその座標を求める

## 定義
    void cvMinMaxLoc( const CvArr* arr, double* min_val, double* max_val,
                      CvPoint* min_loc=NULL, CvPoint* max_loc=NULL, const CvArr* mask=NULL );

* arr
原画像。白黒かCOIを指定したカラー画像のみ利用可。
* min_val
最小値を入れる変数への参照
* max_val
最大値を入れる変数への参照
* min_loc
最小値の座標。CvPoint型。NULLあるいは引数を指定しなかった場合は無視。
* max_loc
最大値の座標。CvPoint型。NULLあるいは引数を指定しなかった場合は無視。
* mask
処理をしたい部分を指定するマスク。NULLあるいは引数を指定しなかった場合は無視。
