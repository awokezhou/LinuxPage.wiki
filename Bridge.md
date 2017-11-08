# 概述
本文通过对Linux Bridge相关源码进行分析，梳理Bridge框架和原理、数据转发和学习机制，主要内容包括brctl命令、Bridge初始化、Bridge添加操作、Bridge绑定网卡操作和Bridge数据处理流程

# brctl源码分析
Linux环境下配置Bridge的命令为brctl，其源码位于busybox/networks/brctl.c文件，brctl的命令用法为

|命令| 参数| 作用|
|--|-----|------|
brctl addbr | br_name | 为系统添加一个名为“br_name”的网桥设备|
brctk addif | br_name if_name | 为名为“br_name”的网桥设备绑定一个名为“if_name”的网络接口|

最简单的一个应用场景，假如系统里有两个网络接口，eth0和eth1，如何做到两个接口数据互通呢？

```bash
brctl addbr br0
brctl addif br0 eth0
brctl addif br0 eth1
ifconfig 192.168.1.1 netmask 255.255.255.0 up
```

这样就将eth0和eth1都绑定到了br0这个网桥设备上，br0可以理解为一个软交换机，它有两个端口，分别为eth0和eth1，从任何一个端口进来的数据，对其源mac进行学习，根据目的mac进行转发，在内核中维护一个桥接表

那么它是如何实现这些功能的呢，先来看一下busybox中的brctl在做addbr和addif时都做了什么
```c
	br = *argv++;

	if (key == ARG_addbr || key == ARG_delbr) { /* addbr or delbr */
		ioctl_or_perror_and_die(fd,
				key == ARG_addbr ? SIOCBRADDBR : SIOCBRDELBR,
				br, "bridge %s", br);
		goto done;
	}

	if (!*argv) /* all but 'addif/delif' need at least two arguments */
		bb_show_usage();

	strncpy(ifr.ifr_name, br, IFNAMSIZ);
	if (key == ARG_addif || key == ARG_delif) { /* addif or delif */
		brif = *argv;
		ifr.ifr_ifindex = if_nametoindex(brif);
		if (!ifr.ifr_ifindex) {
			bb_perror_msg_and_die("iface %s", brif);
		}
		ioctl_or_perror_and_die(fd,
				key == ARG_addif ? SIOCBRADDIF : SIOCBRDELIF,
				&ifr, "bridge %s", br);
		goto done_next_argv;
	}
```

以上代码节选了brctl.c中addbr和addif操作的一段，当输入addbr、delbr、addif、delif时，都会调用ioctl_or_perror_and_die()这个函数来处理，向这个函数传的参数有所变化，ioctl_or_perror_and_die()函数实际上就是调用了一个ioctl将参数传递到内核，如下
```c
int FAST_FUNC ioctl_or_perror_and_die(int fd, unsigned request, void *argp, const char *fmt,...)
{
	int ret;
	va_list p;

	ret = ioctl(fd, request, argp);
	if (ret < 0) {
		va_start(p, fmt);
		bb_verror_msg(fmt, p, strerror(errno));
		/* xfunc_die can actually longjmp, so be nice */
		va_end(p);
		xfunc_die();
	}
	return ret;
}
```
总结一下，不同操作命令下，向内核传递的ioctl类型和传递值分别为

|命令| ioctl参数| 传递值|
|----|-----|------|
brctl addbr | SIOCBRADDBR | 网桥设备名称 |
brctl delbr | SIOCBRDELBR | 网桥设备名称 |
brctl addif | SIOCBRADDIF | ifr结构，网桥设备名称放在ifr.ifr_name中，要绑定的网络接口index放在ifr.ifr_ifindex中 |
brctl delif | SIOCBRDELIF | ifr结构，网桥设备名称放在ifr.ifr_name中，要解绑的网络接口index放在ifr.ifr_ifindex中 |

