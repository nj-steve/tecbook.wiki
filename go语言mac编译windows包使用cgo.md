1.报错：
* error : build constraints exclude all Go files in
* export CGO_ENABLED=“1”。
* CGO就是可以让go调用c的一种特性（表述不太专业，欢迎大佬指正），要使用CGO特性，需要安装C／C构建工具链，在macOS和Linux下是要安装和GCC，在windows下是需要安装MinGW工具。同时需要保证环境变量CGO_ENABLED被设置为1，这表示CGO是被启用的状态。在本地构建时CGO_ENABLED默认是启用的，当交叉构建时CGO默认是禁止的。比如要交叉构建ARM环境运行的Go程序，需要手工设置好C/C交叉构建的工具链，同时开启CGO_ENABLED环境变量。然后通过import "C"语句启用CGO特性。

2.报错
gcc_libinit_windows.c:8:10: fatal error: 'windows.h' file not found
* 安装MacPorts https://www.macports.org/install.php#installing 从上述连接选择对应的系统版本,下载对应的pkg文件 双击安装，一路next加同意
* 安装使用 http://mingw-w64.org/doku.php/download/macports port not found! 解决方案：find / -name "port" 有时候会出现在：/opt/local/bin/port下面
* 执行 sudo /opt/local/bin/port install mingw-w64 等待完成安装
* 安装结果会在以下路径产生程序 /opt/local/bin/x86_64-w64-mingw32-gcc
* CGO_ENABLED=1 GOOS=windows GOARCH=amd64 CC=/opt/local/bin/x86_64-w64-mingw32-gcc go build

