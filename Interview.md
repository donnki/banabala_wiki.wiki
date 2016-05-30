
## Linux C、C++编程
* write函数的要点。write和fwrite+fflush的异同
* 如何保障write一定写入到磁盘了
* 信号的投递（不可靠、可靠）
* 信号会发送到哪个线程
* 如何控制只有一个线程能访问某个资源（mutex，semaphore)
* 虚函数表的具体实现。
* 重载和多态怎么实现的？ 
* 引用在C++中是不是必不可少的？为什么？
* TCP三次握手，socket建立流程
* accept函数是否包含TCP的三次握手?
* [[Banabala Network Engineer Interview]]

## IOS
* 信号机制
* runtime，内存管理，优化，64位下nsnumber的优化。
* runloop的问题，runloop中的事件优先级高还是自己的线程回调高。
* NSThread和NSTimer
* 布局上用什么来兼容不同尺寸屏幕？各有什么好处？
* strong和weak的区别？
* GCD与多线程
* 核心动画、网络上传，多线程，设计模式，图片压缩、上传，地图、网络、响应链。
* 设计一个progress bar解决方案。
* 设计一个popup view。
* 从设计模式的角度分析Delegate、Notification、KVO的区别。
* 设计一个方案来检测KVO的同步异步问题。willChange和 didChange的不同点，有没有其他地方也有类似情况。
* 多线程死锁，优先级翻转，线程池等。
* UITableView的手动实现？cell复用的原理
*[100个iOS开发/设计面试题汇总，你将如何作答？](http://j.news.163.com/docs/99/2015012114/AGG93P3690013P37.html)
* [[BanabalaGames IOS Interview]]
* [你能用到的iOS面试题(一)](http://www.jianshu.com/p/c22886db98ec)
* [你能用到的iOS面试题(二)](http://www.jianshu.com/p/da931f159f14)
* [你能用到的iOS面试题(三)](http://www.jianshu.com/p/aeacaebf75bc)

## Java、Android
* hashset和treeset的差异
* jni 队列 GC java注解 数组与链表区别 哈希冲突 handler机制 同步
* Java内存模型
* Android listview控件的橡皮筋效果是如何实现的？
* onSaveInstance()的使用场景？

## cocos2dx
* cocos2d-x是怎样实现跨平台？
* cocos2d-x 程序的结束流程？
* cocos2d-x内存管理？
* Cocos2d-x中autorelease和release的区别
* 如何处理内存泄露，处理内存泄露有哪些检测工具，如何针对crash后的游戏声称报告发送回服务器
* Cocos2d-x 3版本的特性？
* C++ 11的特性？
* 阐述cocos2d-x 中CCScene CCLayer CCSprite CCNodee
* 简述CCSpriteframeCache   CCSpriteBatchNode，并说出CCNode，CCSprite是如何实现绘制的？
* cocos2d-x的屏幕适配解决方案？
* cache机制原理是什么？
* 减少内存开销的方法有哪些，图片压缩方法有哪些 及时释放，减少泄露，重用资源，延迟加载，分部加载等
* Cocos2d-x中使用的各种设计模式
* 游戏中的状态机的设计，动画曲线的设计，相机的移动，游戏中如何使用MVC之类
* 如何对手机游戏进行优化: 内存优化帧数优化，内存优化和运存优化。

## 设计模式

## 数据结构
* 二叉树的深度优先和广度优先遍历算法
* B树、B+树
* 决策树
* 平衡二叉树的左旋和右旋
* 动态规划的基本思想

## 算法题
* 排序算法，快速排序
* 写程序：找出数组中第二大的数
* 有一个a[1000]的数组，存放1-1000的数，现在有一个数重复了，用一个时间复杂度为N的算法找到重复的数值
* fabonacci数列非递归实现
* 给定一个字符串，例如abc123de4f67,把里面所有的数字字串找出来，并且存贮起来，例如你要把123，4，67找出来，放到3个char型数组里。
* char a[] char b[]两个数组a中的元素b中都有，怎么高效的找出b中的但不在a中的元素。
* 用非递归方式实现二叉树的遍历。
* 链表就地逆置
* 两个字符串，打印A有B没有的字符

## 综合
* 百度搜索提示功能用什么数据结构实现；
* C/S模式中有10w以上的长连接，问服务器怎么处理？
* 一个项目是如何构想 如何设计的？
* 有一个亿级别的APP需要统计用户行为的日志系统。不使用数据库，只是使用普通文件，设计一个系统，关于内存映射文件。
* 一个文件有1kw个QQ号 另一个文件有10亿的QQ号 如何求这2个文件的并交差
* 操作系统里多进程是如何实现的

## 项目管理
* 有的大牛开发面对一些bug时会说这个bug一般情况不会出现，而他的沟通能力又比较强，那作为Team Leader你会怎么办？
* 假如你是PD,产品上线还有15天,可是产品出现问题,至少要30天才能搞定,怎么办？
