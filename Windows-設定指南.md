請檢查使用者名稱是否包含中文。如果包含中文，請參考[Windows中文使用者與Rstudio的環境變數調校](https://github.com/wush978/DataScienceAndR/wiki/Windows%E4%B8%AD%E6%96%87%E4%BD%BF%E7%94%A8%E8%80%85%E8%88%87Rstudio%E7%9A%84%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8%E8%AA%BF%E6%A0%A1)做調整，或是另外只使用英文與數字建立新的使用者名稱做操作。

## 安裝R

請下載[R 3.2.3的Windows安裝檔](http://cran.csie.ntu.edu.tw/bin/windows/base/R-3.2.3-win.exe)並安裝。

### 參考連結：

- [CRAN](https://cran.r-project.org/)
- [![在Windows上安裝R](http://img.youtube.com/vi/FsOHPGUIDZU/0.jpg)](http://www.youtube.com/watch?v=FsOHPGUIDZU)

## 安裝Rstudio（建議，非必要）

請下載[Rstudio 0.99.491版本的Windows安裝檔](https://download1.rstudio.org/RStudio-0.99.491.exe)並安裝。

### 參考連結

- [Rstudio Inc.](https://www.rstudio.com/)

## 設定R 的環境

### 自動

請同學直接在R 中輸入：

```r
source("http://wush978.github.io/R/init-swirl.R")
```

### 手動

#### 安裝必要的R 套件

請安裝我針對本課程所修改過的swirl套件：

```r
repos <- "http://wush978.github.io/R"
utils::install.packages("swirl", repos = repos, type = "source")
```

#### 安裝swirl 課程

請安裝我撰寫的swirl課程：

```r
library(swirl)
library(curl)
# 如果有之前的課程內容，先移除
try(uninstall_course("DataScienceAndR"), silent=TRUE)
# 安裝最新的課程
install_course_github("wush978", "DataScienceAndR", "course")
```

如果看到：

```sh
perl is deprecated. Please use regexp instead
There were 50 or more warnings (use warnings() to see the first 50)
```

或是

![](http://i.imgur.com/1YjcNSP.jpg)

請不用太緊張，直接進入課程即可。