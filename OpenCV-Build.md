# ([[OpenCV]]) Build

ソースからのビルド

## 共通事項

1. opencv/buildを掘る
2. opencv_contribもgitで持ってくる(opencvと同じディレクトリ)

### macOS (pyenv)

pyenvでAnaconda2-4.2.0とAnaconda3-4.2.0を入れてる場合(バージョンなりを変えれば他でも問題ない)。QtはAnacondaの中に入っているのを使う。
brewとかpyenvとかでグチャグチャなので明示するのが吉。

```bash
cd opencv/build
cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D BUILD_PYTHON_SUPPORT=ON \
-D CMAKE_INSTALL_PREFIX=/usr/local \
-D PYTHON2_EXECUTABLE=/Users/username/.pyenv/versions/anaconda2-4.2.0/bin/python \
-D PYTHON2_INCLUDE_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0/include/python2.7/ \
-D PYTHON2_LIBRARY=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/libpython2.7.dylib \
-D PYTHON2_NUMPY_INCLUDE_DIRS=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/python2.7/site-packages/numpy/core/include \
-D PYTHON3_EXECUTABLE=/Users/username/.pyenv/versions/anaconda3-4.2.0/bin/python \
-D PYTHON3_INCLUDE_DIR=/Users/username/.pyenv/versions/anaconda3-4.2.0/include/python3.5m/ \
-D PYTHON3_LIBRARY=/Users/username/.pyenv/versions/anaconda3-4.2.0/lib/libpython3.5m.dylib \
-D PYTHON3_NUMPY_INCLUDE_DIRS=/Users/username/.pyenv/versions/anaconda3-4.2.0/lib/python3.5/site-packages/numpy/core/include \
-D OPENCV_EXTRA_MODULES_PATH=/Users/username/sandbox/opencv_contrib/modules \
-D OPENCV_ENABLE_NONFREE=ON \
-D QT_QMAKE_EXECUTABLE=/Users/username/.pyenv/versions/anaconda2-4.2.0/bin/qmake \
-D Qt5Concurrent_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0//lib/cmake/Qt5Concurrent \
-D Qt5Core_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/cmake/Qt5Core \
-D Qt5Gui_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/cmake/Qt5Gui \
-D Qt5Test_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/cmake/Qt5Test \
-D Qt5Widgets_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/cmake/Qt5Widgets \
-D Qt5OpenGL_DIR=/Users/username/.pyenv/versions/anaconda2-4.2.0/lib/cmake/Qt5OpenGL \
-D BUILD_EXAMPLES=ON \
-D WITH_MATLAB=OFF -D WITH_CUDA=OFF -D WITH_CUFFT=OFF ..
make -j8
sudo make install
```
Pythonのモジュールは
```
-- Installing: /usr/local/lib/python2.7/site-packages/cv2.so
-- Installing: /usr/local/lib/python3.5/site-packages/cv2.cpython-35m-darwin.so
```
のような感じにインストールされるので、pyenv環境にコピーしておく。

```bash
cp /usr/local/lib/python2.7/site-packages/cv2.so ~/.pyenv/versions/anaconda2-4.2.0/lib/python2.7/site-packages/
cp /usr/local/lib/python3.5/site-packages/cv2.cpython-35m-darwin.so ~/.pyenv/versions/anaconda3-4.2.0/lib/python3.5/site-packages/
```
