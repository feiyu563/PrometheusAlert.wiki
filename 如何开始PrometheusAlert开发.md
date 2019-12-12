PrometheusAlert开发环境
-----------------------
go version go1.12.x
----------------------
包管理工具 godep
-----------------------

开发环境安装配置
go语言的各环境安装包请移步:[golang下载](https://golang.org/dl/) ,选择合适的版本下载并安装,推荐1.12.x,推荐同时安装还git,后面clone项目和安装go的包管理工具都会用到
 - 安装完成后打开系统的shell窗口,windows系统直接打开cmd窗口,执行 `go env` 找到go path所在路径,如:
```
C:\Users\Administrator>go env
set GOARCH=amd64
set GOBIN=
set GOCACHE=C:\Users\Administrator\AppData\Local\go-build
set GOEXE=.exe
set GOFLAGS=
set GOHOSTARCH=amd64
set GOHOSTOS=windows
set GOOS=windows
set GOPATH=D:\code\golang
set GOPROXY=
set GORACE=
set GOROOT=c:\go
set GOTMPDIR=
set GOTOOLDIR=c:\go\pkg\tool\windows_amd64
set GCCGO=gccgo
set CC=gcc
set CXX=g++
set CGO_ENABLED=1
set GOMOD=
set CGO_CFLAGS=-g -O2
set CGO_CPPFLAGS=
set CGO_CXXFLAGS=-g -O2
set CGO_FFLAGS=-g -O2
set CGO_LDFLAGS=-g -O2
set PKG_CONFIG=pkg-config
set GOGCCFLAGS=-m64 -mthreads -fmessage-length=0 -fdebug-prefix-map=C:\Users\ADMINI~1\AppData\Local\Temp\go-build817249894=/tmp/go-build -gno-record-gcc-switches
```
我当前的go path为 D:\code\golang (**注意:默认安装的go path跟我的是不一样的,请根据你自己的环境来进行配置**),进入该目录下,创建三个文件夹
```
D:\code\golang

bin
pkg
src
```
这样基本的go环境便配置完成了,后续开始准备包管理工具godep

安装godep非常简单(需安装好git,windows环境请安装gitbash),shell环境下直接执行 
```
go get github.com/tools/godep
```
然后进入D:\code\golang\src下
- 执行
```
git clone https://github.com/feiyu563/PrometheusAlert.git
```

- 调试与运行
进入D:\code\golang\src\PrometheusAlert,执行
```
$ godep go run main.go
2019/12/12 16:01:29.527 [I] [asm_amd64.s:1337] http server Running on http://:8080

```
然后在浏览器打开 http://127.0.0.1:8080 即可查看效果




----------------------------

