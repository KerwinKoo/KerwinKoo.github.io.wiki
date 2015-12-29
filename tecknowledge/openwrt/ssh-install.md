# openwrt ssh

## 安装ssh

```shell
opkg update
opkg install openssh-server

opkg install openssh-sftp-server
opkg install openssh-client
```

## 启动ssh

```shell
/etc/init.d/sshd enable
/etc/init.d/sshd start
```