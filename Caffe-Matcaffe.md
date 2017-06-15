# ([[Caffe]]) Matcaffe

MATLABでCaffeを使う

## Ubuntu 14.04+MATLAB2016a

GitからcloneしてMakefile.configは適切に設定しておく。

```bash
make all matcaffe
make mattest
```
の後でlibstdc++.so.6にGLIBCXX_3.何々が無いとエラーが出た場合、/usr/local/MATLAB/R2016a/sys/os/glnxa64のライブラリ群とGCCのバージョン不整合が原因。
で、上記で指摘されるlibstdc++.so.6はただのシンボリックリンクなので、問題があったらリンクを貼り直すだけで戻せるのでバックアップは特に取らない。
```bash
cd /usr/local/MATLAB/R2016a/sys/os/glnxa64/
sudo rm libstdc++.so.6
sudo ln -s /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21 libstdc++.so.6
```
のようにシステム上のlibstdc++.so.6.x.xにシンボリックリンクを貼ってしまう。これで再度

```bash
make mattest
```
とすると、
```
undefined symbol:
_ZN2cv8imencodeERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEERKNS_11_InputArrayERSt6vectorIhSaIhEERKSB_IiSaIiEE
```
のようなエラーが出る。同じような理由で、今度はOpenCVのライブラリでの不整合なので、aptでlibopencv-devを入れているなら/usr/lib/x86_64-linux-gnuに入れ替えれば良い。また例によってシンボリックリンクの問題なのでバックアップは特に取らずに下記のようにすれば良い。直すのはimgproc, core, highguiで良いらしい。エラーがなお出る場合はそれも同じ処理をする。
```bash
cd /usr/local/MATLAB/R2016a/sys/os/glnxa64/
sudo rm libopencv_imgproc.so.2.4
sudo rm libopencv_core.so.2.4
sudo rm libopencv_highgui.so.2.4
sudo ln -s /usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.2.4.9 libopencv_imgproc.so.2.4
sudo ln -s /usr/lib/x86_64-linux-gnu/libopencv_core.so.2.4.9 libopencv_core.so.2.4
sudo ln -s /usr/lib/x86_64-linux-gnu/libopencv_highgui.so.2.4.9 libopencv_highgui.so.2.4
```
で再度make mattest。

### demoの実行
modelを拾ってくる。

```bash
cd models/bvlc_reference_caffenet/
wget http://dl.caffe.berkeleyvision.org/bvlc_reference_caffenet.caffemodel
```
でMATLABを起動してmatlab/demoに移動して
```matlab
im = imread('../../examples/images/cat.jpg');
scores = classification_demo(im, 1);
[score, class] = max(scores);
```
でscore, classが出れば成功。