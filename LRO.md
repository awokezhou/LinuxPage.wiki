# 概述
LRO(Large Receive Offload)，是 Linux net subsystem 提供的多种网络性能优化方法的一种，用于网络数据接收过程中，将网卡驱动接收上来的数据缓存成一个大包，一次性传给协议栈，以减少协议栈开销

如下图，LRO大致处于网卡驱动与协议栈之间

![LRO在net subsysten中的位置](https://github.com/awokezhou/LinuxPage/blob/LinuxPage_network/res/images/net_LRO_01.jpg)

## 关键代码分析

### 网卡驱动初始化
在网卡驱动初始化过程中，为netdev数据结构中的LRO管理器“lro_mgr”进行了初始化，设置了最大聚合数据包大小、