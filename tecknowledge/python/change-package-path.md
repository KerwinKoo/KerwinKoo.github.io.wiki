python 修改opkg命令安装目标地址

    echo dest usb /mnt/sda1/packages/ >> /etc/opkg.conf
    opkg --dest usb install python
