---
title: Go编程语言
order: 0
---
# 安装

go 命令

```bash
go mod init
go mod edit
go mod tidy

go run .
go build
go install

go env
```

环境变量

```
set AR=ar                         # 操作静态库归档文件的工具，主要用于 gccgo 构建流程
set CC=gcc                        # C 编译器命令，cgo 编译 C 代码时使用
set CGO_CFLAGS=-O2 -g              # cgo 编译 C 代码的参数。-O2 启用优化，-g 生成调试信息
set CGO_CPPFLAGS=                  # cgo 的预处理器参数，例如头文件目录 -I 和宏定义 -D。当前为空
set CGO_CXXFLAGS=-O2 -g            # cgo 编译 C++ 代码的参数
set CGO_ENABLED=0                  # 当前关闭 cgo。含有 import "C" 的源码文件会被排除在构建之外
set CGO_FFLAGS=-O2 -g              # cgo 编译 Fortran 代码的参数
set CGO_LDFLAGS=-O2 -g             # cgo 链接阶段的参数。也可用于指定库目录 -L 和要链接的库 -l
set CXX=g++                        # C++ 编译器命令
set GCCGO=gccgo                    # 使用 go build -compiler=gccgo 时调用的 GCC Go 编译器命令

set GO111MODULE=                   # 模块模式开关。留空时使用默认行为，当前启用 Go Modules
set GOAMD64=v1                     # amd64 目标的 CPU 指令集等级。v1 是兼容范围最广的基线
set GOARCH=amd64                   # 编译产物的目标 CPU 架构。amd64 指 Intel 和 AMD 的 64 位 x86 架构
set GOAUTH=netrc                   # Go 访问 HTTPS 模块代理或查询模块仓库地址时的认证方式。可从 netrc 文件取凭据
set GOBIN=D:\Users\ruoya\go\bin     # go install 安装可执行工具的目录
set GOCACHE=C:\Users\ruoya\AppData\Local\go-build
                                   # 本地构建缓存目录，保存可复用的编译结果和成功的测试结果
set GOCACHEPROG=                   # 外部构建缓存程序。留空时使用 Go 自带的本地缓存
set GODEBUG=                       # Go 运行时和工具链的诊断及兼容性开关。当前没有通过此变量传入额外设置
set GOENV=C:\Users\ruoya\AppData\Roaming\go\env
                                   # Go 用户配置文件的位置。go env -w 将设置写入这里
set GOEXE=.exe                     # 目标平台的可执行文件后缀，由 Go 根据 GOOS 计算
set GOEXPERIMENT=                  # Go 工具链的实验性功能开关。留空时使用工具链默认配置
set GOFIPS140=off                  # 构建时的 FIPS 140-3 密码学模式。off 表示默认不启用该模式
set GOFLAGS=                       # 自动传给 Go 命令的默认参数，例如 -mod=vendor。当前为空

set GOGCCFLAGS=-m64 -fno-caret-diagnostics -Qunused-arguments -Wl,--no-gc-sections -fmessage-length=0 -ffile-prefix-map=C:\Users\ruoya\AppData\Local\Temp\go-build2649468549=/tmp/go-build -gno-record-gcc-switches
                                   # Go 自动生成的 C 编译器参数，包含目标位数、诊断格式、链接选项和路径映射
set GOHOSTARCH=amd64               # 正在运行的 Go 工具链自身的 CPU 架构
set GOHOSTOS=windows               # 正在运行的 Go 工具链自身的操作系统
set GOINSECURE=                    # 允许直接获取指定模块时使用不安全的传输方式。当前没有配置例外
set GOMOD=NUL                      # 当前主模块的 go.mod 路径。NUL 表示模块模式已启用，但当前位置未找到主模块
set GOMODCACHE=D:\Users\ruoya\go\pkg\mod
                                   # 已下载的第三方 Go 模块的缓存目录
set GONOPROXY=                     # 匹配的模块绕过 GOPROXY，直接从源获取。默认沿用 GOPRIVATE
set GONOSUMDB=                     # 匹配的模块跳过公共校验和数据库。默认沿用 GOPRIVATE
set GOOS=windows                   # 编译产物的目标操作系统
set GOPACKAGESDRIVER=              # go/packages 使用的外部包加载程序，例如 Bazel 的驱动。当前未指定
set GOPATH=D:\Users\ruoya\go        # 默认模块缓存和工具安装目录的基础路径，也供旧式 GOPATH 模式使用
set GOPRIVATE=                     # 私有模块的路径匹配规则，也是 GONOPROXY 和 GONOSUMDB 的默认来源
set GOPROXY=https://goproxy.cn,direct
                                   # 优先从 goproxy.cn 下载。代理返回 404 或 410 时直接访问模块源
set GOROOT=D:\Program Files\Go     # 当前 Go SDK 根目录，包含标准库源码和工具链
set GOSUMDB=sum.golang.org         # 用于验证公开模块内容的校验和数据库

set GOTELEMETRY=local              # Go 工具链的遥测模式。local 表示数据仅收集并保存在本机
set GOTELEMETRYDIR=C:\Users\ruoya\AppData\Roaming\go\telemetry
                                   # 本机 Go 遥测数据和相关配置的存放目录
set GOTMPDIR=                      # Go 构建和测试用的临时目录。留空时使用系统临时目录
set GOTOOLCHAIN=auto               # 默认用随 go 安装的工具链，项目需要更新版本时可自动选择并下载
set GOTOOLDIR=D:\Program Files\Go\pkg\tool\windows_amd64
                                   # SDK 内部工具的目录，例如 compile、link 和 cover
set GOVCS=                         # 控制 Go 下载模块时允许使用哪些版本控制工具。当前采用默认规则
set GOVERSION=go1.27.4             # 这次 go env 实际使用的工具链版本
set GOWORK=                        # 当前生效的 go.work 路径。这里为空，表示未启用 Go 工作区
set PKG_CONFIG=pkg-config          # cgo 查询本机库的头文件路径和链接参数时使用的工具
```

