# ([[OpenCV]]) cvSetWindowProperty

Windowの状態切り替え

## 可能な処理
### フルスクリーン表示(2010-3-4現在)
現在のところこれだけ。
Windowを作成する時にCV_WINDOW_AUTOSIZEを指定してはいけない。

    cvNamedWindow("hoge", CV_WINDOW_AUTOSIZE); //×
    cvNamedWindow("hoge", 0); //サイズを画像に応じて変えたい時はcvResizeWindowを使う
    cvSetWindowProperty("hoge", CV_WND_PROP_FULLSCREEN, CV_WINDOW_FULLSCREEN);

元に戻す

    cvSetWindowProperty("hoge", CV_WND_PROP_FULLSCREEN, CV_WINDOW_NORMAL);

フルスクリーンと言っても枠は表示される。
