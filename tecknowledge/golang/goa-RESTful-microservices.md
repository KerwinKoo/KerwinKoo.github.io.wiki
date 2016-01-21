# 使用Goa

## 微服务环境搭建

首先目录文件一定要创建在`$GOPATH/src`下，假设做一个`cellar`服务，首先创建目录`$GOPATH/src/cellar`， 然后在此目录下创建子文件夹`design`和文件`design/design.go`。

## 示例代码

### source code list

在文件`design/design.go`中写入代码：

```go
package design

import (
        . "github.com/raphael/goa/design"
        . "github.com/raphael/goa/design/dsl"
)

var _ = API("cellar", func() {
        Title("The virtual wine cellar")
        Description("A basic example of an API implemented with goa")
        Scheme("http")
        Host("localhost:8080")
})

var _ = Resource("bottle", func() {
        BasePath("/bottles")
        DefaultMedia(BottleMedia)
        Action("show", func() {
                Description("Retrieve bottle with given id")
                Routing(GET("/:bottleID"))
                Params(func() {
                        Param("bottleID", Integer, "Bottle ID")
                })
                Response(OK)
                Response(NotFound)
        })
})

var BottleMedia = MediaType("application/vnd.goa.example.bottle+json", func() {
        Description("A bottle of wine")
        Attributes(func() {
                Attribute("id", Integer, "Unique bottle ID")
                Attribute("href", String, "API href for making requests on the bottle")
                Attribute("name", String, "Name of wine")
        })
        View("default", func() {
                Attribute("id")
                Attribute("href")
                Attribute("name")
        })
})

```

### 代码解读

- `design`包名不限制，什么名字都可。

- `API`函数，用于声明API，第一个参数为API名字，第二个参数是匿名函数，用于定义该API的基本属性。

- `Resource`用于声明服务资源（resource），因为Goa是`RESTful`设计理念，`source`在`REST`中囊括了API所能访问的所有属性，参数即地址，地址亦参数，http的GET、POST等也属于资源范畴。因此函数`Resource`是Goa设计对象的主体。在上面的代码示例中，函数Resource用于声明一个名为`“bottle”`的资源，同样的，在匿名函数中对该资源进行属性、行为声明。

- 在`Resource`函数中，`Action`可以定义该资源所提供的行为，`Action`函数必须在`Resource`函数中定义。`Action`同样是一个行为名称+一个匿名函数，在匿名函数中声明了该行为的描述、HTTP method、参数及返回值等属性。其中，`HTTP method`（代码中的`Routing`声明）中的路径需使用通配符（`:变量名`）。承接参数类型定义使用`Params`，如果该Action不止一个参数，需要多次调用`Params`对每个参数进行承接声明。同一个`Resource`函数中，可以定义多个`Action`函数。

- `Goa`用代码描述设计，用设计生成代码。`Goa`设计的最终端点是`Action`，并通过函数`Action`描述。Goa定义了基本的response模板，这里默认返回OK（200）。

- 当资源访问成功后，可以将访问变量提交给我们最后定义的`Media`，Media通过函数`MediaType`定义，Media的结构组成，则是匿名函数`Attributes`中定义。

## 生成代码

通过`goagen`将设计生成代码：

    goagen bootstrap -d cellar/design

### 代码目录结构

在当前工作目录下会生成如下文件结构：

```
app
app/contexts.go
app/controllers.go
app/hrefs.go
app/media_types.go
app/user_types.go
main.go
bottle.go
client
client/cellar-cli
client/cellar-cli/main.go
client/cellar-cli/commands.go
client/client.go
client/bottle.go
swagger
swagger/swagger.json
swagger/swagger.go
```

`bottle.go`为主结构代码文件。当之后再做设计修改，运行goagen工具后，该文件不会改变，只改变`app`、`client`和`swagger`下的文件。通过goagen命令行参数可以指定app名定向生成代码。

### 目录功能说明

- `app`目录中的代码实现HTTP底层功能，包括信息接收管理，信息反馈模板，底层路由分发，以及在之前定义的结构体。

- `client`包含一个客户端的简单实现，支持命令行参数，可以进行简单的`server request`测试。

- `swagger`目录中存放swagger规范的API说明文件（swagger.json），通过访问swagger可以查看API说明。

- 主目录src下的`main.go`和`bottle.go`实现简单的server。