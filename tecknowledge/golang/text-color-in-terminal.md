# golang 终端显示添加颜色

```go
package main

import (
	"fmt"
	"github.com/xclpkg/clcolor"
)

func main() {
	fmt.Println(clcolor.Black("Black()"))
	fmt.Println(clcolor.Red("Red()"))
	fmt.Println(clcolor.Green("Green()"))
	fmt.Println(clcolor.Yellow("Yellow()"))
	fmt.Println(clcolor.Blue("Blue()"))
	fmt.Println(clcolor.Magenta("Magenta()"))
	fmt.Println(clcolor.Cyan("Cyan()"))
	fmt.Println(clcolor.White("White()"))
}
```