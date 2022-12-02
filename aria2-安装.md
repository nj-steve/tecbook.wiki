### 1.安装
* apt install aria2

### 2.检测安装
* aria2c -h
* ps -ef|grep aria2

### 3.创建配置文件
* mkdir ~/.config/aria2
* touch ~/.config/aria2/aria2.session
* ll ~/.config/aria2/aria2.session
* touch ~/.config/aria2/aria2.conf

### 4.编辑配置文件
* cd aria2
* vi aria2.conf
### 5.启动
* aria2c --conf-path=/root/.config/aria2/aria2.conf -D