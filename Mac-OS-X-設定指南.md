## 安裝R

請下載[R 3.2.3的Mac OS X安裝檔](http://cran.csie.ntu.edu.tw/bin/macosx/R-3.2.3.pkg)並安裝。

### 參考連結：

- [CRAN](https://cran.r-project.org/)
- [![Mac OS X 安裝R軟體](http://img.youtube.com/vi/72MYRBNo5Bk/0.jpg)](http://www.youtube.com/watch?v=72MYRBNo5Bk)（此影片由中華R 軟體學會的李明昌老師提供）

## 安裝Rstudio（建議，非必要）

請下載[Rstudio 0.99.491版本的Mac OS X安裝檔](https://download1.rstudio.org/RStudio-0.99.491.dmg)並安裝。

### 參考連結

- [Rstudio Inc.](https://www.rstudio.com/)

## 安裝必要的R 套件

請安裝R 社群維護的swirl 套件：

```r
install.packages(c('swirl', 'curl'), repos = 'http://taiwanrusergroup.github.io/R')
```

## 安裝swirl 課程

請安裝我撰寫的swirl課程：

```r
library(swirl)
## 如果是更新的話，請執行下列兩行
# delete_progress("<user>")  # 練習 swirl 的名字，Ex. wush
# uninstall_all_courses()
install_course_github("wush978", "DataScienceAndR", "course")
```

如果看到：

```sh
perl is deprecated. Please use regexp instead
There were 50 or more warnings (use warnings() to see the first 50)
```

請不用太緊張，直接進入課程即可。
