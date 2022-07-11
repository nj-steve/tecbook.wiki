查看当前版本：
cmake --version

### 安装依赖
sudo apt install libssl-dev
 
### 下载源码：
https://cmake.org/download/
 
### 解压缩并进入文件夹：
tar -xf cmake-3.22.4.tar.gz
cd cmake-3.22.4
 
### 编译安装：
./bootstrap
make
sudo make install
source ~/.bashrc
 
### 再次查看当前版本：
cmake --version