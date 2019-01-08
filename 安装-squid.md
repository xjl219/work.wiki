


查看ip
curl icanhazip.com

yum install -y squid

vim /etc/squid/squid.conf
初始化Squid


squid -z
启动命令与开机自启
# 启动
squid -s
 
#设置开机自启
chkconfig  squid on