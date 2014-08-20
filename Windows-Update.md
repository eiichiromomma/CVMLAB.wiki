# ([[Windows]]) Updateできない
Windows UpdateあるいはMicrosoft Updateへアクセスしても「ネットワーク ポリシーの設定により、この Web サイトを使用してコンピュータから更新プログラムを入手できません。」
と言われた時の対処。

## 原因
管理者がグループポリシーを弄ったまま引き継ぎをせず、放ったらかしにしている。

## 対策
gpedit.mscでポリシーを正常にする。

## 具体策
「ファイル名を指定して実行」でgpedit.mscと入力するとグループポリシーエディタが開く。
「ユーザーの構成」-「管理用テンプレート」-「タスク バーと[スタート]メニュー」の「Windows Updateへの…」と「ユーザーの構成」-「管理用テンプレート」-「Windowsコンポーネント」-「Windows Update」の「Windows Updateの…」をダブルクリックして無効にする。

その後、コントロールパネルの管理ツール内のサービスを開き、Automatic Updatesを自動かつ開始させる。

で出来る筈。

## それでもダメな場合
regeditを実行して検索でWindowsUpdateキーを探す。DisableWindowsUpdateAccessなるそのまんまの項目があったら削除。

あとNoWindowsUpdateなる98やMe用のキーも生きてる場合があるので削除する。
