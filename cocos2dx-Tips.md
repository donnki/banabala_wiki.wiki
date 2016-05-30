1.  mac下cc.UserDefault文件存放的路径为~/Library/Preferences/【包名】.plist
1.  分割TexturePacker生成的plist文件小工具，代码详见plist_split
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