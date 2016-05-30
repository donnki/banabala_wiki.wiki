有时候引用的References Resouces文件夹不会随xcode编译而重新部署到APP里，导致当这些文件夹里的数据发生变更时，需要执行xcode clean过以后才能看到更改的效果。工程小的时候还好，当cocos2dx的工程需要这样clean后重新编译一次的时候，编译时间动辄10分钟起。。非常痛苦。。。

经过查资料，发现这个问题的根源是References Resouce文件夹里的文件发生变化时，文件夹本身的修改时间仍然不会变，这样就导致xcode以为没有发生变化，于是就没将新文件复制到app里。。。解决的办法是：

在xcode工程的Building Phase里，增加一项Phase： Run Script，并把它拉到Copy Bundle Resources之前，Run Script的内容改成：
 touch -cm ${SRCROOT}/../../YOUR_RESOURCE_DIR

注：touch命令中，-c参数表示不创建文件，-m参数表示修改时间