# Brideg源码分析
梳理清楚了brctl命令的传参情况，进入kernel代码里看看Bridge是怎么运行的
## Bridge初始化
先分析一下初始化代码。Bridge相关代码位于net/bridge/下，其初始化代码位于br.c中
```c
static int __init br_init(void)
{
	int err;

	err = stp_proto_register(&br_stp_proto);
	if (err < 0) {
		pr_err("bridge: can't register sap for STP\n");
		return err;
	}

	err = br_fdb_init();
	if (err)
		goto err_out;

	err = register_pernet_subsys(&br_net_ops);
	if (err)
		goto err_out1;

	err = br_netfilter_init();
	if (err)
		goto err_out2;

	err = register_netdevice_notifier(&br_device_notifier);
	if (err)
		goto err_out3;

	err = br_netlink_init();
	if (err)
		goto err_out4;

	brioctl_set(br_ioctl_deviceless_stub);

#if defined(CONFIG_ATM_LANE) || defined(CONFIG_ATM_LANE_MODULE)
	br_fdb_test_addr_hook = br_fdb_test_addr;
#endif

	return 0;
err_out4:
	unregister_netdevice_notifier(&br_device_notifier);
err_out3:
	br_netfilter_fini();
err_out2:
	unregister_pernet_subsys(&br_net_ops);
err_out1:
	br_fdb_fini();
err_out:
	stp_proto_unregister(&br_stp_proto);
	return err;
}
module_init(br_init)
module_exit(br_deinit)
```

在最下方可以看到，Bridge和网络子系统不同，是以module方式被内核加载的，由于在对内核做make menuconfig操作时，将Bridge选择为了静态module，所以这段初始化代码在Linux系统启动时，就会被加载

首先是调用了一个stp_proto_register()函数，没有仔细研究过，应该是和生成树协议相关的东西

接下来调用了br_fdb_init()函数，fdb很重要(后面会专门分析)，指的就是Bridge的桥接表，这里对其做了初始化
```c
static struct kmem_cache *br_fdb_cache __read_mostly;
int __init br_fdb_init(void)
{
	br_fdb_cache = kmem_cache_create("bridge_fdb_cache",
					 sizeof(struct net_bridge_fdb_entry),
					 0,
					 SLAB_HWCACHE_ALIGN, NULL);
	if (!br_fdb_cache)
		return -ENOMEM;

	get_random_bytes(&fdb_salt, sizeof(fdb_salt));
	return 0;
}
```
调用kmem_cache_create()为br_fdb_cache这个指针分配了一段缓存空间，猜测是为了增强转发性能

接着调用了register_pernet_subsys()，这个没研究过

调用br_netfilter_init()初始化netfilter，在数据包流经的几个点挂接了钩子函数，应用层有一个ebtables工具，与Bridge里的netfilter相结合，来做一些mac层的转发规则，非常类似于iptables的做法
```c
int __init br_netfilter_init(void)
{
	int ret;

	ret = nf_register_hooks(br_nf_ops, ARRAY_SIZE(br_nf_ops));
	if (ret < 0)
		return ret;
#ifdef CONFIG_SYSCTL
	brnf_sysctl_header = register_sysctl_paths(brnf_path, brnf_table);
	if (brnf_sysctl_header == NULL) {
		printk(KERN_WARNING
		       "br_netfilter: can't register to sysctl.\n");
		nf_unregister_hooks(br_nf_ops, ARRAY_SIZE(br_nf_ops));
		return -ENOMEM;
	}
#endif
	printk(KERN_NOTICE "Bridge firewalling registered\n");
	return 0;
}
```

然后调用了register_netdevice_notifier()，这个也没研究过

调用br_netlink_init()，注册了netlink消息，应该是提供用户空间程序处理钩子函数的结构，比如ebtables

最后调用了brioctl_set(br_ioctl_deviceless_stub)，这个函数也很重要，brctl的ioctl实际调用的就是这里
```c
void brioctl_set(int (*hook) (struct net *, unsigned int, void __user *))
{
	mutex_lock(&br_ioctl_mutex);
	br_ioctl_hook = hook;
	mutex_unlock(&br_ioctl_mutex);
}
```

这里就是用一个全局变量函数指针br_ioctl_hook指向函数br_ioctl_deviceless_stub()，ioctl的调用与这个hook的关系在net/socket.c的socket_ioctl()函数中
```c
static long sock_ioctl(struct file *file, unsigned cmd, unsigned long arg)
{
    ......
	case SIOCBRADDBR:
	case SIOCBRDELBR:
		err = -ENOPKG;
		if (!br_ioctl_hook)
			request_module("bridge");

		mutex_lock(&br_ioctl_mutex);
		if (br_ioctl_hook)
			err = br_ioctl_hook(net, cmd, argp);
		mutex_unlock(&br_ioctl_mutex);
		break;
    ......
}
```
也就是说，brctl的ioctl参数为SIOCBRADDBR和SIOCBRDELBR时，实际上调用的是br_ioctl_deviceless_stub()这个函数

总结一下，Bridge在内核中是以模块的方式加载的，在其初始化函数中，主要做了这样几件事
1. STP相关东西的初始化
2. 为桥接表分配了一块缓存空间
3. 注册了一个ernet子系统什么的
4. 注册钩子函数
5. 注册了notifier什么的
6. netlink初始化
7. 提供ioctl接口br_ioctl_deviceless_stub()

