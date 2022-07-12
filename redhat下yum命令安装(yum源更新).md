### 1.检查是否安装yum包。查看RHEL是否安装了yum，若是安装了，那么又有哪些yum包：
    1. rpm -qa |grep yum

### 2.删除redhat自带的yum包
    1. rpm -qa|grep yum|xargs rpm -e --nodeps（不检查依赖，直接删除rpm包）
    1. rpm -qa |grep yum （查询确认）

### 3.下载新的yum包。使用Centos7.7的yum包
    1） 查看版本号和系统类别：
        cat /etc/redhat-release
    
    2）根据上一步，找到对应的yum包，然后下载。我的服务器对应的为：
        wget http://mirrors.163.com/centos/7/os/x86_64/Packages/yum-metadata-parser-1.1.4-10.el7.x86_64.rpm
        wget http://mirrors.163.com/centos/7/os/x86_64/Packages/yum-3.4.3-168.el7.centos.noarch.rpm
        wget http://mirrors.163.com/centos/7/os/x86_64/Packages/yum-plugin-fastestmirror-1.1.31-54.el7_8.noarch.rpm

    3）执行：
       rpm -ivh yum-metadata-parser-1.1.4-10.el7.x86_64.rpm yum-3.4.3-168.el7.centos.noarch.rpm yum-plugin-fastestmirror-1.1.31-54.el7_8.noarch.rpm

    4）更换yum源，将原有源删除或备份到别的目下下：
       1. cd /etc/yum.repos.d/
       1. wget  http://mirrors.163.com/.help/CentOS7-Base-163.repo
       1. vi CentOS7-Base-163.repo
       1. 编辑文件，把文件里面的$releasever全部替换为版本号：6（注意，不是7.7！）最后保存！
       1. mv rhel.repo rhel.repo.bak
       1. mv redhat.repo  redhat.repo.bak

### 4.清除原有缓存，重建缓存：
   1.  clean all
   1.  yum makecache
    
### 5.更新系统：
    yum update

感谢博主：https://blog.csdn.net/Jimi_zy/article/details/125008814