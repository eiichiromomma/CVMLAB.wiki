# ([[OpenCV]]) saturate_cast

型に応じたクリッピング

OpenCV2.xの機能。

## saturate_cast<T>()

    uchar a = saturate_cast<uchar>(-100);
    short b = saturate_cast<short>(3333.33333);
の場合、

    a=0
    b=32367

となる。

浮動小数点の場合も上下限の整数値へクリッピングされるらしい。
