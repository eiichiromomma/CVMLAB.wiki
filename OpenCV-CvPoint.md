# ([[OpenCV]]) CvPoint

座標構造体

## 定義
    typedef struct CvPoint
    {
        int x; /* x-coordinate, usually zero-based */
        int y; /* y-coordinate, usually zero-based */
    }
    CvPoint;

intのx,yのみで画像(2次元配列)の座標を指定するのが目的。

コンストラクタ関数も用意されている。

    /* the constructor function */
    inline CvPoint cvPoint( int x, int y );

で、

    CvPoint p=cvPoint(0,30);

みたいに使う筈？
