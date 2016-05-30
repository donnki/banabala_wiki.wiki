[awk命令详解](http://www.cnblogs.com/ggjucheng/archive/2013/01/13/2858470.html linux)

awk命令工作流程是这样的：读入有'\n'换行符分割的一条记录，然后将记录按指定的域分隔符划分域，填充域。$0则表示所有域,$1表示第一个域,$n表示第n个域。默认域分隔符是"空白键" 或 "[tab]键"

举例1： 比如如下命令：

 ls -l | awk '{print $9}'  

:我们知道ls -l显示当前目录的所有文件详细信息，它的输出形如：
<pre>
drwxr-xr-x  4 pp3288  staff       136  1 18  2014 temp
drwxr-xr-x  6 pp3288  staff       204  6 25  2014 tempWorkSpace
</pre>
而awk以空白键或制表键分隔上面这两条记录，$9表示文件名，所以上面这条命令会输出:
<pre>
 temp
 tempWorkspace
</pre>

举例2：
` cat /etc/passwd |awk  -F ':'  '{print $1"\t"$7}'`
其中-F ":"表示以符号“:”为分隔符对每一行进入分隔
