# NSQ代码阅读

NSQ分三大模块：nsqd、nsqlookupd、nsqadmin，从哪个开始着手很重要。

本人阅读源码习惯从功能少的、尽量闭环的程序着手。纵观上面三个模块，最提纲挈领，最有桥梁作用的应该是`nsqlookupd`，但nsqlookupd仍然有很多的功能开发，在没有搞清楚其功能之前，不适合直接阅读。因此，我把第一个阅读的源码定为`nsq-to-file`。

## nsq-to-file

注意：本地源码地址为:`github.com/nsqio/nsq/apps/nsq_to_file`

nsq-to-file作为NSQ的一种客户端，其实是在[go-nsq](https://github.com/nsqio/go-nsq)的基础上做的功能开发。

### 代码

两个文件：`nsq_to_file.go` 和 `strftime.go`，均为`main` package。

#### nsq_to_file.go

先找到`main`函数

```go
func main() {
	cfg := nsq.NewConfig()

	// TODO: remove, deprecated
	flag.Var(&nsq.ConfigFlag{cfg}, "reader-opt", "(deprecated) use --consumer-opt")
	flag.Var(&nsq.ConfigFlag{cfg}, "consumer-opt", "option to passthrough to nsq.Consumer (may be given multiple times, http://godoc.org/github.com/nsqio/go-nsq#Config)")

	flag.Parse()
```
第一个函数调用`flag.Parse()`是golang标准库中的命令行参数解析，可以追出允许使用什么命令行参数。


