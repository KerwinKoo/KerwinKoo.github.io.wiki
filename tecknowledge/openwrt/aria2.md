# Openwrt bt下载 aria2

## 网页管理界面下载

下载地址[github](https://github.com/ziahamza/webui-aria2)

下载后解压到www/me(http主目录)

## aria2启动

    aria2c --enable-rpc --rpc-listen-all=true --rpc-allow-origin-all -c --event-poll=select -D

其中:
1. -D是后台运行
2.程序在哪启动,文件就会下载到哪


## 设置配置文件

    aria2c --conf-path=/etc/aria2/aria2.conf -D


## 路由器需要有swip分区

挂载方法:

    mkswap /dev/sdb1