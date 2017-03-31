# ([[nano]]) nano .nanorc

設定ファイルの .nanorc について

GUIで設定ができる各種アプリと違ってホームディレクトリに.nanorcというファイルを置き、そこに設定を記述する必要がある。

## はじめにやること

.nanorcの雛形をホームディレクトリにコピーする。

```bash
cp /usr/share/nano/nanorc.nanorc ~/.nanorc
```
※上記以外で/usr/local/share/nano等に置かれている場合もある

## ハイライト表示

各言語のシンタックスを読み込む設定を.nanorcに追加する。

```bash
echo 'include "/usr/share/nano/*.nanorc"' >> ~/.nanorc
```

## プログラミング向け設定

先に[[nano howto]]を見ておく。

```bash
nano ~/.nanorc
```

で.nanorcを編集できるので、最後に

```
set autoindent
set tabsize 4
set tabstospaces
```
あたりを加えておくと使い易い。上から自動インデント，タブ幅4文字，タブ文字はスペースに置換。である。

## もう少し使いやすくしたい

```bash
man nanorc
```

で色々と機能がある。(manが入ってれば)
