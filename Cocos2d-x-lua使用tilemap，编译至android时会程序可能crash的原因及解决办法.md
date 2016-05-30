编译至android后，运行程序后，进入到加载tilemap的场景时，可能会直接CRASH，NDK报错，log日志不可读

进入到proj.android目录，执行命令：
* adb logcat | ndk-stack -sym obj/local/armeabi/
可以看到dump出的日志信息，大致如下：
<pre>
********** Crash dump: **********
Build fingerprint: 'Xiaomi/libra_mione_plus/mione_plus:2.3.5/GINGERBREAD/2.3.6f:userdebug/test-keys'
pid: 1416, tid: 1445  >>> org.cocos2dx.hellolua <<<
signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 00000030
Stack frame #00  pc 00b68828  /data/data/org.cocos2dx.hellolua/lib/libcocos2dlua.so: Routine cocos2d::Texture2D::hasPremultipliedAlpha() const at /Users/pp3288/Documents/cocos/ApeRun/frameworks/runtime-src/proj.android/../../cocos2d-x/cocos//./renderer/CCTexture2D.cpp:526
Stack frame #01  pc 00a6622c  /data/data/org.cocos2dx.hellolua/lib/libcocos2dlua.so: Routine cocos2d::SpriteBatchNode::updateBlendFunc() at /Users/pp3288/Documents/cocos/ApeRun/frameworks/runtime-src/proj.android/../../cocos2d-x/cocos//./2d/CCSpriteBatchNode.cpp:577
Crash dump is completed
</pre>

网上搜索+猜测得出应该是TMX引用本地资源文件的问题：在ANDROID上TMX引用本地资源文件，图块和TMX没放在同一个目录，会导致上述问题。

解决办法是将TMX文件和引用的图片资源文件放到同一个目录里。。

[[category:cocos2dx]]
