Welcome to the openwrt-fl2440 wiki!

## (一)源码目录分析
===========================

    docs          openwrt 的简短介绍文档 tex 文档
    scripts       用于开发，编译，同步代码等相关的代码
    include       编译相关的核心 makefile 功能库
    package       运行库等相关 patch ，及编译 makefile
    target        平台相关 kernel， 编译工具链， sdk 等 patch, makefile 修改
    tools         编译工具
    toolchain     openwrt 自定义交叉编译器代码修改目录

在根目录下还有一些很重要的文件，比如 

    feeds.conf.default      feed 脚本的默认配置
    rules.mk                核心 makefile , 其中配置了一些 编译环境相关变量

## (二) 编译过程
===========================
 ****参见README****
## (三) 开发过程
===========================
对于 openwrt 来说，主要是通过维护 patch 的方式来进行管理源代码的，其主要的代码是通过 download.pl 脚本下载文件，或通过 svn, git 等版本管理工具将代码下载到 dl 目录之后，解压到 build_dir 目录下，然后通过 quilt 来进行添加 patch 的方式来将源代码进行对应的修改。
    