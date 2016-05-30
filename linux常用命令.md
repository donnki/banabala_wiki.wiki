* [[查看、改变系统配置相关命令]]
* [[ls 列出文件目录（可以含子目录）及文件的完整路径]]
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
