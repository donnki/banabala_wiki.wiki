==主要目的==
参考SDWebImage项目使用缓存的方法，深入理解缓存技术

==项目简介==
SDWebImage是一个Github上的iOS的开源库，提供了对UIImageView的加强(使用category分类)，支持UIImageView从网络加载图片。

它有以下特点&功能：
* 封装iOS原生的Cocoa Touch Framework，通过category机制强化UIImageView使其支持从网络加载图片，并进行缓存管理。
* 异步的图片下载类
* 自动异步缓存图片，支持内存缓存和物理缓存。
* 支持GIF动画
* 支持WebP格式
* 背景图片解压(?)
* 确保同一链接的图片不会被多次下载
* 确保失效链接的图片不会不停重复请求
* 确保不会卡住UI主线程
* 极佳的性能
* 使用GCD和ARC
* Arm64支持

==源码组织结构==
工程目录结构如下：

[[文件:SDWebImage01.png]]

其中：
* Downloader目录：相对独立的图片下载工具类
* Cache目录： 缓存类
* Utils目录： 工具类，包括
* Categories： cocoa touch framework增强的categories，包括对UIImage、UIImageView、UIButton、NSData、MKAnnotationView的增强

==源文件说明==
==知识点==
* 使用XCTest进行单元测试
* 使用NSOperation实现多线程
* 使用[[GCD]]实现多线程
* 使用NSURLConnection响应Http协议
