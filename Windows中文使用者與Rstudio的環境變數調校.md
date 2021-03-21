由於路徑包含中文時，Rstudio容易產生各種錯誤，用**安裝套件**時、安裝**R語言翻轉教室**有時候也會出錯，所以建議使用者調整以下兩個環境變數：

1. TMP
2. R_LIBS_USER

以下以Windows7為範例:

1. 透過檔案管理員，在`C:\`建立新的資料夾: 
    - `C:\R\tmp`
    - `C:\R\library`
1. 在開始功能表輸入`environment`或`編輯您的帳戶的環境變數`後選擇`編輯您的帳戶的環境變數` 

    ![](http://i.imgur.com/5xVr6zn.png)

1. 在跳出的視窗中，點選`TMP`再按下`編輯`，並把`變數值`的欄位改成`C:\R\tmp`

    ![](http://i.imgur.com/SudLvZf.png)
    ![](http://i.imgur.com/EXcPvnQ.png)

1. 在跳出的視窗中,點選`新增`，並在`變數名稱`填入`R_LIBS_USER`，`變數值`填入`C:\R\library`

    ![](http://i.imgur.com/rEo06fE.png)
    ![](http://i.imgur.com/OI2R8Dg.png)

1. 點選確定

    ![](http://i.imgur.com/wZTW0Tk.png)

重新啟動R或Rstudio後，除了一般的使用環境之外，包含R語言翻轉教室應該都能正常運作了。
若仍有錯誤請回報至 <https://gitter.im/wush978/DataScienceAndR>