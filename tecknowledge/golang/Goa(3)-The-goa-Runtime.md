[goa](http://goa.design/index.html) Runtime 在goa package中做了实现，包括`HTTP request state`和`response`行为管理、基本数据结构和算法的实现、日志记录、错误处理和支持版本控制等功能。

# Goa 行为管理（action context）

Goa 通过实现一个数据结构，并存在于所有的Goa controller实现（以第一个参数传参的方式），来实现行为的上下文管理。该方法是参考google实现的接口间信息传递的方法，同时根据Goa自身情况做了修改。

与其他Go实现的web框架类似，Goa的REST 资源（行为上下文）会开放接口供外部访问。像路径参数、查询结果这样的API可以直接通过`GET`方法来获取返回值。在此基础上Goa更进一步，用户通过`goagen`工具生成的代码中，根据design中指定的参数`type`进行强制准入检验。比如，我们在design时定义一个类型为`Integer`的`ID`，则goagen生成的`ID`字段中也会定义为`int`，并对该资源的访问进行健壮性检验（比如对ID赋值`string`时会返回错误），防止在server内部将收到的值赋值给结构体时发生错误。

同样，在`writing response`阶段，Goa根据设计时的media type需求，对返回值进行写入操作。

之前讲到，每个controller的Action全过程都有一个action context管理，因此在开发过程中，每个Action的实现都包含`deadline`和`cancelation`信号管理。同时Goa内嵌`Timeout`中间件，可以为所有request定义timeout值。

# Goa功能支持

## Server Mux

Goa通过实现`ServeMux`接口来管理请求的路由，该接口包含一个`Handle`方法，可以将HTTP请求的method和url路径交付给指定`HandleFunc`，通过此函数进行信息处理和反馈。`HandleFunc`作为`Handle` method的最后一个参数，基本不需要人为修改，其作用主要是为goagen生成的代码服务。

    This function is intended for the controller generated code. User code should not need to call it directly.

