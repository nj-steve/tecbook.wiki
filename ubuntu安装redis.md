### 安装redis
sudo apt-get install -y redis-server

### 设置密码
* sudo vim /etc/redis/redis.conf
* 修改配置文件里的requirepass,把注释关掉,然后后面改为你想设置的密码
* requirepass 123456789

* #### bind 127.0.0.1 ::1
* 改为：bind 10.0.7.92 ::1或bind 0.0.0.0 ::1

### 重新启动redis
service redis restart

### 登录执行操作
* redis-cli
* redis-cli -h host -p port -a password

### redis操作的时候就会提示输入密码
* 不输入密码就进行操作redis的话会提示：(error) NOAUTH Authentication required.
* 这时需要输入密码再进行下一步的操作：AUTH 123456789