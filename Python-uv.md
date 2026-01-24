# ([[Python]]) uv

詳細およびmacOSは[こっち](https://eiichiromomma.github.io/2026/01/19/WinPython2026/)の解説を読むとして，Windowsでのインストールと動作確認．

## インストール

**PowerShellを起動して下記を貼り付けEnter(実行)**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

これで完了．```uv```と打ってEnterを押したらヘルプが出てくる．出なかったらPowerShellを開き直してPATHを有効にする．

## 動作確認

同じくPowerShellで

```powershell
uv python install 3.13
```

の後で

```powershell
dir | uvx terminaltexteffects matrix
```

を実行したら下記のように映画Matrixふうの画面になったら動作確認完了．Ctrl+Cで停止．

![](https://github.com/eiichiromomma/CVMLAB/blob/master/img/uvx_demo.gif)

```uvx```を使うと環境を汚さずに実行形式型のパッケージを起動できる．

