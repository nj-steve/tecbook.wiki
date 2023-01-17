## Ubuntu 关闭桌面
## 1. 关闭用户图形界面 关闭桌面
1. sudo systemctl set-default multi-user.target
1. sudo reboot

## 2. 开启用户图形界面 开启桌面
1. sudo systemctl set-default graphical.target
1. sudo reboot

### 卸载桌面
1. sudo apt-get remove gnome-shell
1. sudo apt-get remove gnome
1. sudo apt-get autoremove
1. sudo apt-get purge gnome
1. sudo apt-get autoclean
1. sudo apt-get clean