# 概述
本文记录centos系统下，源码安装git的方法

## 安装依赖
```bash
yum install dh-autoreconf curl-devel expat-devel gettext-devel openssl-devel perl-devel zlib-devel
yum install asciidoc xmlto docbook2X getopt
ln -s /usr/bin/db2x_docbook2texi /usr/bin/docbook2x-texi
```

## 配置
```bash
make configure
./configure --prefix=/usr
```

## 编译安装
```bash
make all doc info
make install install-doc install-html install-info
```

如果报错
```bash
rpm -Uvh http://dl.fedoraproject.org/pub/epel/7/x86_64/Packages/d/docbook2X-0.8.8-17.el7.x86_64.rpm
yum install perl-XML-SAX
yum install perl* texinfo
yum install docbook2X
```