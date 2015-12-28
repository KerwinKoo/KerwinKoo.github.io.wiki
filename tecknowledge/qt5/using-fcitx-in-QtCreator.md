Qt Creator
Linux上使用Qt Creator进行C/C++开发

http://my.oschina.net/eechen/blog/166969
http://static.oschina.net/uploads/space/2014/0217/025140_OJwD_561214.png
http://static.oschina.net/uploads/space/2014/0217/025155_mCvP_561214.png

如果你用的是基于Qt5构建的QtCreator3系列,默认集成了iBus输入法插件,对于Fcitx插件,则需要先安装包

    fcitx-frontend-qt5

然后复制`libfcitxplatforminputcontextplugin.so`到`QtCreator3`的`bin/plugins/platforminputcontexts`目录,比如:

```shell
sudo apt-get install fcitx-frontend-qt5
ln -s /usr/lib/`arch`-linux-gnu/qt5/plugins/platforminputcontexts/libfcitxplatforminputcontextplugin.so /png/dev/qtcreator-3.2.1/bin/plugins/platforminputcontexts/
```

重启QtCreator,就可以正常使用Fcitx输入法了. 