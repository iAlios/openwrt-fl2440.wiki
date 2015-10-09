Openwrt Make 命令
====
### 编译相关
1) 编译单个包

    $ make package/<name>/compile V=s

2) 重新编译(注意逗号左右无空格)

    $ make package/<name>/{clean,compile,install} V=s

3) 配置 kernel

    $ make kernel_menuconfig

4) 编译 kernel

    $ make target/linux/{clean,prepare,compile,install} V=s

### 清理相关
1) 清理单个包

    $ make package/<name>/{clean} V=s

2) kernel 清理并打上 patch

    $ make target/linux/{clean,prepare}

3) 清理 bin 和 build_dir 目录

    $ make clean

4) 清理 bin, build_dir, staging_dir, toolchain 及 logs 目录

    $ make dirclean

5) 清理所有内容, 代码回到基本状态

    $ make distclean

### 代码更新
主要还是通过 scripts/feed update -a 的方式来进行更新，然后 scripts/feed install -a 之后才会有效，所以在更新了独立仓储的 u-boot 代码之后，需要走上面两不来进行代码的同步，当然这时候还需要对 uboot 对应目录下的 Makefile 文件的 VERSION 相关变量进行更新，否则代码虽然获取了最新的，但根据 VERSION 的内容则停留在上个版本。