go模块

- 创建模块
- 模块导入
- 函数, 数组, map, 切片, 测试, 编译,安装

# 包

每个 Go 程序都由包构成

程序从 main 包开始运行

包名与导入路径的最后一个元素一致

## 导入

```go
// 方式一
import "fmt"
import "math"
// 方式二
import (
    "fmt"
    "math"
)
```

## 导出

通过**首字母大写**实现导出。

在导入一个包时，只能引用其中已导出的变量或函数。

 任何「未导出」的变量或函数在该包外均无法访问。

# 函数

**参数**

函数可接受零个或多个参数。注意数据类型在变量名的 后面。

当连续两个或多个函数的已命名形参类型相同时，除最后一个类型以外，其它都可以省略。

**返回值**

函数可以返回任意数量的返回值。

返回值可被命名，它们会被视作**定义在函数顶部的变量**。

裸返回值：没有参数的 return 语句会直接返回已命名的返回值

**函数值**

函数也是值。它们可以像其他值一样传递。

函数值可以用作函数的**参数**或**返回值**。

```
func compute(fn func(float64, float64) float64) float64 {
    return fn(3, 4)
}

func main() {
    hypot := func(x, y float64) float64 {
        return math.Sqrt(x*x + y*y)
    }
    fmt.Println(hypot(5, 12))

    fmt.Println(compute(hypot))
    fmt.Println(compute(math.Pow))
}
```

**函数闭包**

Go 函数可以是一个闭包。闭包是一个函数值，它引用了其函数体之外的变量。 该函数可以访问并赋予其引用的变量值，换句话说，该函数被“绑定”到了这些变量。

“函数的私有变量”，具有私有变量的函数

```
func adder() func(int) int {
    sum := 0
    return func(x int) int {
        sum += x
        return sum
    }
}

func main() {
    pos, neg := adder(), adder()
    for i := 0; i < 10; i++ {
        fmt.Println(
            pos(i),
            neg(-2*i),
        )
    }
}
```

# 变量

**声明**

```
var 变量名 数据类型;
```

**初始化**

变量声明可以包含初始值，每个变量对应一个。

如果提供了初始值，则类型可以省略；变量会从初始值中推断出类型。

**短变量声明（:=）**

在函数中，短赋值语句 `:=` 可在隐式确定类型的 var 声明中使用。

只能在函数内部使用。

# 数据类型

## 基本类型

```
bool
string
int int8 int16 int32 int64
uint uint8 uint16 uint32 uint64 uintptr
byte // uint8 的别名
rune // int32 的别名
     // 表示一个 Unicode 码位
float32 float64
complex64 complex128

在32位系统上：4字节，32位
在64位系统上：8字节，64位
```

**零值**

没有明确初始化的变量声明会被赋予对应类型的 零值。

数值类型为 0，

布尔类型为 false，

字符串为 ""（空字符串）。

## 聚合类型

## 引用类型

## 接口类型

# 类型转换

表达式 `T(v)` 将值 `v`转换为类型`T`

与 C 不同的是，Go 在不同类型的项之间赋值时需要显式转换。

# 常量

常量的声明与变量类似，只不过使用 `const` 关键字。

常量可以是字符、字符串、布尔值或数值。

常量不能用 `**:=**` 语法声明。

**数值常量：**数值常量是高精度的 值。

一个未指定类型的常量由上下文来决定其类型。

# **for循环**

Go 只有一种循环结构：for 循环。由三部分组成：

