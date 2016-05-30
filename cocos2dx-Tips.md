1.  mac下cc.UserDefault文件存放的路径为~/Library/Preferences/【包名】.plist
1.  分割TexturePacker生成的plist文件小工具，代码详见plist_split
1. Cocos lua编译成luac后iOS 64位报错,使用Luajit将lua编译成二进制luac文件后，在32位IOS设备中运行正常，但是在64位IOS设备中运行（iPad Air、iPhone5s、6、6 plus）时，日志报错如下：
<pre>
cocos2d: [LUA ERROR] load "src/main.luac", error: syntax error during pre-compilation.
cocos2d: [LUA ERROR] [string "require "src/main.lua""]:1: module 'src/main.lua' not found:
    no field package.preload['src/main.lua']src/main.luac: bad header in precompiled chunk
    no file './src/main/lua.lua'
    no file '/usr/local/share/lua/5.1/src/main/lua.lua'
    no file '/usr/local/share/lua/5.1/src/main/lua/init.lua'
    no file '/usr/local/lib/lua/5.1/src/main/lua.lua'
    no file '/usr/local/lib/lua/5.1/src/main/lua/init.lua'
    no file './src/main/lua.so'
    no file '/usr/local/lib/lua/5.1/src/main/lua.so'
    no file '/usr/local/lib/lua/5.1/loadall.so'
    no file './src/main.so'
    no file '/usr/local/lib/lua/5.1/src/main.so'
    no file '/usr/local/lib/lua/5.1/loadall.so'
</pre>
原因是luajit暂时不支持64位编译。
解决办法:
在xcode工程中将Valid Architectures中去掉arm64选项，并将Build Active Architecture Only均设为No。
需要注意的是，要将所有lib库文件的编译均采用这种设置，否则将链接时将出现一大堆Undefined symbols for architecture armv7之类的错

1. Cocos2dx 3.3 lua require 找不到.luac的提示的解决办法
这因为在每次读lua文件的时候，都会先检查有没有同名后缀为.luac的二进制文件，如果没有找到就会提示这个错误。如果不需要这个功能，可以在\frameworks\cocos2d-x\cocos\scripting\lua-bindings\manual\Cocos2dxLuaLoader.cpp中修改cocos2dx_lua_loader函数，让引擎不再查找.luac即可
1. 使用Cocos lua加载本地JSON文件：
<pre>
require "json"
local jsonSrc = cc.FileUtils:getInstance():getStringFromFile("res/somefile.txt")
local jsonLuaTable = json.decode(jsonSrc)
</pre>
1.  开发中使用ClippingNode做遮罩，在Android真机调试的时候，发现遮罩失效了，经GOOLE，解决办法如下：
<br>
在游戏的主Activity里，加上下面这段代码
<pre>
    public Cocos2dxGLSurfaceView onCreateView() {
        Cocos2dxGLSurfaceView glSurfaceView = new Cocos2dxGLSurfaceView(this);
        glSurfaceView.setEGLConfigChooser(5, 6, 5, 0, 16, 8);
        return glSurfaceView;
    }
</pre>
1. 本地数据加密存储及校验
以下代码将key, value组合成一个字符串并生成sha1摘要码。
<pre>
std::string cypto_key_value(const char* key, const char *value) {
    char code[256], cypto[64];
    sprintf(code, "%s, %s", key, value);
	SHA1* sha1 = new SHA1();
	sha1->addBytes( code, (int)strlen( code ) );
	unsigned char* digest = sha1->getDigest();
    std::string str;
    int l = 20;
    while( l > 0 )
	{
		sprintf(cypto, "%02x", *digest );
        str += cypto;
		l--;
		digest++;
	}
    
	delete sha1;
    return str;
}

</pre>
将Key, Value和对应的摘要码本地保存，每次需要校验时，均去检查新生成的校验码是否能匹配本地存储的校验码。

* 遗留问题
# 只能做数据有效性校验，当数据被更改过后，无法读取回原来的值。解决办法：可以考虑将value值（v0表示）和hash码按一定次序拼成一个字符串存储，校验时将字符串还原成value值(v1)和hash码，检查hash码如果发现不匹配，则将v1再做一次检测，校验成功则证明玩家只改过value值，可以返回并写入新的v1值。如果校验失败则证明玩家将hash也改过，直接返回0。
