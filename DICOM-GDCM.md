# ([[DICOM]]) GDCMについて

* [SourceForge.net: GDCM Release 2.0 - gdcm](http://sourceforge.net/apps/mediawiki/gdcm/index.php?title=GDCM_Release_2.0) 

## 導入
### Windows
gdcm2vtkも使えるようにする。

1. Visual C++ Express Editionをインストール
1. CMake2.8をインストール
1. VTKをインストール (ここではc:\local\VTK)
1. [](http://sourceforge.net/projects/gdcm/files/gdcm%202.x/)Grassroots DICOM -    Browse /gdcm 2.x at SourceForge.net から最新のgdcm-2.0.x.zip)をダウンロードして任意のフォルダに展開 (ここではC:\localに)
1. CMakeを起動してWhere is the source codeにC:\local\gdcm-2.0.xを指定
1. ビルドを行なう任意のフォルダを作成 (ここではC:\local\gdcm)
1. Where to build the binariesにC:\local\gdcmを指定
1. configureボタンを押すとダイヤログが開くのでインストールしたVisual Studioのバージョンになっているのを確認
1. GDCM_BUILD_APPLICATIONSとGDCM_USE_VTKをチェック
1. 再びConfigure
1. Generate
1. C:\gdcm\を開きGDCM.slnを開く
1. ツールバーのソリューション構成をDebugからReleaseに変える
1. [ビルド]-[ソリューションのビルド]を選択するとビルドが始まるので暫く待つ
1. C:\local\gdcm\bin\Releaseにexeファイルが出来ているのでコマンドプロンプトで移動して使う


