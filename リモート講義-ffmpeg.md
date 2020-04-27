# ([[リモート講義]]) ffmpeg

豪華すぎるCUIな動画編集コマンド

## 事例いろいろ

### 特定時間のみ抽出
take1.mkvの10:02から02分44秒抽出してtest-1.mkvに保存したい場合。-tは抽出する長さな点に注意
```bash
ffmpeg -ss 00：10:02 -i take1.mkv -t 00:02:44 test-1.mkv
```

### 特定時間のカット
take1.mkvファイルの02:46から03:40を削除したい場合，面倒だが00:00から02:46までと，03:40から最後までを切り抜き，くっ付ければ良い -ss は開始時間の指定，-iは入力ファイル，-tは長さ，最後は出力ファイルを意味する。
```bash
ffmpeg -ss 00:00 -i take1.mkv -t 00:02:46 test-1.mkv
ffmpeg -ss 03:40 -i take1.mkv  test-2.mkv
```
で，くっつけるには
```
file test-1.mkv
file test-2.mkv
```
というテキストファイルを作り(ここではconcat.txtと名付ける)

```bash
ffmpeg -safe 0 -f concat -i concat.txt -c:v copy -c:a copy -map 0:v -map 0:a test.mkv
```
のようにconcat命令でくっつけたファイルをtest.mkvに保存する。
なので，間違えたりしたときも，そこで録画を止めずに撮り流して後でカットすれば良い。

### mp4に変換

test.mkvをout.mp4に変換する。

```bash
ffmpeg -i test.mkv out.mp4
```
で変換できる。(concatで出力をmp4にすると音声が消えたので分けて使っている)

### 音量調整
take1.mkvの音量を1.5倍してtake1-1.mkvに保存する

```bash
ffmpeg -i take1.mkv -filter:a "volume=1.5" take1-1.mkv
```

### 画像のスケール変換

take1.mp4のアスペクト比は維持して高さを480pixelにしてtake1_480p.mp4に保存する。

```bash
ffmpeg -i take1.mp4 -vf scale=-1:480 take1_480p.mp4
```