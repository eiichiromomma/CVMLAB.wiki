# ([[OpenCV]]) 謎エラー

## Pythonモジュールのcv2のMatcher付近

※OpenCV 3.3でようやく修正されたので、それ以前のバージョンでは下記の対策が必要。

```
opencv-3.1.0/modules/python/src2/cv2.cpp:163: error: (-215) The data should normally be NULL! in function allocate
```
というエラーの対処法

FlannBasedMatcherやら[[Stitcher|OpenCV Stitching]]やらで上記のエラーが発生する。

### 対処法

module/python/src2/cv2.cppの163行目

```Python
CV_Error(Error::StsAssert, "The data should normally be NULL!     ");
```
をコメントアウトして再コンパイル→インストールで直る。