## 添加/删除网桥设备
由刚才的分析可以知道，要搞清楚内核是如何添加或删除一个网桥设备的，就要分析br_ioctl_deviceless_stub()这个函数
```c
int br_ioctl_deviceless_stub(struct net *net, unsigned int cmd, void __user *uarg)
{
	switch (cmd) {
	case SIOCGIFBR:
	case SIOCSIFBR:
		return old_deviceless(net, uarg);

	case SIOCBRADDBR:
	case SIOCBRDELBR:
	{
		char buf[IFNAMSIZ];

		if (!capable(CAP_NET_ADMIN))
			return -EPERM;

		if (copy_from_user(buf, uarg, IFNAMSIZ))
			return -EFAULT;

		buf[IFNAMSIZ-1] = 0;
		if (cmd == SIOCBRADDBR)
			return br_add_bridge(net, buf);

		return br_del_bridge(net, buf);
	}
	}
	return -EOPNOTSUPP;
}
```
这个函数的最后一个参数uarg就是用户空间传下来的值，即要添加的网桥设备名称，通过copy_from_user()拷贝到了buf中。如果是添加操作，会调用br_add_bridge()，如果是删除操作，会调用br_del_bridge()

### 添加网桥设备
添加网桥设备的函数br_del_bridge()，代码如下
```c
int br_add_bridge(struct net *net, const char *name)
{
	struct net_device *dev;
	int ret;

	dev = new_bridge_dev(net, name);
	if (!dev)
		return -ENOMEM;

	rtnl_lock();
	if (strchr(dev->name, '%')) {
		ret = dev_alloc_name(dev, dev->name);
		if (ret < 0)
			goto out_free;
	}

	SET_NETDEV_DEVTYPE(dev, &br_type);

	ret = register_netdevice(dev);
	if (ret)
		goto out_free;

	ret = br_sysfs_addbr(dev);
	if (ret)
		unregister_netdevice(dev);
 out:
	rtnl_unlock();
	return ret;

out_free:
	free_netdev(dev);
	goto out;
}
```
函数new_bridge_dev()返回时，已经创建好了一个网络设备，可以发现，Bridge设备使用的数据结构也是net_device

调用SET_NETDEV_DEVTYPE()这个宏，将net_device的类型设置为&br_type，看看是怎么做的
```c
#define SET_NETDEV_DEVTYPE(net, devtype)	((net)->dev.type = (devtype))
```
其实就是用&br_type对net_device的type赋值，那&br_type又是什么呢
```c
static struct device_type br_type = {
	.name	= "bridge",
};
```
其实就是把net_device的type当作一个指针来用了，记录br_type这个全局结构的地址

然后调用register_netdevice()向内核注册创建好的网桥设备，再调用br_sysfs_addbr()将网桥添加到sys文件系统，这里没怎么研究

所以添加操作的核心封装在new_bridge_dev()这个函数中，看看它是怎么实现的
```c
static struct net_device *new_bridge_dev(struct net *net, const char *name)
{
	struct net_bridge *br;
	struct net_device *dev;

	dev = alloc_netdev(sizeof(struct net_bridge), name,
			   br_dev_setup);

	if (!dev)
		return NULL;
	dev_net_set(dev, net);

	br = netdev_priv(dev);
	br->dev = dev;

	br->stats = alloc_percpu(struct br_cpu_netstats);
	if (!br->stats) {
		free_netdev(dev);
		return NULL;
	}

	spin_lock_init(&br->lock);
	INIT_LIST_HEAD(&br->port_list);
	spin_lock_init(&br->hash_lock);

	br->bridge_id.prio[0] = 0x80;
	br->bridge_id.prio[1] = 0x00;

	memcpy(br->group_addr, br_group_address, ETH_ALEN);

	br->feature_mask = dev->features;
	br->stp_enabled = BR_NO_STP;
	br->designated_root = br->bridge_id;
	br->root_path_cost = 0;
	br->root_port = 0;
	br->bridge_max_age = br->max_age = 20 * HZ;
	br->bridge_hello_time = br->hello_time = 2 * HZ;
	br->bridge_forward_delay = br->forward_delay = 15 * HZ;
	br->topology_change = 0;
	br->topology_change_detected = 0;
	br->ageing_time = 300 * HZ;

	br_netfilter_rtable_init(br);

	br_stp_timer_init(br);
	br_multicast_init(br);

	return dev;
}
```
首先调用了alloc_netdev()函数，为net_device数据结构分配了内存空间，待会儿要进去分析一下这个内存空间结构，然后调用了netdev_priv()从net_device中获得Bridge私有数据指针，并将Bridge的dev指向net_device，其关系简单来说如下图

