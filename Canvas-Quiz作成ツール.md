# ([[Canvas]]) Quiz作成ツール


色々試した結果[QTI形式](https://en.wikipedia.org/wiki/QTI)だとCanvasへのインポートは問題が発生しない(設定→インポートでQTI形式を選ぶ)。Moodleのコースエクスポートも使えるが，コースのインポートなのでミスると全部吹き飛ぶ。

Quizの簡単な記述法としてはMoodleでのテキスト記述の[GIFT Format](https://docs.moodle.org/3x/ja/GIFT%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88)があるが，Canvasでは工夫しないと使えない。

結論としてはざっくり2択

* Pythonが使えてMarkdownが好きなら[text2qti](https://github.com/gpoore/text2qti)でMarkdownからQTIに変換
* php7が使える環境なら[GIFT Format拡張機能](https://marketplace.visualstudio.com/items?itemName=ethan-ou.vscode-gift-pack&ssr=false#overview)と[gift2qti](https://github.com/csev/gift2qti)でGIFTからQTIに変換


---
### Markdown から QTI
#### [text2qti](https://github.com/gpoore/text2qti) (要Python, 動作確認済み)

配布元のページのサンプルを見れば書き方は直ぐに分かる。

上記のより[発展的な使い方](https://github.com/molpopgen/md2Canvas)(Github, bitbucket連携)


---

### GIFT FormatからQTI
MoodleでのGIFT Format利用を想定したツールが殆どで，QTIへの変換についてはgift2qti一択な状況。
GIFT FormatをCanvasで利用するには

* gift2qtiで変換してインポート
* GIFT Formatで書いた問題をMoodleのコースに入れて，エクスポートしたデータをCanvasにインポート

の手段しかない。
既にパーサーはあるのでCanvas側が本気になればXMLへのコンバートなので楽にインポートできる筈なのだが。

#### [GIFT Format拡張機能](https://marketplace.visualstudio.com/items?itemName=ethan-ou.vscode-gift-pack&ssr=false#overview) (要VS Code, 動作確認済み)

VS Codeでガシガシ補間してくれながらプレビュー付きで使える。

#### [Moodle Test Creatorアプリ](https://www.microsoft.com/ja-jp/p/moodle-test-creator/9nx4z4k7xn8x)(Windows, 動作未確認)

起動までは確認したが面倒そうなので放置。

#### [gift2qti](https://github.com/csev/gift2qti) (要PHP7, 動作確認済み)
ローカルのWebサイトとして動作する。PHP 7.x まで利用可能(現行のPHP8だと動かない)。PHP7が動く環境があるならCanvasへプラグインのような形で取り込みも可能。

[デモサイト](https://www.tsugi.org/gift2qti/)もあるが常用はお勧めしない。

##### macOSでhomebrewのphp7を使った例

###### php 7.xのインストールとソースの入手

```bash
brew install php@7.4
git clone https://github.com/csev/gift2qti.git
```
でgift2qtiフォルダに移動してからサーバーとして起動すれば良い。強引だがrcファイルを書き換えなくとも下記でいける。

###### 起動方法
```bash
cd gift2qti
PATH=/usr/local/opt/php@7.4/bin:$PATH php -S localhost:8000
```
あとは[ローカルのサーバ(コマンドで指定したport 8000)](http://localhost:8000/)を開けば良い。

---
### (動作確認できず) [BlackBoard形式からQTI](https://github.com/OklahomaChristian/BlackboardQuizGenerator)

ASP.NETで動くらしい。IISをローカルで起動すれば動くと思われるが，[デモサイト](https://ed.oc.edu/blackboardquizgenerator/)で生成したデータのインポートは失敗

---
### 以下未確認いろいろ

* [qtiConverter App](https://github.com/backyardbiomech/qtiConverter) テキストから変換(Macのみ)
* [CSV2QTI](https://github.com/nenad/CSV2QTI) CSVから変換(Python)
* [Kansas State Universityのcsv2qti](https://canconvert.k-state.edu/qti/) CSVから変換 
