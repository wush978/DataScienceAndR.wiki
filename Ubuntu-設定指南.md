## 安裝R

請編輯你的`/etc/apt/sources.list`並且將`deb http://cran.csie.ntu.edu.tw/bin/linux/ubuntu <ubuntu 發行版代號>/`，然後執行：

```sh
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
sudo apt-get update
sudo apt-get install -y r-base libcurl4-openssl-dev libxml2-dev
```

### 參考連結：

- [CRAN](https://cran.r-project.org/)
- [CRAN Installation Guide of Ubuntu](http://cran.csie.ntu.edu.tw/bin/linux/ubuntu/README.html)

## 安裝Rstudio（建議，非必要）

請下載[Rstudio 0.99.491版本的Windows安裝檔](https://download1.rstudio.org/rstudio-0.99.491-amd64.deb)並安裝。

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