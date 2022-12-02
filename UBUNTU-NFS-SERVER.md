### NFS server
NFS server可以看作是一个FILE SERVER,它可以让你的PC通过网络将远端的NFS SERVER共享出来的档案MOUNT到自己的系统中，在CLIENT看来使用NFS的远端文件就象是在使用本地文件一样。

### RPC（Remote Procedure Call）
NFS本身是没有提供信息传输的协议和功能的，但NFS却能让我们通过网络进行资料的分享，这是因为NFS使用了一些其它的传输协议。而这些传输协议用到这个RPC功能的。可以说NFS本身就是使用RPC的一个程序。
或者说NFS也是一个RPC SERVER.所以只要用到NFS的地方都要启动RPC服务，不论是NFS SERVER或者NFS CLIENT。这样SERVER和CLIENT才能通过RPC来实现PROGRAM PORT的对应。
可以这么理解RPC和NFS的关系：NFS是一个文件系统，而RPC是负责负责信息的传输。

### 安装NFS服务
执行以下命令安装NFS服务器，apt会自动安装nfs-common、rpcbind等13个软件包.

**sudo apt install nfs-kernel-server**

### 编辑/etc/exports文件
/data *(rw,sync,no_subtree_check,no_root_squash)

/storage    *(rw,sync,no_root_squash)
/lun01    *(rw,sync,no_root_squash)
/lun02    *(rw,sync,no_root_squash)
/lun03    *(rw,sync,no_root_squash)
/lun04    *(rw,sync,no_root_squash)


* Rw 该主机对该共享目录有读写权限
* Sync 资料同步写入到内存与硬盘中
* subtree_check 如果共享/usr/bin之类的子目录时，强制NFS检查父目录的权限（默认）
* no_subtree_check 和上面相对，不检查父目录权限
* Root_squash 客户机用root用户访问该共享文件夹时，将root用户映射成匿名用户
* No_root_squash 客户机用root访问该共享文件夹时，不映射root用户

### 重启nfs服务
**systemctl restart nfs-kernel-server.service**

### 检查nfs服务状态
**systemctl status nfs-kernel-server.service**

### 创建共享目录

* sudo mkdir -p /data

* sudo mkdir -p /storage

### 重启nfs服务
sudo service nfs-kernel-server restart

## 常用命令工具

在安装NFS服务器时，已包含常用的命令行工具，无需额外安装。

### 显示已经mount到本机nfs目录的客户端机器。

sudo showmount -e localhost

### 将配置文件中的目录全部重新export一次！无需重启服务。

sudo exportfs -rv

### 查看NFS的运行状态

sudo nfsstat

### 查看rpc执行信息，可以用于检测rpc运行情况

sudo rpcinfo

### 查看网络端口，NFS默认是使用111端口。

sudo netstat -tu -4