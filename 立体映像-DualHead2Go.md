# ([[立体映像]]) DualHead2Go
Matrox製DualHead2Goを利用するとVGA出力が1つしかないノートPCでも立体視が実現可能に

## DualHead2Go
手軽にデュアルヘッド機能を追加可能なコンバータ(?)([Matrox Graphics - GXM - Products ](http://www.matrox.com/graphics/jp/gxm/products/dh2go/home.php)で、分配器のような物だが、ドライバによってデュアルヘッドとして活用可能。
具体的にはモニタ1、モニタ2を1つの横長のディスプレイとして扱える。


## 必須ハードウェア/ソフトウェア

* [Matrox Graphics - GXM - Products ](http://www.matrox.com/graphics/jp/gxm/products/dh2go/home.php)
* それなりにメモリを積んだマシン
	* VGA出力は1つで良いのでノートPCでも可
* プロジェクタ2台

## 使い方

1. 説明書通りに接続し、ドライバをインストールしておく。
1. ノートPCの場合、画面出力を外部のみにする
1. 画面の詳細設定で解像度を2048x768にする。(ATIだとATIメニューで設定してから画面プロパティを設定し直す)
1. 画面表示が2つの画面をまたぐ表示になった事を確認したら[[Stereoscopic Player]]を起動する
1. [ファイル]-[Open Left and Right...]を使い、左目、右目用のAVIファイルを指定する 
1. [表示]-[表示方法]は横並び(左右は環境に合わせる)
1. [表示]-[フルスクリーンモニタ]でモニタ12を選ぶ 
1. フルスクリーン再生(リピートはスペースキーで再生できる)

以上で左右のプロジェクタから右目左目用の映像が投影される
