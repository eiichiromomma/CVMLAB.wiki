# ([[Ubuntu]]) eduroam

eduroamをUbuntu 22.04に入れたときの手順

* [eduroam Configuration Assistant Tool](http://cat.eduroam.org/)

1. 上記URLを開く
2. "Click here to download your eduroam installer"をクリック
3. 右側に組織一覧が出るので自分の所属を選ぶとPython3用のスクリプトがダウンロードされる  (スクリプトをDownloadsに保存)
4. ターミナルを開き```cd Downloads```で```python3 eduroam-linux-ナントカカントカ.py```を実行(ナントカカントカはTabで補完できる)
5. 確認のダイアログが開き，次にIDとPasswordを入れろと言ってくるので，IDはメールアドレス，パスワードはその組織の自分のパスワードを入れる

で，勝手に繋がる．証明書は```~/.config/cat_installer/pa.pem```に保存される