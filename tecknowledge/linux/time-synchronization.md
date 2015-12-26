# Linux 时间同步

## 让linux自动同步时间

    vi /etc/crontab

加上一句：

    00 0 1 * * root rdate -s time.nist.gov

time.nist.gov 是一个时间服务器.

## 时间服务器配置(192.168.10.1)

~~~~
第一步：# rpm -ivh ntp-4.1.2-4.EL3.1.i386.rpm
第二步：# vi /etc/ntp.conf
~~~~

注释一行

    restrict default ignore

加入一行

    restrict 192.168.10.0 mask 255.255.255.0 notrust nomodify notrap

~~~~
第三步： # vi /etc/ntp/step-tickers
~~~~

加入一行

    pool.ntp.org

这样每次ntpd启动时，会自动连接该国际标准时间服务器；

~~~~
第四步： # service ntpd start
第五步： # netstat -an |grep 123
~~~~

确保该端口以udp方式开放
时间客户端配置(192.168.10.2)

~~~~
1）. # ntpdate 192.168.10.2
应该显示同步成功
2）. # crond -e
~~~~~

加入

    0-59/10 * * * * /usr/sbin/ntpdate 192.168.10.1

表示每隔10分钟同步一次时间