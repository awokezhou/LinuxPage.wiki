# 两个数据结构的关联和转化
在编程时，常常会遇到两个数据结构有继承、父子关系或者概念包含的场景，例如以下情况

* USB设备中存在主机控制器、接口、端点的概念，一个主机控制器有多个接口，一个接口有多个端点，它们是概念包含，指针层级关系为`hcd->interface->endpoint`，如果在一个函数作用域中，只有接口的指针而没有主机控制器的指针，或者只有端点的指针，没有接口的指针，想要获取它们的上层概念指针，怎么办？

* 网络子系统中，系统为网络接口抽象了`net_device`结构，但是每个设备都有其私有的结构private，net_device->private = private，如何通过private访问到net_device？

* 在HTPT Server编程中，连接包含会话，会话包含请求，connection->session->request，如何在只有session的情况下获取connection，或者只有request的情况下获取session？

## container_of
要处理以上问题，核心是`container_of`宏定义，定义如下
```c
#define offsetof(TYPE, MEMBER) ((size_t) &((TYPE *)0)->MEMBER)
#define container_of(ptr, type, member) ({			\
	const typeof( ((type *)0)->member ) *__mptr = (ptr);	\
	(type *)( (char *)__mptr - offsetof(type,member) );})
```
这个宏定义传入三个参数，prt、type、member，它做了什么事情呢，直观的解释看下图，
