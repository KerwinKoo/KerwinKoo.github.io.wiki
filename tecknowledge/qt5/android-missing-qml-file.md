# Qt5.4 android：QML 文件找不到

解决办法：

将:

    QUrl::fromLocalFile("app2.qml")

改为：

    QUrl(QStringLiteral("qrc:/main.qml"))