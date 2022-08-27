### 安装客户端工具
需要执行以下命令，安装nfs-common软件包。apt会自动安装nfs-common、rpcbind等12个软件包.

**sudo apt install nfs-common**

### 查看NFS服务器上的共享目录
显示指定的（192.168.94.54）NFS服务器上export出来的目录.

**sudo showmount -e 192.168.94.54**

### 创建本地挂载目录

* sudo mkdir -p /mnt/data

* sudo mkdir -p /mnt/storage

### 挂载共享目录
将NFS服务器192.168.94.54上的目录，挂载到本地的/mnt/目录下:

* sudo mount -t nfs 192.168.94.54:/data /mnt/data

* sudo mount -t nfs 192.168.94.54:/logs /mnt/storage