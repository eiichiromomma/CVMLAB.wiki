# ([[R]]) RExcel


## インストール手順 (Windows)
    install.packages("RExcelInstaller")
    library(RExcelInstaller)
    installstatconnDCOM()
    library(rcom) 
    comRegisterRegistry() # NULLを返すが成功

の後で
[statconn ](http://rcom.univie.ac.at/)のダウンロードページからRExcelだけのインストーラを持って来て実行。

ExcelのアドインリボンにRExcelが表示される。
