# ([[Cygwin]]) VSCode コンピュータプログラミング講義向け

* [ダダ流し動画](https://youtu.be/tFUuZw3rSXM)
* gdbのバグの問題があるので[[Xなし演習室|リモート講義 Xなし演習室]]でインストールした人向けの情報です(バグについては[[Cygwin VSCode]]参照)
* ホームディレクトリに課題のソースを置くことを想定した設定です
* なんもやってない人はcygwinとVSCodeをインストールし1から作業する
* Cygwin64ターミナルと連携させたい人は2-1と4を作業する
* VSCodeでデバッグしたい人は1→2-3→5を作業する

※5のデバッグに関しては上級者向けなので，とりあえず4まで出来てれば問題ありません

## 1. VSCodeのための下準備(Cygwin64)

デフォルトでVSCodeをインストールした人は，Cygwin64ターミナルから
```bash
code
```
でVSCodeが起動できる．(そうなってない人は，一旦再起動して同じことを試す．ダメならVSCodeのインストーラを起動してPATHに追加のオプションにチェックを入れてインストールし再起動)

**Cygwinでのプログラミング・デバッグでVSCodeを使うときは，必ず上記の方法で起動する．**


---
Cygwin64ターミナルで以下のコマンドをペーストする

```bash
cd
mkdir .vscode
wget https://github.com/eiichiromomma/CVMLAB/raw/master/other/tasks.json -O .vscode/tasks.json
wget https://github.com/eiichiromomma/CVMLAB/raw/master/other/launch.json -O .vscode/launch.json
```

これでデバッグも可能になる．
もし上手く行かなかったらこっちを試す

```bash
cd
wget https://raw.githubusercontent.com/eiichiromomma/CVMLAB/master/other/tasks.json -O .vscode/tasks.json
wget https://raw.githubusercontent.com/eiichiromomma/CVMLAB/master/other/launch.json -O .vscode/launch.json
```

## 2. VSCodeの設定

### 2-1 Cygwin64ターミナルの登録

Cygwin64ターミナルをVSCodeから使えるようにする．

VSCodeの左下の歯車アイコンから"Settings"または「設定」を開く

上の検索用の入力部に

```
terminal integrated profile windows
```
を貼り付ける．**Terminal > Integrated > Profiles: Windows**のところに
"Edit in settings.json"または「settings.jsonを編集」みたいな表記があるのでそれをクリックする．(似たものがあるので注意)

settings.jsonが開くので下にスクロールして，"Git Bash"の下に"Cygwin"があったら閉じて良い．無ければ以下を貼り付ける．最初のカンマを忘れると詰むので注意． **手打しないこと**

```json
,
        "Cygwin":{
            "path": "C:\\cygwin64\\bin\\bash.exe",
            "args": [
                "--login",
            ]
        }
```

こんな感じの結果になる

```json
        "Git Bash": {
            "source": "Git Bash",
            "icon": "terminal-git-bash"
        },
        "Cygwin":{
            "path": "C:\\cygwin64\\bin\\bash.exe",
            "args": [
                "--login",
            ]
        }
```

Ctrl+Sまたは"File"->"Save"とか「ファイル」->「保存」とかでsettings.jsonを保存して閉じる．

### 2-2 拡張機能の追加

**既にインストールされてたら操作不要**

左の田みたいなアイコンをクリックし，検索スペースに```japanese```と入れる．

* Japanese Language Pack for Visual Studio Code

が出てくるので，"install"を選ぶ．

検索のところを消し，```C```と入力する

* C/C++ Extension Pack

が出てくるので同じく"install"を選ぶ．

ひとまず```Change Language and Restart```でVSCodeを再起動する．
表示が日本語になるはず．

同じノリで```pgm```と入れてビューワー([PBM/PPM/PGM Viewer for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ngtystr.ppm-pgm-viewer-for-vscode))もインストールしておく．

### 2-3 ホームディレクトリを開く

「ファイル」または左のファイルアイコンから「フォルダーを開く」を選択し，cygwinでのホームディレクトリを開く．

1. 左側を下にスクロールして「PC」を選ぶ
2. 「Windows(C:)」みたいな表記をダブルクリック(C: が重要)
3. 「cygwin64」をダブルクリック
4. 「home」をダブルクリック
5. Cygwin64ターミナルで「なんとか@マシン名」と表示されている「なんとか」がcygwinでのユーザー名なのでそれをダブルクリック(動画だとCPUserだがそれに合わせて書き換えると使えなくなるのでやらないこと)
6. 「フォルダーの選択」ボタンを押す

以後のこの状態で使い続ける．

## 3. VSCodeでファイルの作成

VSCodeの左側のファイルアイコンを選択し「エクスプローラー」というのが見えてる状態だとして，その下のユーザー名あたりにマウスカーソルを移動すると```□+```みたいなアイコンがあるのでそれを選択する．

ファイル名の入力を促されるので```Helloworld.c```と入れてEnter．

```C
#include <stdio.h>
int main(void)
{
    printf("Hello, world\n");
    return 0;
}
```

と入力して，保存ついでに「ファイル」の「自動保存」を選び有効化しておく．

## 4. Cygwin64ターミナルのデフォルト化

「ターミナル」メニューで「新しいターミナル」を選ぶ。
このままだとWindowsの場合PowerShellがデフォルトで起動してしまいcygwinが使えない．

VSCodeの画面下側に「問題 出力 デバッグコンソール ターミナル ポート」の並びの右側に「powershell＋v」のような表示があるのでそこの「v」を選ぶ．毎度その状態で```Cygwin```を選んでもよいのだが，「規程のプロファイルの選択」を選んで，上のところに一覧がでてくるので```Cygwin```を選ぶ．そうすると，「新しいターミナル」でCygwin64ターミナルがデフォルトで使えるようになる．

## 5. デバッグ

Cのソースコードで行番号の左脇をクリックすると赤い点が表示される(もういちどクリックすると消える)．これがブレークポイントで，デバッグ時に一旦停止できる．

※「デバッグなしで実行」を選ぶと終了時にポーズされないので，scanf等が無いと一瞬だけウィンドウが表示されて消える。(デバッグコンソールにはcode 0で終了と出てる)

1. 左のアイコンから「虫▶」なのを選ぶ
2. デバッグしたいC言語のソースを表示した状態にする
3. 上のほうの緑色の▶アイコンを押してデバッグ開始
4. 別ウィンドウが開くのでVSCodeの全画面状態は解除する
5. ブレークポイントで停止するか，scanfでの入力待ちかでプログラムが停止する
6. scanfの場合は別ウィンドウに値を入力，ブレークポイントの場合はウィンドウに「▶→↓↑○□」みたいなアイコン群が並ぶのでデバッグ作業ができる

**このときにブロックされました。と出る場合、スマートアプリコントロールが過剰に働いている状態です。これはデバッガが動作中のプログラムの管理するメモリ領域を覗くためである意味正常な動作とも言えますが、このままではデバッグもできないので以下を行ってください**

### 方法 スマートアプリコントロールの無効化

スマートアプリコントロールは出所不明のプログラムを片っ端からブロックする機能ですが，自分でコンパイルしたプログラムに対しても機能してしまいます．Windows Defenderを始めとしたセキュリティ機能が有効化されている前提ですが，この講義中はスマートアプリコントロールをオフにして下さい．「Windowsセキュリティ」を起動し、「アプリとブラウザーコントロール」で「スマートアプリコントロール」を「オフ」にするとデバッグ機能が使えます。

**講義の終了後は有効にしてください**
