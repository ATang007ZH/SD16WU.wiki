SD16WU读取固件步骤如下，如能读出，希望分享你读出的固件：


***

jlink ob 烧写器驱动安装：
此jlink ob 烧写器，要安装7.96a版驱动软件。安装时，勾选安装 usb驱动！

软件安装好后，usb驱动要手工更新：在设备管理器里，右键点击新出来的设备，选更新驱动，手工指向所安装的目录下的“USBDriver”目录，完成更新驱动！



***


硬件连接：   
jlink  ---        5v ---- 1/2脚  ---   SD16WU  
           地 ---- 3/4脚  
        SWDIO ---- 11脚  
        SWCLK ---- 12脚  

***

读取固件：  
点击 开始菜单\SEGGER - J-Link V7.96a\J-Flash V7.96a，打开J-Flash V7.96a
  
File  -  New project，  
Target device，点右边  ...  ，  
Device 栏输入  GD32F450，在下面列表里双击选取 GD32F450II  
点  OK  

Target  -  Manual Programming  -  Read back  -  Entire chip

等待读取完成。

File  -  save data file as...
存储类型选 HEX 或者 BIN，保存。