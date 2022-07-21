### 打开ssh配置文件
* sudo vim /etc/ssh/sshd_config
* 找到：Port 22
* 将后面的22修改为想要设置的端口号

### 重启ssh服务
* sudo service ssh restart

### SSH服务监听的端口
* sudo netstat -tunlp | grep ssh