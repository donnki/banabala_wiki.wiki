### 使用cocos luacompile
:以下的加密方式需要手动对每一个源文件进行处理，而使用cocos命令可以对文件进行批理处理
:调用命令：'''''cocos luacompile -s src_dir -d dst_dir -v'''''
:对应的JS可以使用 '''''cocos jscompile'''''
:如有疑问，可对命令加-h参数

<pre>在项目文件目录下尝试
cocos luacompile -h查看帮助信息
cocos luacompile -s ./projects/MyLuaGame/src -d ./projects/MyLuaGame/src -e -k MyLuaKey -b MyLuaSign

./projects/MyLuaGame/src--》lua源文件目录

./projects/MyLuaGame/src--》生成luac存放目录

关于MyLuaKey及MyLuaSign的设置，见AppDelegate.cpp

stack->setXXTEAKeyAndSign("2dxLua", strlen("2dxLua"), "XXTEA", strlen("XXTEA"));  

修改对应的key及sign即可。</pre>

### 在xcode中自动编译lua文件并打包运行
在Build Phases中的Copy Bundle Resources之前加入一个编译配置，命名为Compile Lua Source，内容为：
:/Volumes/MacintoshHD/Users/Loy/Downloads/developer/cocos2d-x-3.2/tools/cocos2d-console/bin/cocos luacompile -s /Volumes/MacintoshHD/Users/Loy/LD_SVN/NewClient/SVN/src -d /Volumes/MacintoshHD/Users/Loy/LD_SVN/NewClient/src_compiled/src

这样运行时会自动编译好lua文件

###使用Luajit手动编译

* 编译luajit，这里并不是编译luajit的库，而是编译luajit的控制台程序，用作后面把lua脚本代码文件编译成字节码用。
:cd到工程目录$PROJECT/frameworks/cocos2d-x/external/lua/luajit

:注意，编译ANDROID库时，调用build_android.sh如果出现一串
:toolchains/x86-4.6/prebuilt/darwin-x86/bin/i686-linux-android-gcc: Command not found
:arm-linux-androideabi-4.6/prebuilt/darwin-x86/bin/arm-linux-androideabi-gcc: Command not found
:可能是因为build_android.sh里的设置有问题，因为我的系统是OSX 64位的ANDROID NDK，所以需要更改下面这一行：
:NDKP=$NDKVER/prebuilt/${host_os}-x86/bin/arm-linux-androideabi-
:改为
:NDKP=$NDKVER/prebuilt/${host_os}-x86_64/bin/arm-linux-androideabi-

*  输入make
这时会在src文件夹下生成可执行文件luajit
* 有了luajit这个可执行文件，我们就可以拿它编译lua脚本了。
:这时cd进src目录
:　　输入./luajit -b $SOURCE/hello1.lua $DEST/hello1.lua
:　　$SOURCE/hello1.lua是要编译的源文件，$DEST/hello1.lua是编译后的hello1.lua
* 把编译后hello1.lua加到工程里，就可以直接当成普通的脚本一样运行。

* 在cocos code ide里使用编译后的lua文件，IDE会提示有错，但不影响正常使用

[[category:cocos2dx]]
