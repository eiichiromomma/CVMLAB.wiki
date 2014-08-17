# ([[Windows]]) SSH
WindowsからSSHを利用する

## PuTTY
* [PuTTY: a free telnet/ssh client ](http://www.chiark.greenend.org.uk/~sgtatham/putty/)

UTF-8の環境も使うことになったのでこっちに乗り換え。
接続先は勿論、使用する文字コードもセッションごとに保存できるので便利。
### 導入
"A .ZIP file containing all the binaries (except PuTTYtel), and also the help files"のセットを持ってくる。

### 日本語バイナリの導入
* [hdk の自作ソフトの紹介 ](http://hp.vector.co.jp/authors/VA024651/#PuTTYkj_top)
からputtyjp.exeを固めたファイルを貰ってくる。

あとは展開してPuTTYと同じ場所に置いて実行。

### 認証鍵の利用
PUTTYGEN.EXEを使って鍵を作成し、鍵を使って接続したいホストの.ssh/authorized_keyに公開鍵を記入する。
パスフレーズ無しの鍵も作れるようだが、危ないから必ずパスフレーズを入れること。
詳しくは時間があったら追記。

## TeraTermPro
### 導入
便利なTelnetクライアント。TTSSHと組み合わせるとSSHクライアントにもなる。

* [TeraTermPro配布ページ](http://www.vector.co.jp/authors/VA002416/) 

TeraTermProはインストーラで普通にインストール。

### TTSSHの導入
* [TTSSH日本語版配布ページ ](http://www.sakurachan.org/soft/teraterm-j/ttssh/)

 
から入手し、解凍したファイルをc:\ProgramFiles\TeraTermProに突っ込む。
コントロールパネル-システムから環境変数TERATERM_EXTENSIONSを1に設定する。
やり方の詳細は日本語版配布ページに出てるので省略。
