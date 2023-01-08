### 1. 安装nvme-cli
sudo apt-get install nvme-cli

### 2. 查看nvme硬盘列表
sudo nvme list

### 3. 查看nvme硬盘详细信息
sudo nvme smart-log /dev/nvme0

sudo watch -n 1 nvme smart-log /dev/nvme0

sudo nvme smart-log /dev/nvme0 | grep "^temperature"

### 4. 其他工具
Smartctl(命令行)，gsmartcontrol(前者的图形化软件)，conky