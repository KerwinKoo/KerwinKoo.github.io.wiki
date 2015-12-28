perseus linux 解压tiny4412 rootfs.img文件命令：

[下载地址](http://pan.baidu.com/s/1i3FXEdv)

将文件解压复制到“下载”文件夹

打开终端，以超级用户权限登录，切换至下载目录

输入su回车，提示输入密码


安装 `./simg2img`等文件， 因为linux下的软件不能直接执行，需要安装才行。

将需要的修改的`system.img`复制到“下载”文件里面。
输入：

    ./simg2img system.img system2.img  （转换格式）
    mkdir system2  （建立文件夹）
    mount -o loop system2.img system2  （挂载）

