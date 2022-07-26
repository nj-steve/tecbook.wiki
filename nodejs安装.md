### 1.下载node安装包
http://nodejs.cn/download/

### 2、上传到linux服务器 
/usr/local 目录下

### 3、将tar.xz解压成tar文件 
xz -d node-xxxx.tar.xz

### 4、将tar文件解压成文件夹 
tar -xvf node-xxxx.tar

### 5、改文件夹的名字，改成nodejs 
mv node-xxx nodejs

### 6、检测安装 
node -v,查看版本号

### 7.建软链
* ln -s /usr/local/nodejs/bin/node /usr/local/bin
* ln -s /usr/local/nodejs/bin/npm /usr/local/bin
