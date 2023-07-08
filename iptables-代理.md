安装iptables 
yum -y install iptables-services  && systemctl start iptables 

关闭selinux,firewalld 
1. vim /etc/sysctl.conf
将net.ipv4.ip_forward=0更改为net.ipv4.ip_forward=1
# sysctl -p  //使数据转发功能生效

2. iptables -t nat -A PREROUTING -d 10.0.97.2 -p tcp --dport 2002 -j DNAT --to-destination 14.8.6.3:2002

3. iptables -t nat -A POSTROUTING -d 14.8.6.3 -p tcp --dport 2002 -j SNAT --to 10.0.97.2