![](https://github.com/awokezhou/LinuxPage/blob/master/res/img/Network/net_br_01.png)

然后初始化了2个spin锁、一个list，然后就是对很多net_bridge里的参数进行设置

重点看一下alloc_netdev()函数，传入的参数是一个net_bridge结构的大小，一个要创建的网桥设备名称，一个br_dev_setup()函数

```c
#define alloc_netdev(sizeof_priv, name, setup) \
	alloc_netdev_mq(sizeof_priv, name, setup, 1)
```
这个宏调用alloc_netdev_mq()函数，追加了一个参数1
```c
/**
 *	alloc_netdev_mq - allocate network device
 *	@sizeof_priv:	size of private data to allocate space for
 *	@name:		device name format string
 *	@setup:		callback to initialize device
 *	@queue_count:	the number of subqueues to allocate
 *
 *	Allocates a struct net_device with private data area for driver use
 *	and performs basic initialization.  Also allocates subquue structs
 *	for each queue on the device at the end of the netdevice.
 */
struct net_device *alloc_netdev_mq(int sizeof_priv, const char *name,
		void (*setup)(struct net_device *), unsigned int queue_count)
{
	struct netdev_queue *tx;
	struct net_device *dev;
	size_t alloc_size;
	struct net_device *p;
#ifdef CONFIG_RPS
	struct netdev_rx_queue *rx;
	int i;
#endif

	BUG_ON(strlen(name) >= sizeof(dev->name));

	alloc_size = sizeof(struct net_device);
	if (sizeof_priv) {
		/* ensure 32-byte alignment of private area */
		alloc_size = ALIGN(alloc_size, NETDEV_ALIGN);
		alloc_size += sizeof_priv;
	}
	/* ensure 32-byte alignment of whole construct */
	alloc_size += NETDEV_ALIGN - 1;

	p = kzalloc(alloc_size, GFP_KERNEL);
	if (!p) {
		printk(KERN_ERR "alloc_netdev: Unable to allocate device.\n");
		return NULL;
	}

	tx = kcalloc(queue_count, sizeof(struct netdev_queue), GFP_KERNEL);
	if (!tx) {
		printk(KERN_ERR "alloc_netdev: Unable to allocate "
		       "tx qdiscs.\n");
		goto free_p;
	}

#ifdef CONFIG_RPS
	rx = kcalloc(queue_count, sizeof(struct netdev_rx_queue), GFP_KERNEL);
	if (!rx) {
		printk(KERN_ERR "alloc_netdev: Unable to allocate "
		       "rx queues.\n");
		goto free_tx;
	}

	atomic_set(&rx->count, queue_count);

	/*
	 * Set a pointer to first element in the array which holds the
	 * reference count.
	 */
	for (i = 0; i < queue_count; i++)
		rx[i].first = rx;
#endif

	dev = PTR_ALIGN(p, NETDEV_ALIGN);
	dev->padded = (char *)dev - (char *)p;

	if (dev_addr_init(dev))
		goto free_rx;

	dev_mc_init(dev);
	dev_uc_init(dev);

	dev_net_set(dev, &init_net);

	dev->_tx = tx;
	dev->num_tx_queues = queue_count;
	dev->real_num_tx_queues = queue_count;

#ifdef CONFIG_RPS
	dev->_rx = rx;
	dev->num_rx_queues = queue_count;
#endif

	dev->gso_max_size = GSO_MAX_SIZE;

	netdev_init_queues(dev);

	INIT_LIST_HEAD(&dev->ethtool_ntuple_list.list);
	dev->ethtool_ntuple_list.count = 0;
	INIT_LIST_HEAD(&dev->napi_list);
	INIT_LIST_HEAD(&dev->unreg_list);
	INIT_LIST_HEAD(&dev->link_watch_list);
	dev->priv_flags = IFF_XMIT_DST_RELEASE;
	setup(dev);
	strcpy(dev->name, name);
	return dev;

free_rx:
#ifdef CONFIG_RPS
	kfree(rx);
free_tx:
#endif
	kfree(tx);
free_p:
	kfree(p);
	return NULL;
}
```

由函数上面的注释部分，大致可以了解到，该函数就是用来为网络设备分配内存空间的，可附加私有数据，参数的含义为

|参数 | 含义|
|----|----|
|sizeof_priv | 要分配的私有数据的大小 |
|name        | 字符串形式的设备名称 |
|setup       | 用于初始化设备的函数 |
|queue_count | 要分配的队列大小 |

这里的queue_count固定为1

函数首先计算了要分配的net_device空间大小，其大小是以32byte对齐的net_device结构大小与net_bridge结构大小之和，然后通过kalloc()函数为网络设备和队列分配了空间，并将队列挂接到了net_device上，然后初始化了一些list。最终分配的内存空间结构如图

![](https://github.com/awokezhou/LinuxPage/blob/master/res/img/Network/net_br_02.png)

最后会调用传入的初始化函数br_dev_setup()来进行一些初始化工作
```c
void br_dev_setup(struct net_device *dev)
{
	random_ether_addr(dev->dev_addr);
	ether_setup(dev);

	dev->netdev_ops = &br_netdev_ops;
	dev->destructor = br_dev_free;
	SET_ETHTOOL_OPS(dev, &br_ethtool_ops);
	dev->tx_queue_len = 0;
	dev->priv_flags = IFF_EBRIDGE;

	dev->features = NETIF_F_SG | NETIF_F_FRAGLIST | NETIF_F_HIGHDMA |
			NETIF_F_GSO_MASK | NETIF_F_NO_CSUM | NETIF_F_LLTX |
			NETIF_F_NETNS_LOCAL | NETIF_F_GSO;
}
```
首先调用random_ether_addr()以随机数方式设置了设备mac地址，然后调用了ether_setup()函数，
```c
void ether_setup(struct net_device *dev)
{
	dev->header_ops		= &eth_header_ops;
	dev->type		= ARPHRD_ETHER;
	dev->hard_header_len 	= ETH_HLEN;
	dev->mtu		= ETH_DATA_LEN;
	dev->addr_len		= ETH_ALEN;
	dev->tx_queue_len	= 1000;	/* Ethernet wants good queues */
	dev->flags		= IFF_BROADCAST|IFF_MULTICAST;

	memset(dev->broadcast, 0xFF, ETH_ALEN);

}
```
ether_setup()这个函数对net_device结构里的一些数据成员进行了设置，如MTU、TX队列大小等

然后回到br_dev_setup()函数，挂接了netdev_ops和ethtool_ops

至此，通过brctl addbr来创建一个网桥设备的整个过程已经完成了，但是这些代码里似乎看不到和数据处理、学习、转发相关的任何内容，所以，如果只是创建了一个网桥设备，而没有绑定任何的网络接口，这个网桥实际上什么也没干

### 删除网桥设备
删除操作相比添加操作，简单多了，代码如下
```c
int br_del_bridge(struct net *net, const char *name)
{
	struct net_device *dev;
	int ret = 0;

	rtnl_lock();
	dev = __dev_get_by_name(net, name);
	if (dev == NULL)
		ret =  -ENXIO; 	/* Could not find device */

	else if (!(dev->priv_flags & IFF_EBRIDGE)) {
		/* Attempt to delete non bridge device! */
		ret = -EPERM;
	}

	else if (dev->flags & IFF_UP) {
		/* Not shutdown yet. */
		ret = -EBUSY;
	}

	else
		del_br(netdev_priv(dev), NULL);

	rtnl_unlock();
	return ret;
}
```
调用__dev_get_by_name()，通过用户空间传入的name来找到对应的net_device结构，
```c
struct net_device *__dev_get_by_name(struct net *net, const char *name)
{
	struct hlist_node *p;
	struct net_device *dev;
	struct hlist_head *head = dev_name_hash(net, name);

	hlist_for_each_entry(dev, p, head, name_hlist)
		if (!strncmp(dev->name, name, IFNAMSIZ))
			return dev;

	return NULL;
}
```
其实现就是从一个list表“name_hlist”中去找到name对应的结构，返回。添加操作中没有和这个name_hlist相关的内容，全局搜索了一下，该操作是在register_netdevice()中做的操作

然后会调用del_br()来完成操作，其内部主要调用了br_sysfs_delbr()删除sys文件系统中的内容，调用unregister_netdevice_queue()注销设备和队列
```c
static void del_br(struct net_bridge *br, struct list_head *head)
{
	struct net_bridge_port *p, *n;

	list_for_each_entry_safe(p, n, &br->port_list, list) {
		del_nbp(p);
	}

	del_timer_sync(&br->gc_timer);

	br_sysfs_delbr(br->dev);
	unregister_netdevice_queue(br->dev, head);
}
```

***
未完待续
