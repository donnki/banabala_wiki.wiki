* 查看、改变系统配置相关命令
</pre>
查看linux版本： 
lsb_release -a
查看当前目录下文件/文件夹大小
du -sh *
查看硬盘情况
df -ah
关闭linux防火墙(CentOS默认开启防火墙，导致局域网或外网无法访问80等端口)，可以使用以下命令直接关闭防火墙。。 CentOS下配置iptables防火墙,参考文章http://os.51cto.com/art/201103/249398.htm
/etc/init.d/iptables stop
或service iptables stop
修改网卡配置
vi /etc/sysconfig/network-scripts/ifcfg-eth0
开启、关闭自启动的服务
chkconfig httpd on/off
不过要注意的是，如果某个服务尚未被添加到chkconfig列表中，则现需要使用–add参数将其添加进去：
chkconfig –add postfix
如果要查询当前所有自动启动的服务，可以输入：
chkconfig –list
但是这样显示东西太多了，看起来很晕。如果只想看指定的服务怎么办呢？这个时候只需要在“–list”之后加上服务名就好了，比如查看httpd服务是否为自动启动，就输入：
chkconfig –list httpd
重启网络服务 执行命令
service network restart 或 /etc/init.d/network restart
</pre>
* ls 列出文件目录（可以含子目录）及文件的完整路径
<pre>
1、列出当前目录的文件、文件夹完整路径
   ls -1 |awk '{print i$0}' i=`pwd`'/'
2、列出当前目录及子目录的文件、文件夹完整路径
   ls -R |awk '{print i$0}' i=`pwd`'/'
2b） 列出当前目录及子目录下的文件夹完整路径
    ls -FR | grep /$ | sed "s:^:`pwd`/:" 
3、用find实现，好像运行要慢些
   find / -name "*.*" -exec ls {} \;
4、递归列出当前目录及子目录名称
    ls -FR | grep /$
5、递归列出当前目录及子目录名称，包括相关属性
    ls -lR | grep "^d"
    # drwxr-xr-x 3 idea idea  4096 Aug  2  2009 images
6、只列出当前目录下的子目录
    用ls只列出子目录
    ls -d */
</pre>
* [[awk命令]]
* 挂载U盘：
<pre>
fdisk -l
mount -t vfat /dev/sdb1 /mnt/udisk
</pre>
* [U盘安装win8(win7)+centos7双系统](http://jingyan.baidu.com/article/1709ad80b28cf74634c4f0d5.html)
* [增加swap分区大小](http://www.centoscn.com/CentOS/Intermediate/2014/0222/2446.html CentOS)
* [使用 RSA 密钥对进行 SSH 登录验证](https://wiki.tuna.tsinghua.edu.cn/SshKeyHowto)
* 查看某一端口的占用情况： lsof -i:端口号 <br>
* 停止firewall：systemctl stop firewalld.service <br>
* 禁止firewall开机启动：systemctl disable firewalld.service