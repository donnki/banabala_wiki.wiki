* 使用YUICompress
: 调用命令：java -jar yuicompressor-x.y.z.jar myfile.js -o myfile-min.js –charset utf-8 
: 相关地址：http://yui.github.io/yuicompressor/

* 使用Google Closure Compiler
: 调用命令：java  -jar ../tools/compiler.jar  --js ../bin/jscex.tmp.js  --js_output_file ../bin/jscex.tmp.min.js  --compilation_level ADVANCED_OPTIMIZATIONS
: 参数：Closure支持simple简单压缩和advanced高级压缩。
: 相关地址：http://blog.zhaojie.me/2011/04/compress-javascript-with-google-closure-compiler-in-advance-mode.html
<pre>
我们可以充分利用Closure Compiler在“高级”优化级别下的激进压缩方式，同时得到正确、高效、体积还很小的代码（补充：后来发现其实某些情况下可以使用定义常量的方式来简化预处理的步骤）。就拿jscex.js和jQuery Core进行比较（事先都去除注释及空白字符）：

“简单”压缩的jQuery Core（安全压缩）：减小30.83%体积（120.18KB => 83.13KB）。
“高级”压缩的jQuery Core（非安全压缩，不可用）：减小37.91%体积（120.18KB => 74.62KB）。
“高级”压缩的Jscex.js（非安全压缩，可用）：节省55.02%体积（12.14KB => 5.46KB）。
以上数据是从在线的Closure Compiler得出的结果，我也不知道为何效果不如本地明显。从本地压缩来看，jscex.js是25812字节，而jscex.min.js只有5585字节，有将近5倍的差距。

可惜的是，如果不是从代码编写及压缩一开始就考虑到Closure Compiler的诸多行为，我们只能使用“简单”的压缩方式来确保代码的正确性。如果要让一个现有的大段代码（例如jQuery）安全通过Closure Compiler的“高级”考验，这几乎是一件不可能的事情。
</pre>
----
* 总结
: 上述两个工具均基于 Java 的压缩打包工具，其中YUICompress优势是可以对css也进行打包，而缺点是压缩度不高，变量名都不会替换；而Closure Compiler则相反。
: 可以使用ant来管理打包，以下是一个build.xml文件的例子：
<pre>
<?xml version="1.0"?>
<project name="Javascript compress project" basedir="." default="compile">

 <taskdef name="jscomp" classname="com.google.javascript.jscomp.ant.CompileTask"
             classpath="/Users/pp3288/Developer/cocos2d-x-3.1.1/tools/cocos2d-console/bin/../plugins/project_compile/build_web/bin/compiler-1.6.jar"/>

    <target name="compile">
        <jscomp compilationLevel="simple" warning="quiet"
                debug="false" output="./js/game.min.js"
                >
            <sources dir="./js">
		        <file name="jquery-2.0.3.min.js"/>
                	<file name="enchant.min.js"/>        	
                	<file name="main.js"/>
            </sources>
        </jscomp>
    </target>
</project>
</pre>
