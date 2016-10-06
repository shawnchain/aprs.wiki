# SM50 安装 TinyAPRS 

## 1. SM50引脚定义
![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/pinout_1.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/pinout_2.JPG)

## 2. TinyAPRS连接
  * 2 -> MIC
  * 3 -> PTT
  * 7 -> GND
  * 11 -> SPK


## 3. SM50写频优化
TinyAPRS接入的音频信号来自11脚。为了提高解码率，请确保改引脚被设置成无静噪(unmuted)。设置请参见下图：
![image](https://github.com/shawnchain/aprs/raw/master/doc/wiki/SM50_HOWTO/pin_setup.JPG)


## 4. 集成安装TinyAPRS  
SM50内部空间比较紧凑，用下面的方案可以把TinyAPRS安装到SM50中

  - 拆掉喇叭，空出来的位置放TinyAPRS
  - tinyAPRS供电接到电源线附近的7808模块上
  - 用一个塑料薄喇叭代替原来的喇叭，确保对讲功能完整
  - 制作两根屏蔽线缆，分别：
  
      - 连接SM50背后PIN16
      - 接出TinyAPRS的TTL引脚(方便接GPS或者iGate设备) 
      
  - 详细参见下图
  
![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_1.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_2.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_3.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_4.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_5.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_6.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/setup_7.JPG)

## 5. 发射信号优化
优化包括下面几个步骤

 - 提升SM50 MIC输入增益
 - 加大SM50的调制度
 - 调整TNC的输出电阻，确保电平在100mv以上.
 
    TinyAPRS的AFSK输出是通过几个电阻组成的简易DA电路来实现的，因此针对不同的发射机输入电路，TNC的输出电平可能会有所差异。最好的方式就是接上发射机后，用示波器查看TNC输出电平（即MIC引脚），确保在100 ~ 150mv左右为佳。在当前Rev02版本的TinyAPRS TNC板子，电位器直接调节到左侧最小位置即可。具体参见下面的设置图片。
    
![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/tx_setup_01.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/tx_setup_02.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/tx_setup_03.JPG)

![](https://raw.githubusercontent.com/shawnchain/aprs/master/doc/wiki/SM50_HOWTO/tx_setup_04.JPG)
