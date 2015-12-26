## ubuntu apt-get 用法

    apt-get update

升级来自 Debian 镜像的包列表，如果你想安装当天的任何软件，至少每天运行一次，而且每次修改了
/etc/apt/sources.list 後，必须执行。

    apt-get upgrade [-u]

升 级所有已经安装的包为最新可用版本。不会安装新的或移除老的包。如果一个包改变了依赖关系而需要安装一个新的包，那么它将不会被升级，而是标志为 hold。apt-get update 不会升级被标志为 hold 的包 (这个也就是 hold 的意思)。请看下文如何手动设置包为 hold。我建议同时使用 '-u' 选项，因为这样你就能看到哪些包将会被升级。

    apt-get dist-upgrade [-u]

和 apt-get upgrade 类似，除了 dist-upgrade 会安装和移除包来满足依赖关系。因此具有一定的危险性。

    apt-cache search

在软件包名称和描述中，搜索包含xxx的软件包。

    apt-cache show

显示某个软件包的完整的描述。

    apt-cache showpkg

显示软件包更多细节，以及和其它包的关系。