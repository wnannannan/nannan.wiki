## 一概述

         uboot下常用命令主要包括信息查询，内核引导，内存操作，nandflash操作等等

当然那些特别频繁又容易使用的命令,就列出算啦比如：saveenv,setenv,printenv,ping,reset,dhcp(uboot动态下动态分配ip).

## 二相关命令介绍

### 1 信息查询命令

         常用查询命令有bdinfo,coninfo,iminfo和mmcinfn等等

bdinfo:   主要用来查询板卡的arch\_number,内存等基本信息,

下图1是详细输出



         另外说说arch\_number的意义，在移植内核和uboot的时候需要在arch/arm/tools/mach-types添加该板卡的arch\_number，同时必须保证内核和uboot的arch\_number一致否则内核无法启动

coninfo:  查询调试终端信息

iminfo :   一般用来查看上面某个内存地址上image的头信息,一般是内核头信息，下图2是

         详细输出

      
                         图2

mmcinfo: 查询uboot所识别的mmc卡的相关信息比如mmc总线位宽，是否为高速传输等

         等下面是详细输出
### 2 内核引导命令

     内核引导命令主要包括boot,bootp,bootm命令等等

     boot命令和bootp命令一样,通知uboot执行已经设置好的bootcmd

     bootm 在指定的DDR地址启动相应的image一般是将内核从某个介质中读入DDR中，然后bootm内核比如tftp 0x81000000 uImage;bootm 0x81000000,上述命令的意义就是首先通过tftp命令下载内核到0x81000000地址，然后执行该image

     source :执行某个内存地址上的uboot脚本比如source 0x80900000

### 3 内存操作命令

   内存操作命令主要是cmp(内存比较),cp(内存拷贝),md(内存显示),mw(填充内存),mtest(内存测试)等等

   cmp  : cmp(.b ,.w ,.l )  addr1 addr2 count 其中b,w,r是命令的后缀表示是按字节，半字，字执行.比如cmp.b 0x81000000 0x80000000 16上述命令是按字节比较两处地址上内容的异同

   cp    : cp(.b ,.w ,.l )  src  dst count 表示将地址src上的内容拷贝到地址dst上，拷贝10

   md   : md(.b ,.w ,.l )  addr  count  内存显示命令比如md.b 0x81000000 10显示地址0x81000000上的内容，显示10个字节的内容,假如只执行md 0x81000000命令，则默认会显示256字节的数据

   mw   : mw(.b ,.w ,.l )  addr value count看如下命令mw.b 0x81000000 0xff 0x400

          表示从0x81000000地址开始的0x400字节里都填充0xff

   mtest  : 内存测试使用

   mtest \&lt;start-address\&gt; \&lt;end-address\&gt; \&lt;test pattern\&gt; \&lt;# of iterations\&gt;

   mtest 0x80000000 0xA0000000 0xaa55aa55 3

mtest 0xA0000000 0xC0000000 0xaa55aa55 3

### 4 nandflash操作命令

  nandflash操作命令主要是flash擦除，读，写,ecc校验等命令

  nand info :  查看nandflash芯片信息包括数据线位宽一般8或者是16等

  nand erase:  nandflash使用之前必须先擦除,遇到坏块会标记以下是使用实例

             nand erase 0x00280000 0x300000擦除nandflash上起始地址为0x00280000,长度为0x300000的flash空间

  nand scrub: 作用和nand erase差不多，但是会将坏块信息也擦除掉


  nand write:  将数据从ddr上的某个地址写入flash中间比如

             nand write 0x81000000 0x00280000 0x300000将DDR地址为0x81000000上的数据写入到nandflash 地址0x00280000上，写入长度为0x30000

  nandecc  : 在读写flash之前需要先设置好该flash的ecc校验方法,否则可能导致很严重的错误，以下是设置ecc校验的命令nandecc hw 2设置nandflash的ecc校验是硬件校验具体为BCH8(4位校验码)

            nandecc hw 0设置nandflash的校验方法是硬件校验具体是汉明码(1位校验码)

            nandecc sw 设置nandflash的校验方法是软件校验