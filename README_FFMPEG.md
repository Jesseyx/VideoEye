# 编译注意事项

目前项目只支持32位编译，需要编译32位FFmpeg:
1. 复制`msys64/msys2_shell.cmd`为`msys2_shell_vs.cmd`找到`rem set MSYS2_PATH_TYPE=inherit`删掉`rem`
2. 因为要继承 VS 的环境变量，需要从 `Developer Command Prompt for VS 2019` 打开命令行
3. 定位到`msys64`目录下启动`.\msys2_shell_vs.cmd -ucrt64`

## 编译
```bash
# 当前编译版本：FFmpeg-n4.4.6
# configure
./configure --enable-gpl --enable-version3  \
 --prefix=./_install \
 --enable-shared \
 --toolchain=msvc --arch=i386

# make
make -j8

# install
make install
```

## 注意事项
1. `config.h`可能含有中文，需要使用记事本将编码改为`UTF8 with BOM`不然会报错`warning C4828: 文件包含在偏移 0x1ad 处开始的字符，该字符在当前源字符集中无效(代码页 65001)`
2. `fftools/ffprobe.c`, `fftools/cmdutils.c(1137)` 编译警告都是编码问题，可以参考上面的修改方案，不过可以忽略

## 参考文档
1. https://juejin.cn/post/7082070791314997278
2. https://trac.ffmpeg.org/wiki/CompilationGuide/MSVC