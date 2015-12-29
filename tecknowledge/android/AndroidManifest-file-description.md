# android AndroidManifest.xml 文件

## 属性介绍

### allowBackup

`AndroidManifest.xml` 文件中的 `allowBackup` 属性值，其属性值默认是 `True`。当 allowBackup 标志为 true 时，用户即可通过 adb backup 和 adb restore 来进行对应用数据的备份和恢复.

Android 属性 allowBackup 安全风险源于 adb backup 容许任何一个能够打开 USB 调试开关的人从Android 手机中复制应用数据到外设，一旦应用数据被备份之后，所有应用数据都可被用户读取；

adb restore 容许用户指定一个恢复的数据来源（即备份的应用数据）来恢复应用程序数据的创建。因此，当一个应用数据被备份之后，用户即可在其他 Android 手机或模拟器上安装同一个应用，以及通过恢复该备份的应用数据到该设备上，在该设备上打开该应用即可恢复到被备份的应用程序的状态。

出于安全考虑，阿里聚安全建议关闭应用备份功能：

    在 AndroidMenifest.xml 文件中，将相应组件的 “android:allowBackup” 属性设置为 “false”