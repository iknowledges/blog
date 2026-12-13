# RStudio安装教程

## 开发环境安装

1. 打开[R Project](https://www.r-project.org)，找到国内的镜像站，下载`R for Windows`下的`base`包，完成后运行`R-4.6.2-win.exe`开始安装。
2. 下载[RStudio Desktop](https://www.rstudio.com)，运行`RStudio-2026.11.1-204.exe`开始安装。

### RStudio中使用http代理

```r
# 设置环境变量
proxy_url <- "http://127.0.0.1:7890"
Sys.setenv(http_proxy = proxy_url, https_proxy = proxy_url)
# 移除环境变量
Sys.unsetenv(c("http_proxy", "https_proxy"))
```