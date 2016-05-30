* [[Android Hack工具集]]
* 可以通过以下代码将当前目录下的libgame.so的symbols输出到~/Desttop/libgame_so_symbols文件里<br>
<code>
$NDK_ROOT/toolchains/arm-linux-androideabi-4.8/prebuilt/darwin-x86_64/bin/arm-linux-androideabi-readelf --dyn-syms libgame.so >~/Desktop/libgame_so_symbols
</code><br>
arm-linux-androideabi-readelf 是ndk提供的一个工具，支持多个参数，其中--dyn-syms是输出动态符号<br>
关于linux ELF的介绍，可以查看<br>
[ELF文件格式分析](http://staff.ustc.edu.cn/~sycheng/sst/exp_crack/ELF.pdf)
