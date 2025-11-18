SD16WU读取固件步骤如下，如能读出，希望分享你读出的固件：
***
### 准备：  
1. SWD烧写器。我买的这款：pdd搜“jlink-ob下载器 。带虚拟串口。STLINK、DAPLINK”  
![alt](https://github.com/ATang007ZH/SD16WU/blob/main/%E5%87%86%E5%A4%87/jlink-ob%E7%83%A7%E5%86%99%E5%99%A8.jpg?raw=true)  
有网友反馈：jlink离线烧录器正常可用。
2. 15p FPC软排线转接板。我买的[这款](https://item.taobao.com/item.htm?id=643820589305)  
![alt](https://github.com/ATang007ZH/SD16WU/blob/main/%E5%87%86%E5%A4%87/15pfpc%E8%BD%AC%E6%8E%A5%E6%9D%BF.jpg?raw=true)


3. jlink ob 烧写器驱动安装：  
此jlink ob 烧写器，要安装7.96a版驱动软件。安装时，勾选安装 usb驱动！这样安装的目录下会出现“USBDriver”目录。  
软件安装好后，usb驱动要手工更新：在设备管理器里，右键点击新出来的设备，选更新驱动，手工指向所安装的目录下的“USBDriver”目录，完成更新驱动！



***


### 硬件连接：   
jlink  ---        5v ---- 1/2脚  ---   SD16WU  
           地 ---- 3/4脚  
        SWDIO ---- 11脚  
        SWCLK ---- 12脚  

***

### 读取固件：  
点击 开始菜单\SEGGER - J-Link V7.96a\J-Flash V7.96a，打开J-Flash V7.96a
  
File  -  New project，  
Target device，点右边  ...  ，  
Device 栏输入  GD32F450，在下面列表里双击选取 GD32F450II  
点  OK  

Target  -  Manual Programming  -  Read back  -  Entire chip

等待读取完成。

File  -  save data file as...
存储类型选 HEX 或者 BIN，保存。