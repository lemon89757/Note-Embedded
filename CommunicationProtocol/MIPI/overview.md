# overview
*MIPI, Mobile Industry Processor Interface*，即移动产业处理器接口。由 *ARM、Nokia、ST* 和 *TI* 等公司成立的一个联盟。

[MIPI 官网](https://www.mipi.org/)

*MIPI* 通过定义一套协议和标准（如 *MIPI DSI, MIPI CSI, MIPI I3C* 等），满足各个子系统之间互联，确保不同公司开发的产品可以兼容连接，减少协议标准。
![](../../img/overview/261214-100938.png)

## MIPI 框架

*MIPI* 主要包括四个方面：
![](../../img/overview/261214-101054.png)

## MIPI 多媒体
*MIPI* 多媒体部分：
![](../../img/overview/261214-101201.png)

- 摄像头，应用层有 *CCS*，协议层主要有 *CSI-2、CSI-3*，物理层有 *A-PHY、C-PHY、D-PHY* 和 *M-PHY*。
- 屏幕，应用层有 *DCS*，协议层主要有 *DSI*，物理层有 *A-PHY、C-PHY、D-PHY*。
- 触摸，应用层有 *TCS*，协议层是 *I3C*。
- 存储，*UFS* 协议，这个是目前手机以及平板上最常用的存储协议，物理层为 *M-PHY*。
- 音频，协议层有 *SLIMIbus* 和 *SoundWire*。

多媒体部分用的最多就是 *DSI* 和 *CSI*，前者应用于屏幕，后者用于摄像头。对应的物理层协议有 *A-PHY、C-PHY、D-PHY* 和 *M-PHY*。
- *D-PHY*: 目前用的最多的接口，不管是摄像头还是屏幕。*D-PHY* 接口为 *1/2/4 lane*，外加一对时钟线。数据线和时钟线都是差分线，为电流驱动型，不同版本的*D-PHY* 速度不同。比如 *RK3568* 用的 *V1.2* 版本的 *D-PHY* 单 *lane* 最高可到 *2.5Gbps*(使用 *deskew* 校准)。*D-PHY* 最多 10 根线，有专门的时钟线来进行同步。
- *C-PHY*：随着屏幕和摄像头的分辨率以及帧率越来越高，*D-PHY* 的带宽越来越不够用。*C-PHY* 应运而生，*C-PHY* 接口是 *1/2/3 Trio*，每个 *Trio* 有 3 根线，最高 9 根线，没有专用的时钟线了。
- *A-PHY*：主要为汽车自动驾驶而生，数据传输距离一般比较长。*C-PHY* 和 *D-PHY* 的距离太短，最多不超过 *15CM*；*A-PHY* 用于长距离、超高速的汽车应用中，比如 *ADAS*、自动驾驶系统（*ADS*）、车载信息娱乐系统（*IVI*）和其他环绕传感器。
- *M-PHY*：目前主要用在 *USF* 存储中。

## MIPI Control&Data
![](../../img/overview/261214-101806.png)

主要是 *RF*、电源管理以及 *I3C* 通信接口相关的协议

## MIPI chip-to-chip Inter Process Communications
![](../../img/overview/261214-101929.png)

## MIPI Debug&Trace
![](../../img/overview/261214-102011.png)

## 参考
1. 正点原子-ATK-DLRK3568嵌入式Linux驱动开发指南V1.4