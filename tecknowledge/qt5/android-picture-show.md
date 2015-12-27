Qt5.4 android 图片显示

Qt 不会把你的pic文件夹及其内的文件打包到 apk 中的，所以呢，你只能自己push到手机上，或者，使用qrc把图片集成到应用中，通过 

    qrc:/pic/yourimage.jpg 

这种方式访问。