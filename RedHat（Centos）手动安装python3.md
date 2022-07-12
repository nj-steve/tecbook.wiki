### 1.安装依赖
yum install openssl-devel bzip2-devel expat-devel gdbm-devel readline-devel sqlite-devel gcc gcc-c++ zlib*
### 2.下载源代码
wget https://www.python.org/ftp/python/3.7.9/Python-3.7.9.tgz
### 3.解压执行：
1. tar zxvf Python-3.7.9.tgz
1. cd Python-3.7.9
1. ./configure --enable-optimizations --prefix=/usr/local --enable-shared
1. make && make install
### 4.建软链
* ln -s /usr/local/bin/python3.7 /usr/bin/python3
* ln -s /usr/local/bin/pip3.7 /usr/bin/pip3
### 5.测试
python3 -V