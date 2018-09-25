内核编译（make）之后会生成两个文件，一个Image，一个zImage，其中Image为内核映像文件，而zImage为内核的一种映像压缩文件，Image大约为4M，而zImage不到2M
UImage是uboot专用的镜像文件，是在zImage前加上一个长度为64字节的头来说明内核的版本、加载位置、生成时间、大小等信息。在0x40后与zImage没有区别
64字节的头结构如下：
typedef struct image_header {
uint32_tih_magic;
uint32_tih_hcrc;
uint32_tih_time;
uint32_tih_size;
uint32_tih_load;
uint32_tih_ep;
uint32_tih_dcrc;
uint8_tih_os;
uint8_tih_arch;
uint8_tih_type;
uint8_tih_comp;
uint8_tih_name[IH_NMLEN];
} image_header_t;
uImage是用mkimage工具根据zImage制作而来 。
mkimage介绍：
u-boot里面的mkimage工具来生成uImage(源码包下面u-boot/tools/mkimage.c)
这里解释一下参数的意义：
-A ==> set architecture to 'arch'
-O ==> set operating system to 'os'
-T ==> set image type to 'type' “kernel或是ramdisk”
-C ==> set compression type 'comp'
-a ==> set load address to 'addr' (hex)
-e ==> set entry point to 'ep' (hex)（内核启动时在此位置查询完整的内核印象）
-n ==> set image name to 'name'
-d==> use image data from 'datafile'
-x ==> set XIP (execute in place，即不进行文件的拷贝，在当前位置执行)
对于ARM linux内核映象用法：
-A arm -------- 架构是arm
-O linux -------- 操作系统是linux
-T kernel -------- 类型是kernel
-C none/bzip/gzip -------- 压缩类型
-a 20008000 ---- image的载入地址(hex)，通常为0xX00008000
-e 200080XX---- 内核的入口地址(hex)，XX为0x40或者0x00
-n linux-XXX --- image的名字，任意
-d nameXXX ---- 无头信息的image文件名，你的源内核文件
uImageXXX ---- 加了头信息之后的image文件名，任意取
 
生成uImage文件：
把u-boot/tools下的mkiage文件把他copy到系统的/usr/local/bin目录下，这样就完成制作工具。然后在内核目录下运行make uImage若成功便可以在arch/arm/boot/下发现uImage文件
 
 
 
 
 
 
 MII (Media Independent Interface(介质无关接口)或称为媒体独立接口，它是IEEE-802.3定义的以太网行业标准。它包括一个数据接口和一个MAC和PHY之间的管理接口
 数据接口包括分别用于发送器和接收器的两条独立信道，每条信道都有自己的数据、时钟和控制信号。MII数据接口总共需要16个信号
管理接口是个双信号接口：一个是时钟信号，另一个是数据信号。通过管理接口，上层能监视和控制PHY。MII （Management interface）只有两条信号线
以太网媒体接口有：MII  RMII  SMII  GMII
MII：  
支持10兆和100兆的操作，一个接口由16根线组成，用4根线来传输数据。缺点是一个大端口的信号线太多，所以现在的交换机制作会用到一些从MII简化出来的标准，比如RMII，SMII，GMII
 
RMII：
RMII一个端口要求8根信号线，用2根线来传输数据。在数据的收发上比MII接口少了一倍的信号线，一般要求是50兆的总线时钟，RMII一般用在多端口的交换机，不是每个端口安排收发两个时钟，而是所有的数据端口公用一个时钟用于所有的端口的收发，节省端口的数目。RMII支持10兆和100兆的总线速度
 
SMII
由思科提出的一种媒体端口，比RMII更少的信号线数目，S表示串行意思，只用一根信号线传送发送数据，一根信号线传输接受数据，所以时钟上满足100。它的时钟频率很高，达到125兆。SMII一个端口仅用4根信号线完成100信号的传输，比起RMII差不多又少了一倍的信号线。SMII在工业界的支持力度是很高的。同理，所有端口的数据收发都公用同一个外部的125M时钟
 
GMII：
并行同步收发器。是千兆网的MII接口，24根信号线，采用是8根线来传输数据，工作时钟125MHz，
RGMII：

 
RMII口是用两根线来传输数据的，
　　MII口是用4根线来传输数据的，
　　GMII是用8根线来传输数据的。
　　GMII和RMII都是并行传输并需要随路时钟。
　　MII/RMII只是一种接口，对于10M线速,MII的速率是2.5M，RMII则是5M；对于100M线速，MII的速率是25M，RMII则是50M
 
 
 
 
3PSW以太网子系统
特性：
两个以太网端口选择G /信MII,RMII,RGMII接口
同步10/100/1000兆的操作
 
3PSW
Port0 是 Host Port
Port1 是 GMII0/RGMII0/RMII0接口
Port2 是 GMII1/RGMII1/RMII1接口
 
 
CPSW 结构：
3PSW以太网子系统外围兼容IEEE 802.3标准
 
