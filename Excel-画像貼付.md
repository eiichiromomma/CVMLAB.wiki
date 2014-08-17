# ([[Excel]]) 画像貼付
マクロでワークシート上に画像を貼り付ける

## 使う関数
    AddPicture(FileName, LinkToFile, SaveWithDocument, Left, Top, Width, Height)

引数が全て必須である点に注意。

LinkToFileはTrueにするとファイルが埋め込まれない。LinkToFileがFalseの場合SaveWithDocumentはTrueにしておく(今一自信なし)

## 使用例
ActiveSheetの(700,500)に192x365pixelの画像を貼り付け

    ActiveSheet.Shapes.AddPicture "test.png)", False, True, 700, 500, 192, 365

