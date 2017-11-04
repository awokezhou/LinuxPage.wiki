# 概述
LRO(Large Receive Offload)，是 Linux net subsystem 提供的多种网络性能优化方法的一种，用于网络数据接收过程中，将网卡驱动接收上来的数据缓存成一个大包，一次性传给协议栈，以减少协议栈开销

如下图，LRO大致处于网卡驱动与协议栈之间

![LRO在net subsysten中的位置](https://github.com/awokezhou/LinuxPage/blob/LinuxPage_network/res/images/net_LRO_01.jpg)

## 关键代码分析

### 网卡驱动初始化
在网卡驱动初始化过程中，为netdev数据结构中的LRO管理器“lro_mgr”进行了初始化，设置了最大聚合数据包数量、聚合空间等内容，代码如下

```c
#ifdef CONFIG_XXX_LRO
	xxx_priv->lro_mgr.dev = dev;
        memset(&xxx_priv->lro_mgr.stats, 0, sizeof(xxx_priv->lro_mgr.stats));
        xxx_priv->lro_mgr.features = LRO_F_NAPI;
        xxx_priv->lro_mgr.ip_summed = CHECKSUM_UNNECESSARY;
        xxx_priv->lro_mgr.ip_summed_aggr = CHECKSUM_UNNECESSARY;
        xxx_priv->lro_mgr.max_desc = ARRAY_SIZE(xxx_priv->lro_arr);    /* lro_arr 是一个含有8个元素的数组 */
        xxx_priv->lro_mgr.max_aggr = 64;    /* 最大聚合包数为64 */
        xxx_priv->lro_mgr.frag_align_pad = 0;
        xxx_priv->lro_mgr.lro_arr = xxx_priv->lro_arr;    /* 指向lro_arr数组 */
        xxx_priv->lro_mgr.get_skb_header = rt_get_skb_header;
#endif
```
这里主要涉及到两个数据结构：LRO管理器`net_lro_mgr`和LRO聚合空间`net_lro_desc`，它们定义在kernel/include/linux/inet_lro.h中，

```c
struct net_lro_mgr {
	struct net_device *dev;
	struct net_lro_stats stats;

	/* LRO features */
	unsigned long features;
#define LRO_F_NAPI            1  /* Pass packets to stack via NAPI */
#define LRO_F_EXTRACT_VLAN_ID 2  /* Set flag if VLAN IDs are extracted
				    from received packets and eth protocol
				    is still ETH_P_8021Q */

	/*
	 * Set for generated SKBs that are not added to
	 * the frag list in fragmented mode
	 */
	u32 ip_summed;
	u32 ip_summed_aggr; /* Set in aggregated SKBs: CHECKSUM_UNNECESSARY
			     * or CHECKSUM_NONE */

	int max_desc; /* Max number of LRO descriptors  */
	int max_aggr; /* Max number of LRO packets to be aggregated */

	int frag_align_pad; /* Padding required to properly align layer 3
			     * headers in generated skb when using frags */

	struct net_lro_desc *lro_arr; /* Array of LRO descriptors */

	/*
	 * Optimized driver functions
	 *
	 * get_skb_header: returns tcp and ip header for packet in SKB
	 */
	int (*get_skb_header)(struct sk_buff *skb, void **ip_hdr,
			      void **tcpudp_hdr, u64 *hdr_flags, void *priv);

	/* hdr_flags: */
#define LRO_IPV4 1 /* ip_hdr is IPv4 header */
#define LRO_TCP  2 /* tcpudp_hdr is TCP header */

	/*
	 * get_frag_header: returns mac, tcp and ip header for packet in SKB
	 *
	 * @hdr_flags: Indicate what kind of LRO has to be done
	 *             (IPv4/IPv6/TCP/UDP)
	 */
	int (*get_frag_header)(struct skb_frag_struct *frag, void **mac_hdr,
			       void **ip_hdr, void **tcpudp_hdr, u64 *hdr_flags,
			       void *priv);
};
```
该结构体有一些标志位，几个函数指针，然后就是初始化中看到的最大包聚合数、聚合空间数量/指针等

```c
struct net_lro_desc {
	struct sk_buff *parent;
	struct sk_buff *last_skb;
	struct skb_frag_struct *next_frag;
	struct iphdr *iph;
	struct tcphdr *tcph;
	struct vlan_group *vgrp;
	__wsum  data_csum;
	__be32 tcp_rcv_tsecr;
	__be32 tcp_rcv_tsval;
	__be32 tcp_ack;
	u32 tcp_next_seq;
	u32 skb_tot_frags_len;
	u16 ip_tot_len;
	u16 tcp_saw_tstamp; 		/* timestamps enabled */
	__be16 tcp_window;
	u16 vlan_tag;
	int pkt_aggr_cnt;		/* counts aggregated packets */
	int vlan_packet;
	int mss;
	int active;
};
```
该结构体中含有几个sk_buff指针，应该是挂接数据包的时候使用的，还有一些和报头相关信息如ip报头、tcp报头、vlan信息等
从以上的初始化代码和两个数据结构来看，大致可以猜想到，数据包从网卡驱动进入LRO后，会将其绑定到LRO descriptor数组中，然后一个一个绑上去，直到聚合的数据包数量到达设定值后，一起发送给协议栈。但是LRO具体是怎么封装数据包的，主要是处理什么数据的，不同特性的数据怎么组合的，现在还不清楚，只能继续往下看



















