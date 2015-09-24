Welcome to the openwrt-fl2440 wiki!

## (一)源码目录分析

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
 ****参见README****
## (三) 开发过程
对于 openwrt 来说，主要是通过维护 patch 的方式来进行管理源代码的，其主要的代码是通过 download.pl 脚本下载文件，或通过 svn, git 等版本管理工具将代码下载到 dl 目录之后，解压到 build_dir 目录下，然后通过 quilt 来进行添加 patch 的方式来将源代码进行对应的修改。
    
### 1) 修改 linux kernel
对于 kernel 的修改，可以是直接新建新的 patch ，然后放到存放 patches 目录中；或者对已有的 patch 通过如下方式进行修改追加，然后替换相应的 patch 即可：

##### a) 进入 openwrt 工作目录，然后清理 kernel 编译之后的临时文件:

    $ cd openwrt-fl2440
    $ pwd
    /home/builder/openwrt-fl2440
    $ make target/linux/{clean,prepare}
    // 显示 linux 相关的配置，编译临时目录，并执行 prepare ，使用 quilt 打入相应的 patches

##### b) 进入 linux 编译目录，如果需要对某个 patch 进行修改，则需要通过如下方式 pop 出相应的 patches:

    $ cd build_dir/
    $ quilt pop

##### c) 修改相应文件，然后保存 patches , 最后将其添加到 linux 默认存放 patches 的目录中：

    $ quilt edit arch/arm/mach-s3c2440/Kconfig
    $ quilt refresh
    $ cp patches/*.patch ~/openwrt-fl2440/target/linux/s3c24xx/patches-2.6.32

经过上述修改即可修改相应文件。