- 初始化语句：在第一次迭代前执行（通常为短变量声明`**:=**`）
- **条件表达式**：在每次迭代前求值,表达式求值为 false，循环迭代就会终止
- 后置语句：在每次迭代的结尾执行

与其他语言的不同之处：没有小括号，必须大括号

初始化语句和后置语句是可选的。

```
func main() {
    sum := 0
    for i := 0; i < 10; i++ {
        sum += i
    }
    fmt.Println(sum)
}
```

# 模拟while循环

```
func main() {
    sum := 1
    for sum < 1000 {
        sum += sum
    }
    fmt.Println(sum)
}
```

无限循环

```
    for {
    }
```

# if

没有小括号，必须大括号

```
    if 条件表达式 {
        // ...
    }    
    if x < 0 {
        return sqrt(-x) + "i"
    }
```

**if简短语句**

```
    if 短变量声明;条件表达式 {
        // ...
    }    
    if v := math.Pow(x, n); v < 234 {
        return v
    }
```

在for或if和{中间声明的短变量，有效作用域仅为该花括号内（包含else）。

# switch

每个case默认添加break

`fallthrough` 自动匹配到下一个case

go的case无需为常量，不限于整数3

case 语句从上到下顺次执行，直到匹配成功时停止。

```
    switch os := runtime.GOOS; os {
    case "darwin":
        fmt.Println("macOS.")
    case "linux":
        fmt.Println("Linux.")
    default:
        fmt.Printf("%s.\n", os)
```

**简化**

```
    switch { //等同于 switch true {
    case t.Hour() < 12:
        fmt.Println("早上好！")
    case t.Hour() < 17:
        fmt.Println("下午好！")
    default:
        fmt.Println("晚上好！")
    }
```

紧跟for、if、switch声明的短变量，作用域仅为该语句

# deffer

将函数推迟到外层函数返回之后执行。

推迟调用的函数其参数会**立即求值**，但直到外层函数返回前该函数都不会被调用。

推迟调用的函数调用会被压入一个**栈**中。 当外层函数返回时，被推迟的调用会按照后进先出的顺序调用。

```
func main() {
    defer fmt.Println("world")

    fmt.Println("hello")
}

func main() {
    fmt.Println("counting")

    for i := 0; i < 10; i++ {
        defer fmt.Println(i)
    }

    fmt.Println("done")
}
```

# 指针

指针保存了值的内存地址。

```
var p *int // 声明指针
i := 42 //
p = &i // 指针初始化，& 取地址
*p = 21  // 解引用、间接引用
```

# 结构体

```
type Vertex struct {
    X int
    Y int
}
func main() {
    v := Vertex{1, 2}
    v.X = 4
    fmt.Println(v.X)
}
```

一个 结构体（`struct`）就是一组 字段（field）

结构体字段可通过点号 `.` 来访问。

**结构体指针**

结构体字段可通过结构体指针来访问。

显式解引用： `(*p).X` 

隐式解引用： `p.X` 

特殊的前缀 & 返回一个指向结构体的指针。

```
func main() {
    v := Vertex{1, 2}
    p := &v
    p.X = 1e9
    fmt.Println(v)
}
```

结构体显式赋值（`field: value`）、隐式赋值

```
var (
    v1 = Vertex{1, 2}  // 创建一个 Vertex 类型的结构体
    v2 = Vertex{X: 1}  // Y:0 被隐式地赋予零值
    v3 = Vertex{}      // X:0 Y:0
    p  = &Vertex{1, 2} // 创建一个 *Vertex 类型的结构体（指针）
)

func main() {
    fmt.Println(v1, p, v2, v3)
}
```

# 数组

```
var a [10]int
```

类型 [n]T 表示一个数组，它拥有 n 个类型为 T 的值。

将变量 a 声明为拥有 10 个整数的数组。

数组长度固定

```
func main() {
    var a [2]string
    a[0] = "Hello"
    a[1] = "World"
    fmt.Println(a[0], a[1])
    fmt.Println(a)

    primes := [6]int{2, 3, 5, 7, 11, 13}
    fmt.Println(primes)
}
```

# 切片

每个数组的大小都是固定的。而切片则为数组元素提供了动态大小的、灵活的视角。 

类型 []T 表示一个元素类型为 T 的切片。.

切片通过两个下标来界定，一个下界和一个上界，二者以冒号分隔：

`a[low : high]` **左闭右开**区间

`a[1:4]` 包含 a 中下标从 1 到 3 的元素

```
    primes := [6]int{2, 3, 5, 7, 11, 13}

    var s []int = primes[1:4]
    fmt.Println(s)
```

切片就像数组的引用，**切片并不存储任何数据**，它只是描述了底层数组中的一段。

更改切片的元素会修改其底层数组中对应的元素。

和它共享底层数组的切片都会观测到这些修改。

**切片字面量**

切片字面量类似于没有长度的数组字面量

```
[3]bool{true, true, false} // 数组字面量
[]bool{true, true, false} // 切片字面量
```

**切片的默认行为**

```
var a [10]int
// 以下切片等价
a[0:10]
a[:10]
a[0:]
a[:]
```

**切片的长度与容量**

切片的长度就是它所包含的元素个数。

切片的容量是从它（**该切片**）的第一个元素开始数，到其**底层数组****元素末尾的个数**。

切片 s 的长度和容量可通过表达式 len(s) 和 cap(s) 来获取。

**nil 切片**

切片的零值是 `nil`

nil 切片的长度和容量为 0 且**没有底层数组**。

**用 make 创建切片**

make 函数会分配一个元素为零值的数组并**返回一个引用了它的切片**：

```
a := make([]int, 5)  // len(a)=5
b := make([]int, 0, 5) // len(b)=0, cap(b)=5
```

**切片的切片**

切片可以包含任何类型，当然也包括其他切片。

**向切片追加元素**

```
func append(s []T, vs ...T) []T
```

append 的第一个参数 s 是一个元素类型为 T 的切片，其余类型为 T 的值将会追加到该切片的末尾。

append 的结果是一个包含原切片所有元素加上新添加元素的切片。

当 s 的底层数组太小，不足以容纳所有给定的值时，它就会分配一个更大的数组。 返回的切片会指向这个新分配的数组。

**遍历切片**

for range

```
var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}

func main() {
    for index, value := range pow {
        fmt.Printf("2**%d = %d\n", index, value)
    }
}
```

每次迭代都会返回两个值。 第一个值为当前元素的**下标**，第二个值为该下标所对应元素的一份**副本**。

`for i, _ := range pow` 只遍历索引

`for _, value := range pow` 只遍历值

`for i := range pow` 只遍历索引

# 映射

即map。`var 变量名 map[K]V`，K 键的类型，V 值的类型

map 映射将**键**映射到**值**。

映射的零值为 nil 。nil 映射既没有键，也不能添加键。

make 函数会返回给定类型的映射，并将其初始化备用。

**映射字面量**

映射的字面量和结构体类似，只不过必须有键名

```
type Vertex struct {
    Lat, Long float64
}

var m = map[string]Vertex{
    "Bell Labs": Vertex{
        40.68433, -74.39967,
    },
    "Google": Vertex{
        37.42202, -122.08408,
    },
}
```

若顶层类型只是一个类型名，那么你可以在字面量的元素中省略它。

```
type Vertex struct {
    Lat, Long float64
}

var m = map[string]Vertex{
    "Bell Labs": {40.68433, -74.39967},
    "Google":    {37.42202, -122.08408},
}
```

**修改映射**

**增** 

```
m[key] = elem
```

**删** 

```
delete(m, key)
```

**改**

```
m[key] = elem
```

**查**

`elem, ok = m[key]` `elem, ok := m[key]`

若 key 不在映射中，则 elem 是该映射元素类型的零值。

# 方法

Go 没有类（class）这种数据类型

取而代之的是给**数据类型**定义**方法**

方法就是一类带特殊的 **接收者** 参数的**函数**。带接收者参数的函数

```
func (接收者 数据类型) 方法名 返回类型 {
    // ...
}
type Vertex struct {
    X, Y float64
}

func (v Vertex) Abs() float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
    v := Vertex{3, 4}
    fmt.Println(v.Abs())
}
```

可以为非结构体类型声明方法。

接收者的类型定义和方法声明必须在同一包内

只能为在**同一个包中**定义的**接收者类型声明方法**，而不能为其它别的包中定义的类型 （**包括 i**nt 之类的**内置类型**）声明方法。

```
type MyFloat float64

func (f MyFloat) Abs() float64 {
    if f < 0 {
        return float64(-f)
    }
    return float64(f)
}
```

**指针类型的接收者**

可以为指针类型的接收者声明方法

对于非指针类型 T，接收者的类型可以用 *T 

指针接收者的方法可以修改接收者指向的值 

由于方法经常需要修改它的接收者，指针接收者比值接收者更常用。

```
// 值接收者
func (v Vertex) Abs() float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
}
// 指针类型的接收者
func (v *Vertex) Scale(f float64) {
    v.X = v.X * f
    v.Y = v.Y * f
}
```

**指针与函数**

```
type Vertex struct {
    X, Y float64
}

func Abs(v Vertex) float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func Scale(v *Vertex, f float64) {
    v.X = v.X * f
    v.Y = v.Y * f
}
```

**方法与指针重定向**

带指针参数的函数：只能接受一个指针类型的实参

接收者为指针的方法：接收者可以是值，也可以是指针

```
func (v *Vertex) Scale(f float64) {
    v.X = v.X * f
    v.Y = v.Y * f
}

func ScaleFunc(v *Vertex, f float64) {
    v.X = v.X * f
    v.Y = v.Y * f
}

var v Vertex
ScaleFunc(v, 5)  // 编译错误！
ScaleFunc(&v, 5) // OK

v.Scale(5)  // OK，go 会将其解释为 (&v).Scale(5)
p := &v
p.Scale(10) // OK 
```

接受值作为参数的函数：只能接受指定类型的值

接收者为值的方法：接收者可以是值，也可以是指针

```
type Vertex struct {
    X, Y float64
}

func (v Vertex) Abs() float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func AbsFunc(v Vertex) float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

var v Vertex
fmt.Println(AbsFunc(v))  // OK
fmt.Println(AbsFunc(&v)) // 编译错误！


fmt.Println(v.Abs()) // OK
p := &v
fmt.Println(p.Abs()) // OK，go将其解释为 (*p).Abs()
```

**选择值或指针作为接收者**

使用指针接收者的原因有二：

首先，方法**能够修改其接收者指向的值**。

其次，这样可以避**免在每次调用方法时复制该值**。若值的类型为大型结构体时，这样会更加高效。

通常来说，所有给定类型的方法都应该有值或指针接收者，但并不应该二者混用。

# 接口

接口类型 的定义为一组方法签名。

接口类型的变量可以持有任何实现了这些方法的值。

**接口与隐式实现**

接口隐式实现：实现一个接口中所有方法

隐式接口从接口的实现中解耦了定义，这样接口的实现可以出现在任何包中，无需提前准备。

```
type I interface {
    M()
}

type T struct {
    S string
}

// 此方法表示类型 T 实现了接口 I，不过我们并不需要显式声明这一点。
func (t T) M() {
    fmt.Println(t.S)
}
```

**接口值**

接口也是值。它们可以像其它值一样传递。

接口值可以用作函数的参数或返回值。

在内部，接口值可以看做包含值和具体类型的元组：`(value, type)`

接口值保存了一个具体底层类型的具体值。

接口值调用方法时会执行其底层类型的同名方法。

**底层值为 nil 的接口值**

即便接口内的具体值为 nil，方法仍然会被 nil 接收者调用。

保存了 nil 具体值的接口其自身并不为 nil

```
type I interface {
    M()
}

type T struct {
    S string
}

func (t *T) M() {
    if t == nil {
        fmt.Println("<nil>")
        return
    }
    fmt.Println(t.S)
}

func main() {
    var i I
    var t *T

    i = t
    describe(i)
    i.M()

    i = &T{"hello"}
    describe(i)
    i.M()
}

func describe(i I) {
    fmt.Printf("(%v, %T)\n", i, i)
}
```

**nil 接口值**

nil 接口值既**不保存值**也**不保存具体类型**。

为 nil 接口调用方法会产生运行时错误，因为接口的元组内并未包含能够指明该调用哪个 具体 方法的类型。

**空接口**

指定了零个方法的接口值被称为 空接口:   `interface{}`

空接口可保存任何类型的值。（因为每个类型都至少实现了零个方法。）

空接口被用来**处理未知类型的值**。例如，fmt.Print 可接受类型为 interface{} 的任意数量的参数。

# 类型断言

类型断言 提供了访问**接口值底层具体值**的方式。

**t := i.(T)**  该语句断言**接口值 i 保存了具体类型 T**，并将其底层类型为 T 的值赋予变量 t。

若 i 并未保存 T 类型的值，该语句就会触发一个 panic。

为了 判断 一个接口值是否保存了一个特定的类型，类型断言可返回两个值：其底层值以及一个报告断言是否成功的布尔值。`t, ok := i.(T)`

若 i 保存了一个 T，那么 t 将会是其底层值，而 ok 为 true。

否则，ok 将为 false 而 t 将为 T 类型的零值，程序并不会产生 panic。

# 类型选择

类型选择 是一种**按顺序从几个类型断言中选择分支**的结构。

类型选择与一般的 switch 语句相似，不过类型选择中的 case 为类型（而非值）， 它们针对给定接口值所存储的值的类型进行比较。

类型选择中的声明与类型断言 i.(T) 的语法相同，只是具体类型 T 被替换成了关键字 type。

```
switch v := i.(type) {
case T:
    // v 的类型为 T
case S:
    // v 的类型为 S
default:
    // 没有匹配，v 与 i 的类型相同
}
```

此选择语句判断接口值 i 保存的值类型是 T 还是 S。在 T 或 S 的情况下，变量 v 会分别按 T 或 S 类型保存 i 拥有的值。在默认（即没有匹配）的情况下，变量 v 与 i 的接口类型和值相同。

# Stringer

```
type Stringer interface {
    String() string
}
```

Stringer 是一个可以用字符串描述自己的类型。fmt 包（还有很多包）都通过此接口来打印值。

# 错误

Go 程序使用 error 值来表示错误状态。

error 类型是一个内建接口

```
type error interface {
    Error() string
}
```

通常函数会返回一个 `error` 值，调用它的代码应当判断这个错误是否等于 `nil` 来进行错误处理。

error 为 nil 时表示成功；非 nil 的 error 表示失败。

```
i, err := strconv.Atoi("42")
if err != nil {
    fmt.Printf("couldn't convert number: %v\n", err)
    return
}
fmt.Println("Converted integer:", i)
```

# Readers

io 包指定了 io.Reader 接口，它表示数据流的读取端。

io.Reader 接口有一个 Read 方法：

```
func (T) Read(b []byte) (n int, err error)
```

Read 用数据填充给定的字节切片并返回填充的字节数和错误值。在遇到数据流的结尾时，它会返回一个 io.EOF 错误。

```
func main() {
    r := strings.NewReader("Hello, Reader!")

    b := make([]byte, 8)
    for {
        n, err := r.Read(b)
        fmt.Printf("n = %v err = %v b = %v\n", n, err, b)
        fmt.Printf("b[:n] = %q\n", b[:n])
        if err == io.EOF {
            break
        }
    }
}
```

# 图像

image 包定义了 Image 接口：

```
package image

type Image interface {
    ColorModel() color.Model
    Bounds() Rectangle
    At(x, y int) color.Color
}
```

# 类型参数

可以使用**类型参数**编写 Go 函数来处理多种类型。 函数的类型参数出现在**函数参数之前的方括号之间**。

```
func Index[T comparable](s []T, x T) int
s 是满足内置约束 comparable 的任何类型 T 的切片。 x 也是相同类型的值。
/ Index 返回 x 在 s 中的下标，未找到则返回 -1。
func Index[T comparable](s []T, x T) int {
    for i, v := range s {
        // v 和 x 的类型为 T，它拥有 comparable 可比较的约束，
        // 因此我们可以使用 ==。
        if v == x {
            return i
        }
    }
    return -1
}

func main() {
    // Index 可以在整数切片上使用
    si := []int{10, 20, 15, -10}
    fmt.Println(Index(si, 15))

    // Index 也可以在字符串切片上使用
    ss := []string{"foo", "bar", "baz"}
    fmt.Println(Index(ss, "hello"))
}
```

# 泛型类型

除了**泛型函数**之外，Go 还支持**泛型类型**。

类型可以使用**类型参数**进行参数化，这对于实现通用数据结构非常有用。

```
/ List 表示一个可以保存任何类型的值的单链表。
type List[T any] struct {
    next *List[T]
    val  T
}
```

# Go 协程

Go 程（goroutine）是由 Go 运行时管理的轻量级线程。

启动一个新的 Go 协程并执行

```
go f(x, y, z)
```

`f, x, y `和` z` 的求值发生在当前的 Go 协程中，而 `f `的执行发生在新的 Go 协程中。

Go 程在相同的地址空间中运行，因此在访问共享的内存时**必须进行同步**。sync 包提供了这种能力，不过在 Go 中并不经常用到

# 信道

信道是带有类型的管道，你可以通过它用信道操作符 <- 来发送或者接收值。

```
ch <- v    // 将 v 发送至信道 ch。
v := <-ch  // 从 ch 接收值并赋予 v。
```

信道在使用前必须创建：

```
ch := make(chan int)
```

**默认**情况下，发送和接收操作在另一端准备好之前都会**阻塞**。这使得 Go 程可以在没有显式的锁或竞态变量的情况下进行同步。

```
func sum(s []int, c chan int) {
    sum := 0
    for _, v := range s {
        sum += v
    }
    c <- sum // 发送 sum 到 c
}

func main() {
    s := []int{7, 2, 8, -9, 4, 0}

    c := make(chan int)
    go sum(s[:len(s)/2], c)
    go sum(s[len(s)/2:], c)
    x, y := <-c, <-c // 从 c 接收

    fmt.Println(x, y, x+y)
}
```

**带缓冲的信道**

信道可以是 带缓冲的。将缓冲长度作为第二个参数提供给 make 来初始化一个带缓冲的信道：`ch := make(chan int, 100)`

仅当信道的缓冲区填满后，向其发送数据时才会**阻塞**。当缓冲区为空时，接受方会**阻塞**。

**range 和 close**

发送者可通过 **close** 关闭一个信道来表示没有需要发送的值了。接收者可以通过为接收表达式分配第二个参数来测试信道是否被关闭：若没有值可以接收且信道已被关闭，那么在执行完`v, ok := <-ch`, 此时 ok 会被设置为 false。

循环 `for i := range c `会不断从信道接收值，直到它被关闭。

只应由**发送者关闭信道**，而不应油接收者关闭。向一个已经关闭的信道发送数据会引发程序 panic。

信道与文件不同，通常情况下**无需关闭**它们。只有在必须告诉接收者不再有需要发送的值时才有必要关闭，例如终止一个 range 循环。

```
func fibonacci(n int, c chan int) {
    x, y := 0, 1
    for i := 0; i < n; i++ {
        c <- x
        x, y = y, x+y
    }
    close(c)
}

func main() {
    c := make(chan int, 10)
    go fibonacci(cap(c), c)
    for i := range c {
        fmt.Println(i)
    }
}
```

# select 语句

等待多个通信操作

select 会**阻塞到某个分支可以继续执行为止**，这时就会执行该分支。当多个分支都准备好时会**随机选择**一个执行。

```
func fibonacci(c, quit chan int) {
    x, y := 0, 1
    for {
        select {
        case c <- x:
            x, y = y, x+y
        case <-quit:
            fmt.Println("quit")
            return
        }
    }
}

func main() {
    c := make(chan int)
    quit := make(chan int)
    go func() {
        for i := 0; i < 10; i++ {
            fmt.Println(<-c)
        }
        quit <- 0
    }()
    fibonacci(c, quit)
}
```

**默认选择**

当 select 中的其它分支都没有准备好时，default 分支就会执行。

为了在尝试发送或者接收时不发生阻塞，可使用 default 分支：

```
select {
    case i := <-c:
        // 使用 i
    default:
        // 从 c 中接收会阻塞时执行
}
func main() {
    tick := time.Tick(100 * time.Millisecond)
    boom := time.After(500 * time.Millisecond)
    for {
        select {
        case <-tick:
            fmt.Println("tick.")
        case <-boom:
            fmt.Println("BOOM!")
            return
        default:
            fmt.Println("    .")
            time.Sleep(50 * time.Millisecond)
        }
    }
}
```

**sync.Mutex**

信道非常适合在各个 Go 程间进行通信。

想保证每次只有一个 Go 程能够访问一个共享的变量，怎样避免冲突？

使用 **互斥锁（Mutex）**

Go 标准库中提供了 sync.Mutex 互斥锁类型及其两个方法：

```
Lock
Unlock
```

可以通过在代码前调用 `Lock` 方法，在代码后调用 `Unlock` 方法来保证一段代码的互斥执行

也可以用 `defer` 语句来保证互斥锁一定会被解锁

```
// SafeCounter 是并发安全的
type SafeCounter struct {
    mu sync.Mutex
    v  map[string]int
}

// Inc 对给定键的计数加一
func (c *SafeCounter) Inc(key string) {
    c.mu.Lock()
    // 锁定使得一次只有一个 Go 协程可以访问映射 c.v。
    c.v[key]++
    c.mu.Unlock()
}

// Value 返回给定键的计数的当前值。
func (c *SafeCounter) Value(key string) int {
    c.mu.Lock()
    // 锁定使得一次只有一个 Go 协程可以访问映射 c.v。
    defer c.mu.Unlock()
    return c.v[key]
}

func main() {
    c := SafeCounter{v: make(map[string]int)}
    for i := 0; i < 1000; i++ {
        go c.Inc("somekey")
    }

    time.Sleep(time.Second)
    fmt.Println(c.Value("somekey"))
}
```









# Go工作区

工作区就是应用程序源代码所在的位置。 所有 Go 项目共享同一个工作区。 不过，从版本 1.11 开始，Go 已开始更改此方法

若要将工作区设置为其他位置，可以使用 $GOPATH 环境变量

```
export GOPATH=$HOME/go
source ~/.profile
```

每个 Go 工作区都包含三个基本文件夹：

- bin 包含应用程序中的可执行文件
- src 包括位于工作站中的所有应用程序源代码
- pkg 包含可用库的已编译版本。 编译器可以链接这些库，而无需重新编译它们

## iota

iota

[Go语言学习——三分钟看透iota - JackieZheng - 博客园 (cnblogs.com)](https://www.cnblogs.com/bigdataZJ/p/go-iota.html)

[Golang 使用 iota - 简书 (jianshu.com)](https://www.jianshu.com/p/08d6a4216e96)

# 标准库

## net

![img](./imgs/go2.png)

![go2](./imgs/go3.png)



[Go语言标准库学习之net——有趣的网络编程_go语言标准库之net-CSDN博客](https://blog.csdn.net/random_w/article/details/107765775)

[net包 listen - golang_net.listen-CSDN博客](https://blog.csdn.net/aixinaxc/article/details/88812259?spm=1001.2101.3001.6650.6&utm_medium=distribute.pc_relevant.none-task-blog-2~default~BlogCommendFromBaidu~Rate-6-88812259-blog-107765775.235^v40^pc_relevant_3m_sort_dl_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2~default~BlogCommendFromBaidu~Rate-6-88812259-blog-107765775.235^v40^pc_relevant_3m_sort_dl_base1&utm_relevant_index=13)

[Golang net 包学习和实战 - 搬砖程序员带你飞 - SegmentFault 思否](https://segmentfault.com/a/1190000022577103)

[标准库net/http包的基本使用 | Go 技术论坛 (learnku.com)](https://learnku.com/articles/84875)

[Go 语言使用 net 包实现 Socket 网络编程 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/143346084)

[史上最详细Go语言之网络编程介绍（干货！） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/302547547)

[Go 语言使用 net 包实现 Socket 网络编程 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/143346084)

[【Golang 源码包分析】01 net/http包 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/101995755)

[Golang net/http 标准库原理解读与源码分析 - 拾月凄辰 - 博客园 (cnblogs.com)](https://www.cnblogs.com/FengZeng666/p/15612399.html)

[Go 语言 HTTP 标准库的实现原理 | Go 语言设计与实现 (draveness.me)](https://draveness.me/golang/docs/part4-advanced/ch09-stdlib/golang-net-http/#请求和响应)

[(99+ 封私信 / 83 条消息) 如何阅读Golang的源码？ - 知乎 (zhihu.com)](https://www.zhihu.com/question/327615791)

# 连接数据库

[Go操作Redis实战 - itbsl - 博客园](https://www.cnblogs.com/itbsl/p/14198111.html#ssmembers获取所有成员)

# 环境变量

GO111MODULE：用来控制使用 go mod 模式还是 GOPATH 模式，值为 off, on 或 auto。

GCCGO：gccgo 命令运行'go build -compiler=gccgo'。

GOARCH：当前架构，例如 amd64, 386, arm, ppc64等。

GOBIN：Go 命令的默认二进制目录，即'go install'将安装命令的目录。

GOCACHE：Go 命令的缓存目录。

GOMODCACHE：go命令将存储下载模块的目录。

GODEBUG：启用各种调试工具，参见'go doc runtime'。

GOENV：Go 环境变量配置文件的位置。

GOFLAGS：Go 命令的标志位参数。

GOINSECURE：用于指定哪些域名下的仓库不校验CA证书。

GOOS：当前操作系统，例如 linux，darwin，windows，netbsd 等。

GOPATH：Go 项目的根目录。

GOPROXY：Go module 代理的 URL。

GOROOT：Golang 安装的根目录。

GOSUMDB：要使用的校验数据库的名称以及可选的公钥和URL

GOTMPDIR：go 命令写入的目录，临时的源文件、包和二进制文件。

GOVCS：列出可能与匹配服务器一起使用的版本控制命令。

GOWORK：workspace 设置。

# 工作区

工作区就是应用程序源代码所在的位置。 所有 Go 项目共享同一个工作区。 不过，从版本 1.11 开始，Go 已开始更改此方法

若要将工作区设置为其他位置，可以使用 $GOPATH 环境变量

export GOPATH=$HOME/go

source ~/.profile

每个 Go 工作区都包含三个基本文件夹：

\- bin 包含应用程序中的可执行文件

\- src 包括位于工作站中的所有应用程序源代码

\- pkg 包含可用库的已编译版本。 编译器可以链接这些库，而无需重新编译它们

# 标准库

[Go语言标准库学习之net——有趣的网络编程_go语言标准库之net-CSDN博客](https://blog.csdn.net/random_w/article/details/107765775)

[net包 listen - golang_net.listen-CSDN博客](https://blog.csdn.net/aixinaxc/article/details/88812259?spm=1001.2101.3001.6650.6&utm_medium=distribute.pc_relevant.none-task-blog-2~default~BlogCommendFromBaidu~Rate-6-88812259-blog-107765775.235^v40^pc_relevant_3m_sort_dl_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2~default~BlogCommendFromBaidu~Rate-6-88812259-blog-107765775.235^v40^pc_relevant_3m_sort_dl_base1&utm_relevant_index=13)

[Golang net 包学习和实战 - 搬砖程序员带你飞 - SegmentFault 思否](https://segmentfault.com/a/1190000022577103)

[标准库net/http包的基本使用 | Go 技术论坛 (learnku.com)](https://learnku.com/articles/84875)

[Go 语言使用 net 包实现 Socket 网络编程 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/143346084)

[史上最详细Go语言之网络编程介绍（干货！） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/302547547)