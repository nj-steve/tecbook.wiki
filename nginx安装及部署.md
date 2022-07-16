### 1.安装
sudo su root apt-get install nginx

### 2.查看安装版本
nginx -v

### 3.启动nginx
service nginx start

### 4.检测安装
启动后，在网页重输入ip地址，即可看到nginx的欢迎页面。至此nginx安装成功

### 5.文件位置
* nginx文件安装完成之后的文件位置：
* /usr/sbin/nginx：主程序
* /etc/nginx：存放配置文件
* /usr/share/nginx：存放静态文件
* /var/log/nginx：存放日志

