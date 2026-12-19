---
title: "Go语言学习"
description: ''
date: "2026-09-22"
updatedDate: "2026-09-22"
language: zh-CN
tags:
  - Golang
  - 编程语言
categories:
  - Golang
  - 编程语言
comments: false
---

# Go语言基础学习

> https://www.topgoer.com/

Go语言在多核并发上拥有原生的设计优势，Go语言从底层原生支持并发，无须第三方库、开发者的编程技巧和开发经验。主要目标是“兼具Python 等动态语言的开发速度和C/C++等编译型语言的性能与安全性”

经过 Go 语言重构的系统能使用更少的硬件资源获得更高的并发和I/O吞吐表现。

Go语言的并发是基于 `goroutine` 的，`goroutine` 类似于线程，但并非线程。可以将 `goroutine` 理解为一种虚拟线程。Go 语言运行时会参与调度 `goroutine`，并将 `goroutine` 合理地分配到每个 CPU 中，最大限度地使用CPU性能。开启一个goroutine的消耗非常小（大约2KB的内存），你可以轻松创建数百万个`goroutine`。

```
`goroutine`的启动时间比线程快。
`goroutine`原生支持利用channel安全地进行通信。
`goroutine`共享数据结构时无需使用互斥锁。
```

适合：

- 服务端开发
- 分布式系统，微服务
- 网络编程
- 区块链开发
- 内存KV数据库，例如boltDB、levelDB
- 云平台



```go
package main  // 声明 main 包，表明当前是一个可执行程序

import (
    "fmt"  // 导入内置 fmt 
)

func main(){  // main函数，是程序执行的入口
    fmt.Println("Hello World!")  // 在终端打印 Hello World!
}
```

Go优点：

- 自带gc。
- 静态编译，编译好后，扔服务器直接运行。
- 简单的思想，没有继承，多态，类等。
- 语法层支持并发，和拥有同步并发的channel类型，使并发开发变得非常方便。
- 简洁的语法，提高开发效率。
- 超级简单的交叉编译，仅需更改环境变量

```
1.自动立即回收。
    2.更丰富的内置类型。
    3.函数多返回值。
    4.错误处理。
    5.匿名函数和闭包。
    6.类型和接口。
    7.并发编程。
    8.反射。
    9.语言交互性。
```

## 基础语法

可见性：

```
  1）声明在函数内部，是函数的本地值，类似private
    2）声明在函数外部，是对当前包可见(包内所有.go文件都可见)的全局值，类似protect
    3）声明在函数外部且首字母大写是所有包可见的全局值,类似public
```



Go的程序是保存在多个.go文件中，文件的第一行就是package XXX声明，用来说明该文件属于哪个包(package)，package声明下来就是import声明，再下来是类型，变量，常量，函数的声明。

```
 var（声明变量）, const（声明常量）, type（声明类型） ,func（声明函数）。
```



声明变量：

```go
var name string  // 变量名  变量类型
var (
  b int
  c bool
)     // 批量变量声明

// 声明时就初始化
var sex int = 1
var name, sex = "hello", 1

// 如果在函数内部，比如main()，可以简略写
m := 200   // 声明并初始化

x, _ := foo()  // _ 表示“匿名变量”，常被忽略

// 常量在定义的时候必须赋值
const pi = 3.1415
const (
  pi = 3.1415
  e = 2.7182
)
const (  // 省略了值则表示和上面一行的值相同
        n1 = 100
        n2
        n3
    )
```

Go语言在声明变量的时候，会自动对变量对应的内存区域进行初始化操作。每个变量会被初始化成其类型的默认值，例如： 整型和浮点型变量的默认值为0。 字符串变量的默认值为空字符串。 布尔型变量默认为`false`。 切片、函数、指针变量的默认为`nil`。

> 函数外的每个语句都必须以关键字开始（var、const、func等）
>
> `:=` 不能使用在函数外。
>
> `_` 多用于占位，表示忽略值。



### 数组array

**同一种数据类型**的**固定长度**的序列。

```go
var a [len]int   // len数组长度必须是常量; 一旦定义，长度不能变

var arr0 [5]int = [5]int{1, 2, 3}
var arr1 = [5]int{1, 2, 3, 4, 5}
var arr2 = [...]int{1, 2, 3, 4, 5, 6}
var str = [5]string{3: "hello world", 4: "tom"}
// 在函数内部，简写
a := [3]int{1, 2}           // 未初始化元素值为 0。
b := [...]int{1, 2, 3, 4}   // 通过初始化值确定数组长度。
c := [5]int{2: 100, 4: 200} // 使用索引号初始化元素。
d := [...]struct {
    name string
    age  uint8
}{
    {"user1", 10}, // 可省略元素类型。
    {"user2", 20}, // 别忘了最后一行的逗号。
}

// 多维
var arr0 [5][3]int
var arr1 [2][3]int = [...][3]int{{1, 2, 3}, {7, 8, 9}}

a := [2][3]int{{1, 2, 3}, {4, 5, 6}}
b := [...][2]int{{1, 1}, {2, 2}, {3, 3}} // 第 2 纬度不能用 "..."。
```

长度是数组类型的一部分，因此，`var a[5] int` 和 `var a[10]int` 是不同的类型

```GO
// 下标是从0开始，最后一个元素下标是：len-1
for i := 0; i < len(a); i++ {
}
for index, v := range a {
}

// 指针数组 
[n]*T
//数组指针 
*[n]T
```

访问越界，如果下标在数组合法范围之外，则触发访问越界，会panic

数组是值类型，赋值和传参会**复制整个数组**，而不是指针。因此改变副本的值，不会改变本身的值

注意：值拷贝行为会造成性能问题，通常会建议使用 slice，或数组指针。

```go
func test(x [2]int) {
    fmt.Printf("x: %p\n", &x)
    x[1] = 1000
}
```

```go
func printArr(arr *[5]int) {
    arr[0] = 10
    for i, v := range arr {
        fmt.Println(i, v)
    }
}

func main() {
    var arr1 [5]int
    printArr(&arr1)  // 传地址 (指针)
    fmt.Println(arr1)
    arr2 := [...]int{2, 4, 6, 8, 10}
    printArr(&arr2)
    fmt.Println(arr2)
}
```



### 切片slice

slice 并不是数组或数组指针。它通过内部指针和相关属性引用数组片段，以实现变长方案。

切片是数组的一个引用，因此切片是引用类型。但自身是结构体，值拷贝传递。

切片的长度可以改变，因此，切片是一个可变的数组。

切片遍历方式和数组一样，可以用 `len()` 求长度。表示可用元素数量，读写操作不能超过该限制。 

cap可以求出slice最大扩张容量，不能超出数组限制。`0 <= len(slice) <= len(array)`，其中array是slice引用的数组。
```go
var str []string 

func main() {
   //1.声明切片
   var s1 []int
   if s1 == nil {
      fmt.Println("是空")
   } 
   // 2.:=
   s2 := []int{}
   // 3.make()
   var s3 []int = make([]int, 0)  
   fmt.Println(s1, s2, s3)
   // 4.初始化赋值
   var s4 []int = make([]int, 0, 0)
   fmt.Println(s4)
   s5 := []int{1, 2, 3}
   fmt.Println(s5)
   // 5.从数组切片
   arr := [5]int{1, 2, 3, 4, 5}
   var s6 []int
   s6 = arr[1:4]  //  前包后不包 [ , )
   fmt.Println(s6)
}

// 多维
data := [][]int{
        []int{1, 2, 3},
        []int{100, 200},
        []int{11, 22, 33, 44},
    }
```

```go
var arr = [...]int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
var slice0 []int = arr[start:end]  // start ~ end (不包含 arr[end])
var slice1 []int = arr[:end]       // 0 ~ end  
var slice2 []int = arr[start:]     // start ~ len-1
var slice3 []int = arr[:]  // 0 ~ len-1
var slice4 = arr[:len(arr)-1]      //去掉切片的最后一个元素
// 局部：
arr2 := [...]int{9, 8, 7, 6, 5, 4, 3, 2, 1, 0}
slice5 := arr[start:end]
slice6 := arr[:end]        
slice7 := arr[start:]     
slice8 := arr[:]  
slice9 := arr[:len(arr)-1] //去掉切片的最后一个元素
```

使用 make 动态创建slice，避免了数组必须用常量做长度的麻烦。还可用指针直接访问底层数组，退化成普通数组操作。

```GO
var slice0 []int = make([]int, 10)  // [0 0 0 0 0 0 0 0 0 0]
var slice1 = make([]int, 10)        // [0 0 0 0 0 0 0 0 0 0]
var slice2 = make([]int, 10, 10)    // [0 0 0 0 0 0 0 0 0 0]
slice3 := make([]int, 10)
slice4 := make([]int, 10)     // 省略cap，则 len=cap
slice5 := make([]int, 10, 10) // len-长度, cap-容量
```

如果超出原 slice.cap 限制，就会重新分配底层数组，即便原数组并未填满。重新分配了底层数组，并复制数据。（使用时仍然用原变量名）通常以 2 倍容量重新分配底层数组。在大批量添加数据时，建议一次性分配足够大的空间，以减少内存分配和数据复制开销。或初始化足够长的 len 属性，改用索引号进行操作。及时释放不再使用的 slice 对象，避免持有过期数组，造成 GC 无法回收。

```go
data := [...]int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
s1 := data[8:]
s2 := data[:5]
copy(s2, s1)
```

copy ：函数 copy 在两个 slice 间复制数据，复制长度以 len 小的为准。两个 slice 可指向同一底层数组，允许元素区间重叠。

应及时将所需数据 copy 到较小的 slice，以便释放超大号底层数组内存

```go
// 遍历
 data := [...]int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
slice := data[:]
for index, value := range slice {
    fmt.Printf("inde : %v , value : %v\n", index, value)
}
```

string底层就是一个byte的数组，因此，也可以进行切片操作。

```go
str := "hello world"
s1 := str[0:5]
// string本身是不可变的
str := "Hello world"
s := []byte(str)   //中文字符需要用[]rune(str)
s[6] = 'G'
s = s[:8]
s = append(s, '!')
str = string(s)  // Hello Go!
```

 `data[6:8]`，从第6位到第8位（返回6， 7），长度len为2， 最大可扩充长度cap为4（6-9）

另一种写法：` data[:6:8] `每个数字前都有个冒号， slice内容为data从0到第6位，长度len为6，最大扩充项cap设置为8

`a[x:y:z]`： 切片内容 [x:y] 切片长度: y-x 切片容量:z-x



### Go指针, make

Go语言中的指针不能进行偏移和运算，是安全指针。

Go语言中的函数传参都是值拷贝，当我们想要修改某个变量的时候，我们可以创建一个指向该变量地址的指针变量。传递数据使用指针，而无须拷贝数据。类型指针不能进行偏移和运算。

Go的指针操作只需要记住两个符号：`&`（取地址）和`*`（根据地址取值）。

```go
ptr := &v  // 取地址
```

每个变量在运行时都拥有一个地址，这个地址代表变量在内存中的位置。

对指针使用`*`操作，也就是指针取值

```go
 a := 10
b := &a // 取变量a的地址，将指针保存到b中
c := *b // 指针取值（根据指针去内存取值）
```

```go
func modify2(x *int) {
    *x = 100
}
modify2(&a)
```

空指针：当一个指针被定义后没有分配到任何变量时，它的值为 `nil`

```go
var p *string
if p != nil {
    fmt.Println("非空")
} else {
    fmt.Println("空值")
}
```

Go语言对于**引用类型的变量**，在使用的时候**不仅要声明，还要为它分配内存空间**，否则我们的值就没办法存储。

而对于值类型的声明不需要分配内存空间，是因为它们在声明的时候已经默认分配好了内存空间。

`new`和`make`是内建的两个函数，主要用来分配内存.

new函数不太常用，使用new函数得到的是一个类型的指针，并且该指针对应的值为该类型的零值。

```go
a := new(int)
b := new(bool)
fmt.Printf("%T\n", a) // *int
fmt.Printf("%T\n", b) // *bool
fmt.Println(*a)       // 0
fmt.Println(*b)       // false

var a *int  // 只声明，没初始化，无法赋值
a = new(int) // 使用new初始化
*a = 10
fmt.Println(*a)
```

`make`也是用于内存分配的，区别于new，它**只用于slice、map以及chan的内存创建**，而且它返回的类型就是这三个类型本身，而不是他们的指针类型，因为这三种类型就是引用类型。

最常用：在使用slice、map以及channel的时候，都需要使用make进行初始化，然后才可以对它们进行操作。

```go
var b map[string]int
b = make(map[string]int, 10)
```



### Map

map是一种**无序**的**基于key-value**的数据结构，Go语言中的map是引用类型，必须初始化才能使用。

map类型的变量默认初始值为nil，需要使用make()函数来分配内存

```go
map[KeyType]ValueType
make(map[KeyType]ValueType, [cap])  
// cap表示map的容量，不是必须，但是我们应在初始化map的时候就为其指定一个合适的容量
```

```go
scoreMap := make(map[string]int, 8)
scoreMap["张三"] = 90
scoreMap["小明"] = 100
fmt.Println(scoreMap)
fmt.Println(scoreMap["小明"])

// 声明时就赋值
userInfo := map[string]string{
    "username": "pprof.cn",
    "password": "123456",
}
fmt.Println(userInfo) //
```

判断某个键key是否存在：

```go
value, ok := map[key] // 如果key存在ok为true,v为对应的值
// 不存在 ok 为 false, v 为值类型的零值
scoreMap := make(map[string]int)
scoreMap["张三"] = 90
v, ok := scoreMap["张三"]
if ok {
    fmt.Println(v)
}
```

使用for range遍历map

```go
scoreMap := make(map[string]int)
scoreMap["张三"] = 90
scoreMap["小明"] = 100
for k, v := range scoreMap {
    fmt.Println(k, v)
}

// 只想遍历key
for k := range scoreMap {
    fmt.Println(k)
}
```

注意： 遍历map时的元素顺序与添加键值对的顺序无关。 （本身是无序的）

可以在遍历前先对key排序 `sort.Strings(keys)` ，之后再遍历。

使用delete()内建函数从map中删除一组键值对：

```go
delete(map, key)

scoreMap := make(map[string]int)
scoreMap["小明"] = 100
delete(scoreMap, "小明")
```



```go
// 切片中的元素为map类型
var mapSlice = make([]map[string]string, 3)
mapSlice[0] = make(map[string]string, 10)
mapSlice[0]["name"] = "王五"
mapSlice[0]["password"] = "123456"
// map中值为切片类型
var sliceMap = make(map[string][]string, 3)
key := "中国"
value, ok := sliceMap[key]
if !ok {
    value = make([]string, 0, 2)
}
value = append(value, "北京", "上海")
sliceMap[key] = value
```

### 结构体struct

Go语言中**没有“类”的概念**，也不支持“类”的继承等面向对象的概念。Go语言中**通过结构体的内嵌再配合接口**比面向对象具有更高的扩展性和灵活性。

Go语言中可以使用type关键字来定义自定义类型：可以基于内置的基本类型定义，也可以通过struct定义

```go
//将MyInt定义为int类型
type MyInt int
```

类型别名规定：TypeAlias只是Type的别名，本质上TypeAlias与Type是同一个类型。

```go
type TypeAlias = Type
type byte = uint8
type rune = int32
```

```go
//类型定义
type NewInt int

//类型别名
type MyInt = int

func main() {
    var a NewInt
    var b MyInt
    fmt.Printf("type of a:%T\n", a) //type of a:main.NewInt
    fmt.Printf("type of b:%T\n", b) //type of b:int
}
```

Go语言提供了结构体，英文名称struct，可以封装多个基本数据类型。

结构体中**字段大写开头表示可公开访问**，**小写表示私有**（仅在定义当前结构体的包中可访问）。

Go语言中**通过struct来实现面向对象**。

```go
type 类型名 struct {
    字段名 字段类型
    字段名 字段类型
    …
}
```

- 类型名：标识自定义结构体的名称，在**同一个包内不能重复**。
- 字段名：表示结构体字段名。结构体中的字段名必须唯一。
- 字段类型：表示结构体字段的具体类型。

```go
type person struct {
    name string
    city string
    age  int8
}
// or
type person1 struct {
    name, city string
    age        int8
}
```

语言内置的基础数据类型是用来描述一个值的，而结构体是用来描述一组值的。

只有**当结构体实例化时，才会真正地分配**内存。也就是**必须实例化后才能使用结构体的字段**。

结构体本身也是一种类型，我们可以像声明内置类型一样使用var关键字**声明结构体类型**。

```go
type person struct {
    name string
    city string
    age  int8
}

func main() {
    var p1 person  // 
    p1.name = "pprof.cn"
    p1.city = "北京"
    p1.age = 18
    fmt.Printf("p1=%s\n", p1.name)  //
}
```

定义一些临时数据结构等场景下还可以使用匿名结构体。

```go
var user struct{Name string; Age int}
user.Name = "pprof.cn"
user.Age = 18
```

可以通过使用new关键字对结构体进行实例化，得到的是结构体的地址。

> 在Go语言中支持对结构体指针直接使用 `.` 来访问结构体的成员

```go
var p2 = new(person)
p2.name = "测试"
p2.age = 18
```

使用&对结构体进行取地址操作相当于对该结构体类型进行了一次new实例化操作。

```go
p3 := &person{}
fmt.Printf("%T\n", p3)     //*main.person
fmt.Printf("p3=%#v\n", p3) //p3=&main.person{name:"", city:"", age:0}
p3.name = "博客"  // 语法糖：(*p3).name = "博客"
```

使用键值对对结构体进行初始化时，键对应结构体的字段，值对应该字段的初始值。

```go
p5 := person{
    name: "pprof.cn",
    city: "北京",
    age:  18,
}
```

当某些字段没有初始值的时候，该字段可以不写。此时，没有指定初始值的字段的值就是该字段类型的零值。

初始化结构体的时候可以简写，也就是初始化的时候不写键，直接写值：

```go
p8 := &person{
    "pprof.cn",
    "北京",
    18,
}
```

但注意

- 必须初始化结构体的所有字段。
- 初始值的填充顺序必须与字段在结构体中的声明顺序一致。
- 该方式不能和键值初始化方式混用



Go语言的结构体没有构造函数，可以自己实现。

```go
func newPerson(name, city string, age int8) *person {
    return &person{
        name: name,
        city: city,
        age:  age,
    }
}
// p9 := newPerson("pprof.cn", "测试", 90)
```



Go语言中的方法（Method）是一种**作用于特定类型变量**的函数。这种特定类型变量叫做接收者（Receiver）。接收者的概念就类似于其他语言中的this或者 self。

方法与函数的区别是，函数不属于任何类型，方法属于特定的类型。

```go
func (接收者变量 接收者类型) 方法名(参数列表) (返回参数) {
    函数体
}
```

- 接收者变量：接收者中的参数变量名在命名时，官方建议使用接收者类型名的第一个小写字母，而不是self、this之类的命名。例如，Person类型的接收者变量应该命名为 p。
- 接收者类型：接收者类型和参数类似，可以是指针类型和非指针类型。

```go
//Person 结构体
type Person struct {
    name string
    age  int8
}
//NewPerson 构造函数
func NewPerson(name string, age int8) *Person {
    return &Person{
        name: name,
        age:  age,
    }
}

//Dream-Person做梦的method
func (p Person) Dream() {
    fmt.Printf("%s的梦想！\n", p.name)
}

func main() {
    p1 := NewPerson("测试", 25)
    p1.Dream()
}
```

**指针类型的接收者由一个结构体的指针**组成，由于指针的特性，**调用方法时修改接收者指针的任意成员变量**，在方法结束后，修改**都是有效**的。这种方式就十分接近于其他语言中面向对象中的this或者self。

```go
// SetAge 设置p的年龄
// 使用指针接收者
func (p *Person) SetAge(newAge int8) {
    p.age = newAge
}

func main() {
    p1 := NewPerson("测试", 25)
    fmt.Println(p1.age) // 25
    p1.SetAge(30)
    fmt.Println(p1.age) // 30
}
```

- 需要修改接收者中的值
- 接收者是拷贝代价比较大的大对象
- 保证一致性，如果有某个方法使用了指针接收者，那么其他的方法也应该使用指针接收者。

当**方法作用于值类型接收者**时，Go语言会在代码运行时将接收者的值复制一份。在值类型接收者的方法中可以获取接收者的成员值，但**修改操作只是针对副本**，**无法修改接收者变量本身**。

```go
func (p Person) SetAge2(newAge int8) {
    p.age = newAge
}

func main() {
    p1 := NewPerson("测试", 25)
    p1.Dream()
    fmt.Println(p1.age) // 25
    p1.SetAge2(30) // (*p1).SetAge2(30)
    fmt.Println(p1.age) // 25
}
```

Go语言中，接收者的类型可以是任何类型，不仅仅是结构体，**任何类型都可以拥有方法**。

```go
//MyInt 将int定义为自定义MyInt类型
type MyInt int

//SayHello 为MyInt添加一个SayHello的方法
func (m MyInt) SayHello() {
    fmt.Println("Hello, 我是一个int。")
}
func main() {
    var m1 MyInt
    m1.SayHello() //Hello, 我是一个int。
    m1 = 100
    fmt.Printf("%#v  %T\n", m1, m1) //100  main.MyInt
}
```

注意： 非本地类型不能定义方法，也就是说我们**不能给别的包的类型定义方法**。



结构体允许其成员字段在声明时没有字段名而只有类型，这种没有名字的字段就称为匿名字段。

```go
type Person struct {
    string
    int
}

p1 := Person{
    "pprof.cn",
    18,
}
```

匿名字段默认采用类型名作为字段名，结构体要求字段名称必须唯一，因此一个结构体中同种类型的匿名字段只能有一个。



一个结构体中可以嵌套包含另一个结构体或结构体指针。

```go
//Address 地址结构体
type Address struct {
    Province string
    City     string
}
//User 用户结构体
type User struct {
    Name    string
    Gender  string
    Address Address  // 使用结构体
}

func main() {
    user1 := User{
        Name:   "pprof",
        Gender: "女",
        Address: Address{
            Province: "黑龙江",
            City:     "哈尔滨",
        },
    }
}

// 匿名结构体
//Address 地址结构体
type Address struct {
    Province string
    City     string
}

//User 用户结构体
type User struct {
    Name    string
    Gender  string
    Address //匿名结构体 
}

func main() {
    var user2 User
    user2.Name = "pprof"
    user2.Gender = "女"
    user2.Address.Province = "黑龙江"    //通过匿名结构体.字段名访问
    user2.City = "哈尔滨"                //直接访问匿名结构体的字段名
}
```

当访问结构体成员时会先在结构体中查找该字段，找不到再去匿名结构体中查找。

注意：嵌套结构体内部可能存在相同的字段名。这个时候为了避免歧义需要指定具体的内嵌结构体的字段。

```go
//Address 地址结构体
type Address struct {
    Province   string
    City       string
    CreateTime string  //
}

//Email 邮箱结构体
type Email struct {
    Account    string
    CreateTime string  //
}

//User 用户结构体
type User struct {
    Name   string
    Gender string
    Address
    Email
}

func main() {
    var user3 User
    user3.Name = "pprof"
    user3.Gender = "女"
    // user3.CreateTime = "2019" //ambiguous selector user3.CreateTime
    user3.Address.CreateTime = "2000" //指定Address结构体中的CreateTime
    user3.Email.CreateTime = "2000"   //指定Email结构体中的CreateTime
}
```

Go语言中**使用结构体**也可以实现其他编程语言中**面向对象的继承**。

```go
//Animal 动物
type Animal struct {
    name string
}

func (a *Animal) move() {
    fmt.Printf("%s会动！\n", a.name)
}

//Dog 狗
type Dog struct {
    Feet    int8
    *Animal //通过嵌套匿名结构体实现继承
}

func (d *Dog) woof() {
    fmt.Printf("%s会汪汪汪~\n", d.name)
}

func main() {
    d1 := &Dog{
        Feet: 4,
        Animal: &Animal{ //注意嵌套的是结构体指针
            name: "乐乐",
        },
    }
    d1.woof() //乐乐会汪汪汪~
    d1.move() //乐乐会动！
}
```



Tag是**结构体的元信息**，可以在运行的时候**通过反射的机制读取**出来。

Tag在结构体字段的后方定义，由一对反引号包裹起来

```go
`key1:"value1" key2:"value2"`
```

结构体 Tag 由一个或多个键值对组成。键与值使用冒号分隔，值用双引号括起来。键值对之间使用一个空格分隔。 

注意：为结构体编写Tag时，必须严格遵守键值对的规则。结构体标签的解析代码的容错能力很差，一旦格式写错，编译和运行时都不会提示任何错误，通过反射也无法正确取值。例如**不要在key和value之间添加空格**。

```go
// 为Student结构体的每个字段定义json序列化时使用的Tag
type Student struct {
    ID     int    `json:"id"` //通过指定tag实现json序列化该字段时的key
    Gender string //json序列化是默认使用字段名作为key
    name   string //私有不能被json包访问
}
```



### json序列化

JSON(JavaScript Object Notation) 是一种轻量级的数据交换格式。易于人阅读和编写。同时也易于机器解析和生成。JSON键值对是用来保存JS对象的一种方式，键/值对组合中的键名写在前面并用双引号""包裹，使用冒号:分隔，然后紧接着值；多个键值之间使用英文,分隔。

```go
//Student 学生
type Student struct {
    ID     int
    Gender string
    Name   string
}
//Class 班级
type Class struct {
    Title    string
    Students []*Student
}

c := &Class{
    Title:    "101",
    Students: make([]*Student, 0, 200),
}
for i := 0; i < 4; i++ {
    stu := &Student{
        Name:   fmt.Sprintf("stu%02d", i),
        Gender: "男",
        ID:     i,
    }
    c.Students = append(c.Students, stu)
}

//JSON序列化：结构体-->JSON格式的字符串
data, err := json.Marshal(c)
//JSON反序列化：JSON格式的字符串-->结构体
str := `{"Title":"101","Students":[{"ID":0,"Gender":"男","Name":"stu00"},{"ID":1,"Gender":"男","Name":"stu01"},{"ID":2,"Gender":"男","Name":"stu02"},{"ID":3,"Gender":"男","Name":"stu03"}]}`
c1 := &Class{}
err = json.Unmarshal([]byte(str), c1)
```



### if,switch

```go
if 布尔表达式 {
    /* 在布尔表达式为 true 时执行 */
}

if n := "abc"; x > 0 {   // 初始化语句未必就是定义变量， 如 println("init") 也是可以的。
    println(n[2])
} else if x < 0 {    // 注意 else if 和 else 左大括号位置。
    println(n[1])
} else {
    println(n[0])
}
```

- 可省略条件表达式括号。
- 初始化语句，可定义代码块局部变量。 
- 代码块左 括号必须在条件表达式尾部
- 不支持三元操作符(三目运算符) `a > b ? a : b`

switch 语句用于基于不同条件执行不同动作，**每一个 case 分支都是唯一的，从上直下逐一测试**，直到匹配为止。 Golang switch 分支表达式可以是任意类型，不限于常量。**可省略 break，默认自动终止**。

```GO
var marks int = 90

switch marks {
    case 90: grade = "A"
    case 80: grade = "B"
    case 50,60,70 : 
    	grade = "C"
    default: grade = "D"  
}
```

变量 var1 可以是任何类型，而 val1 和 val2 则可以是同类型的任意值。类型不被局限于常量或整数，但必须是相同的类型；或者最终结果为相同类型的表达式。

switch 语句还可以被用于 type-switch 来判断某个 interface 变量中实际存储的变量类型。

```go
switch x.(type){
    case type:
       statement(s)      
    case type:
       statement(s)
    /* 你可以定义任意个数的case */
    default: /* 可选 */
       statement(s)
}

func main() {
    var x interface{}
    //写法一：
    switch i := x.(type) { // 带初始化语句
    case nil:
        fmt.Printf(" x 的类型 :%T\r\n", i)
    case int:
        fmt.Printf("x 是 int 型")
    case func(int) float64:
        fmt.Printf("x 是 func(int) 型")
    case bool, string:
        fmt.Printf("x 是 bool 或 string 型")
    default:
        fmt.Printf("未知型")
    }
    //写法二
    var j = 0
    switch j {
    case 0:
    case 1:
        fmt.Println("1")
    case 2:
        fmt.Println("2")
    default:
        fmt.Println("def")
    }
    //写法三
    var k = 0
    switch k {
    case 0:
        println("fallthrough")
        fallthrough
        /*
            Go的switch非常灵活，表达式不必是常量或整数，执行的过程从上至下，直到找到匹配项；
            如果switch没有表达式，它会匹配true。
            Go里面switch默认相当于每个case最后带有break，
            匹配成功后不会自动向下执行其他case，而是跳出整个switch,
            但是可以使用fallthrough强制执行后面的case代码。
        */
    case 1:
        fmt.Println("1")
    case 2:
        fmt.Println("2")
    default:
        fmt.Println("def")
    }
    //写法四
    var n = 0
    switch { //省略条件表达式，可当 if...else if...else
    case n > 0 && n < 10:
        fmt.Println("i > 0 and i < 10")
    case n > 10 && n < 20:
        fmt.Println("i > 10 and i < 20")
    default:
        fmt.Println("def")
    }
}
```

### select

select 语句类似于 switch 语句，但是select**会随机执行一个可运行的case**。如果**没有case可运行，它将阻塞**，直到有case可运行。

select 是Go中的一个控制结构，类似于用于通信的switch语句。**每个case必须是一个通信操作**，**要么是发送要么是接收**。

一个默认的子句应该总是可运行的。

```go
select {
    case communication clause  :
       statement(s);      
    case communication clause  :
       statement(s);
    /* 你可以定义任意数量的 case */
    default : /* 可选 */
       statement(s);
}
```

- 每个case都必须是一个通信  (每个case语句里必须是一个IO操作)
- 所有channel表达式都会被求值
- 所有被发送的表达式都会被求值
- 如果任意某个通信可以进行，它就执行；其他被忽略。
- 如果有多个case都可以运行，Select会随机公平地选出一个执行。其他不会执行。
- 否则：
- ​    如果有default子句，则执行该语句。
- ​    如果没有default字句，select将阻塞，直到某个通信可以运行；Go不会重新对channel或值进行求值。

```go
var c1, c2, c3 chan int
var i1, i2 int
select {
    case i1 = <-c1:
    fmt.Printf("received ", i1, " from c1\n")
    case c2 <- i2:
    fmt.Printf("sent ", i2, " to c2\n")
    case i3, ok := (<-c3):  // same as: i3, ok := <-c3
    if ok {
        fmt.Printf("received ", i3, " from c3\n")
    } else {
        fmt.Printf("c3 is closed\n")
    }
    default:
    fmt.Printf("no communication\n")
}  
```

select可以监听channel的数据流动.

在一个select语句中，Go会按顺序从头到尾评估每一个发送和接收的语句。

```go
select { //不停的在这里检测
    case <-chanl : //检测有没有数据可以读
    //如果chanl成功读取到数据，则进行该case处理语句
    case chan2 <- 1 : //检测有没有可以写
    //如果成功向chan2写入数据，则进行该case处理语句


    //假如没有default，那么在以上两个条件都不成立的情况下，就会在此阻塞
    //一般default不写在里面，select中的default子句总是可运行的，因为会很消耗CPU资源
    default:
    //如果以上都没有符合条件，那么则进行default处理流程
}
```

select是Go中的一个控制结构，类似于switch语句，用于处理异步IO操作。select会监听case语句中channel的读写操作，当case中channel读写操作为非阻塞状态（即能读写）时，将会触发相应的动作。 select中的case语句必须是一个channel操作

select中的default子句总是可运行的。

如果有多个case都可以运行，select会随机公平地选出一个执行，其他不会执行。

如果没有可运行的case语句，且有default语句，那么就会执行default的动作。

如果没有可运行的case语句，且没有default语句，select将阻塞，直到某个case通信可以运行

[典型用法]

```go
// 1.超时判断
// 使用全局resChan来接受response，如果时间超过3S,resChan中还没有数据返回，则第二条case将执行
var resChan = make(chan int)
// do request
func test() {
    select {
    case data := <-resChan:
        doData(data)
    case <-time.After(time.Second * 3):
        fmt.Println("request time out")
    }
}

func doData(data int) {
    //...
}

// 2. 退出
//主线程（协程）中如下：
var shouldQuit=make(chan struct{})
fun main(){
    {
        //loop
    }
    //...out of the loop
    select {
        case <-c.shouldQuit:
            cleanUp()
            return
        default:
        }
    //...
}

//再另外一个协程中，如果运行遇到非法操作或不可处理的错误，就向shouldQuit发送数据通知程序停止运行
close(shouldQuit)

// 3.判断channel阻塞
//在某些情况下是存在不希望channel缓存满了的需求的，可以用如下方法判断
ch := make (chan int, 5)
//...
data：=0
select {
case ch <- data:
default:
    //做相应操作，比如丢弃data。视需求而定
}
```

### for, range

for支持三种循环方式，包括类似 while 的语法。

```go
for init; condition; post { }
for condition { }
for { }
```

- init： 一般为赋值表达式，给控制变量赋初值；
- condition： 关系表达式或逻辑表达式，循环控制条件；
- post： 一般为赋值表达式，给控制变量增量或减量。

​    for语句执行过程如下：
​    ①先对表达式 init 赋初值；
​    ②判别赋值表达式 init 是否满足给定 condition 条件，若其值为真，满足循环条件，则执行循环体内语句，然后执行 post，进入第二次循环，再判别 condition；否则判断 condition 的值为假，不满足条件，就终止for循环，执行循环体外语句。

```go
s := "abc"

for i, n := 0, len(s); i < n; i++ { // 常见的 for 循环，支持初始化语句。
    println(s[i])
}

n := len(s)
for n > 0 {                // 替代 while (n > 0) {}
    println(s[n])        // 替代 for (; n > 0;) {}
    n-- 
}

for {                    // 替代 while (true) {}
    println(s)            // 替代 for (;;) {}
}
```

for 循环中嵌套一个或多个 for 循环:

```go
for [condition |  ( init; condition; increment ) | Range]
{
   for [condition |  ( init; condition; increment ) | Range]
   {
      statement(s)
   }
   statement(s)
}
```

如过循环中条件语句永远不为 false 则会进行无限循环

```go
for true  {
    fmt.Printf("这是无限循环。\n");
}
```





## `panic()`

Go 语言的一个内置函数，用于触发运行时恐慌（Runtime Panic），**立即停止当前函数的正常执行，并沿着函数调用栈向上逐层退出。**

如果没有被 `recover()` 捕获，最终会导致整个 Go 程序退出。

有三个经常一起使用的关键机制：

| 机制      | 作用                         |
| --------- | ---------------------------- |
| `panic`   | 触发异常，停止正常执行       |
| `defer`   | 在函数退出前执行清理操作     |
| `recover` | 捕获 panic，阻止异常继续传播 |

```go
package main

import "fmt"

func main() {
    fmt.Println("Step 1")

    panic("发生严重错误")

    fmt.Println("Step 2")
}
/*
Step 1
panic: 发生严重错误

goroutine 1 [running]:
main.main()
    main.go:8
exit status 2
*/
```

发生 panic 后，Go 会开始进行**栈展开（Stack Unwinding）**。 panic 会沿着当前 Goroutine 的函数调用栈向上传播，而不是仅仅退出当前函数。

- `return` 只会结束当前函数，然后将控制权交还给调用者

panic 分为两种：主动触发和运行时自动触发。

- 主动触发（Explicit Panic）：主动调用 `panic()`

- 运行时自动触发（Runtime Panic）：Go Runtime 检测到非法操作时自动触发

  ```go
  // 数组或切片越界
  nums := []int{10, 20, 30}
  fmt.Println(nums[5])
  ```

即使发生 panic，**已经注册的 `defer` 仍然会执行**。

- `defer` 按照 LIFO（Last In, First Out，后进先出）的顺序执行



`recover()` 是 Go 的另一个内置函数，用于捕获正在传播的 panic。

- 如果成功捕获 panic，它会返回传入 `panic()` 的值。

  如果没有正在发生的 panic，则返回 `nil`

```go
func main() {
    defer func() {
        if err := recover(); err != nil {
            fmt.Println("捕获异常:", err)
        }
    }()

    fmt.Println("start")
    panic("something went wrong")
    fmt.Println("end")
}
```

- **ecover 可以阻止 panic 继续传播，但不能让程序回到 panic 发生的位置继续执行。**
- **recover 必须在 defer 中直接调用**  （因为执行到 panic 时，后面的代码已经无法正常执行）



**panic 只会沿着当前 Goroutine 的调用栈传播，recover 也只能捕获当前 Goroutine 中的 panic。**

- 正确的做法是在需要保护的 Goroutine 内部设置 recover



Go 并不推荐像 Java 一样，使用异常机制处理所有业务错误。

Go 更倾向于显式返回 `error`。

- **能够预期、能够处理的错误，优先使用 error，而不是 panic**
- Go 的 panic 更接近一种异常退出机制，而不是日常业务错误处理机制

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }

    return a / b, nil
}

result, err := divide(10, 0)

if err != nil {
    fmt.Println(err)
    return
}

fmt.Println(result)
```

| 比维度                   | error           | panic                  |
| ------------------------ | --------------- | ---------------------- |
| 类型                     | 普通返回值      | 异常控制流机制         |
| 是否中断调用栈           | 否              | 是                     |
| 调用者处理方式           | `if err != nil` | `defer + recover`      |
| 是否显式体现在函数签名中 | 通常是          | 否                     |
| 是否可能导致进程退出     | 本身不会        | 会                     |
| 适用场景                 | 可预期的错误    | 严重异常或特殊控制流程 |
| Go 日常开发使用频率      | 非常高          | 较低                   |

| 场景                         | 推荐方式                      |
| ---------------------------- | ----------------------------- |
| 用户输入错误                 | error                         |
| API Key 无效                 | error                         |
| 数据库查询失败               | error                         |
| 网络连接失败                 | error                         |
| LLM API 请求超时             | error                         |
| 模型供应商限流               | error                         |
| JSON 解析失败                | error                         |
| 程序启动时关键配置无法初始化 | 可以 panic 或明确退出         |
| 程序内部不变量被破坏         | 可以 panic                    |
| HTTP 响应需要强制异常中止    | `panic(http.ErrAbortHandler)` |





## 函数

-   • 无需声明原型。
- ​    • 支持不定 变参。
- ​    • 支持多返回值。
- ​    • 支持命名返回参数。 
- ​    • 支持匿名函数和闭包。
- ​    • 函数也是一种类型，一个函数可以赋值给变量。

- 不支持 嵌套 (nested) 一个包不能有两个名字一样的函数。
- • 不支持 重载 (overload) 
- • 不支持 默认参数 (default parameter)。

函数声明包含一个函数名，参数列表， 返回值列表和函数体。如果函数没有返回值，则返回列表可以省略。函数从第一条语句开始执行，直到执行return语句或者执行函数的最后一条语句。

注意：类型在变量名之后 

当两个或多个连续的函数命名参数是同一类型，则除了最后一个类型之外，其他都可以省略。

函数可以返回任意数量的返回值。有返回值的函数，必须有明确的终止语句，否则会引发编译错误。

使用关键字 func 定义函数，左大括号依旧不能另起一行。

```go
func test(x, y int, s string) (int, string) {
    // 类型相同的相邻参数，参数类型可合并。 多返回值必须用括号。
    n := x + y          
    return n, fmt.Sprintf(s, n)
}
```

函数是第一类对象，可作为参数传递。建议将复杂签名定义为函数类型，以便于阅读：

```go
func test(fn func() int) int {
    return fn()
}
// 定义函数类型。
type FormatFunc func(s string, x, y int) string 

func format(fn FormatFunc, s string, x, y int) string {
    return fn(s, x, y)
}

func main() {
    s1 := test(func() int { return 100 }) // 直接将匿名函数当参数。

    s2 := format(func(s string, x, y int) string {
        return fmt.Sprintf(s, x, y)
    }, "%d, %d", 10, 20)

    println(s1, s2)
}
```



> 偶尔遇到没有函数体的函数声明，这表示该函数不是以Go实现的。这样的声明定义了函数标识符。
>
> ```go
> func Sin(x float64) float //implemented in assembly language
> ```



### 延迟调用 defer

- 关键字 defer 用于注册延迟调用。
-    这些调用直到 return 前才被执行。因此，可以用来做资源清理。
- ​    多个defer语句，按先进后出的方式执行。
- ​    defer语句中的变量，在defer声明时就决定了。

defer用途：

1. 关闭文件句柄
2. 锁资源释放
3. 数据库连接释放

go 语言的defer功能强大，对于资源管理非常方便，defer 是先进后出。后面的语句会依赖前面的资源，因此如果先前面的资源先释放了，后面的语句就没法执行了。

```go
func main() {
    var whatever [5]struct{}

    for i := range whatever {
        defer fmt.Println(i)  // 4 3 2 1 0
    }
}
// 闭包
func main() {
    var whatever [5]struct{}
    for i := range whatever {
        defer func() { 
            fmt.Println(i)   // 4 4 4 4 4
        }()   
    }
    // Each time a "defer" statement executes, the function value and parameters to the call are evaluated as usualand saved anew but the actual function is not invoked.
    // 函数正常执行,由于闭包用到的变量 i 在执行的时候已经变成4,所以输出全都是4.
}
```

defer f.Close

```go
type Test struct {
    name string
}

func (t *Test) Close() {
    fmt.Println(t.name, " closed")
}
func Close(t Test) {
    t.Close()
}
func main() {
    ts := []Test{{"a"}, {"b"}, {"c"}}
    for _, t := range ts {
        defer Close(t)
    }
}
```

defer后面的语句在执行的时候，函数调用的参数会被保存起来，但是不执行。也就是复制了一份。但是并没有说struct这里的this指针如何处理。

多个 defer 注册，按 FILO 次序执行 ( 先进后出 )。哪怕函数或某个延迟调用发生错误，这些调用依旧会被执行。

延迟调用参数在注册时求值或复制，可用指针或闭包 "延迟" 读取。

注意：滥用 defer 可能会导致性能问题，尤其是在一个 "大循环" 里。



### 异常处理

Golang 没有结构化异常，抛出一个panic的异常，然后在defer中通过recover捕获这个异常，然后正常处理。

`panic`

- 内置函数
- 假如函数F中书写了panic语句，会终止其后要执行的代码，在panic所在函数F内如果存在要执行的defer函数列表，按照defer的逆序执行
- 返回函数F的调用者G，在G中，调用函数F语句之后的代码不会执行，假如函数G中存在要执行的defer函数列表，按照defer的逆序执行
- 直到goroutine整个退出，并报告错误

`recover`

- 内置函数
-  用来控制一个goroutine的panicking行为，捕获panic，从而影响应用的行为
- 一般的调用建议：
- a). 在defer函数中，通过recever来终止一个goroutine的panicking过程，从而恢复正常代码的执行
- b). 可以获取通过panic传递的error



## 接口

接口（interface）定义了一个对象的行为规范，只定义规范不实现，由具体的对象来实现规范的细节。

interface是一组method的集合，是duck-type programming的一种体现。接口做的事情就像是定义一个协议（规则）。不关心属性（数据），只关心行为（方法）。

注意：Go语言中接口（interface）是一种类型，一种抽象的类型。

Go语言提倡**面向接口编程**

接口是一个或多个方法签名的集合。**任何类型的方法**集中**只要拥有该接口'对应的全部方法'签名**，就表示它 "实现" 了该接口，**无须**在该类型上**显式声明实现了哪个接口**。称为Structural Typing。

接口只有方法声明，没有实现，没有数据字段。接口可以匿名嵌入其他接口，或嵌入到结构中。

对象赋值给接口时，会发生拷贝，而接口内部存储的是指向这个复制品的指针，既无法修改复制品的状态，也无法获取指针。只有当接口存储的类型和对象都为nil时，接口才等于nil。

接口调用不会做receiver的自动转换。接口同样支持匿名字段方法。接口也可实现类似OOP中的多态。

 空接口可以作为任何类型数据的容器。一个类型可实现多个接口。

接口命名习惯以 er 结尾。

```go
type 接口类型名 interface{
    方法名1( 参数列表1 ) 返回值列表1
    方法名2( 参数列表2 ) 返回值列表2
    …
}

type writer interface{
    Write([]byte) error
}
```

- 接口名：使用type将接口定义为自定义的类型名。Go语言的接口在命名时，一般会在单词后面添加er，如有写操作的接口叫Writer，有字符串功能的接口叫Stringer等。接口名最好要能突出该接口的类型含义。
- 方法名：当 方法名 首字母是大写 且 这个 接口类型名 首字母也是大写时，这个方法可以被接口所在的包（package）之外的代码访问。
- 参数列表、返回值列表：参数列表和返回值列表中的参数变量名可以省略



不需要显式声明 implements，这就是 Go 的**隐式接口实现（Implicit Interface Implementation）**：

一个对象只要**全部实现了接口中的方法**，那么就实现了这个接口。

```go
type Sayer interface {
    say()
}
type dog struct {}

// dog实现了Sayer接口
func (d dog) say() {
    fmt.Println("汪汪汪")
}
```



## Package名

| **维度**       | **文件夹路径（Directory Path）**                             | **package 名称（Package Name）**                             |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **对应比喻**   | **物理门牌号 / 办公区域**                                    | **部门名称**                                                 |
| **写在哪里**   | 体现在硬盘目录和 `import "my-app/internal/order"` 里         | 写在每个 `.go` 文件的第一行（如 `package order`）            |
| **核心作用 1** | **定位代码**：告诉编译器去硬盘哪个位置找代码                 | **合并文件**：同一个文件夹下的所有 `.go` 文件，必须声明同一个 `package` 名，它们在编译时会被合并成一个整体 |
| **核心作用 2** | **门禁权限（`internal`）**：决定谁有资格 `import` 这个文件夹 | **调用前缀（命名空间）**：别人在代码里调用时，前面加的那个前缀（如 `order.Create()`） |
| **可见性控制** | 靠 `internal` 文件夹名控制**跨文件夹**的隔离                 | 靠代码里函数/变量的**首字母大小写**控制**本包内外**的可见性  |

 Go 里，`package`（包）是代码组织和编译的**最小基本单位**，它主要有三个作用：

1. **把多个 `.go` 文件“粘”成一个整体**

在 Go 中，**一个文件夹 = 一个包**。 假设你的 `order/` 文件夹里有三个文件：

- `create.go`（第一行写 `package order`）
- `cancel.go`（第一行写 `package order`）
- `helper.go`（第一行写 `package order`）

因为它们声明了相同的 `package order`，编译器在编译时会把这三个文件**拼成一个文件**来看待：

- `create.go` 里可以**直接调用** `helper.go` 里的**小写字母开头**的私有函数 `calcPrice()`，不需要写 `import`，也不需要加任何前缀。

  > 编译前，相当于把这三个文件的文本首尾拼接在了一起。可以 跨文件共享私有逻辑。

- **注意**：同一个文件夹下，绝对不能出现两个不同的 `package` 名（测试文件 `_test.go` 除外），否则直接编译报错。

**2. 提供调用时的“命名空间前缀”**

当外部（比如 `cmd/main.go`）导入了这个目录后，调用里面的公开方法时，默认使用的前缀就是文件里写的 `package` 名，**而不是文件夹名**（虽然行业规范强烈建议两者保持一致）。

```go
func main() {
    order.CreateOrder() // 代码里调用写的是【package 名称】
}
```

-  `import` 找的是**路径**，调用时用的是文件里写的 **`package` 名**。

**3. 划定“首字母大小写”的生效边界**

Go 没有 `public` 和 `private` 关键字，全靠首字母大小写：

- **首字母小写（如 `userId`、`checkStock()`）**：**包内私有**。只要在同一个 `package`（即同一个文件夹）下的任何 `.go` 文件都能互相访问；但一旦出了这个文件夹，哪怕是父子文件夹（比如 `order/` 和 `order/sub/`），也完全访问不到。
- **首字母大写（如 `UserId`、`CheckStock()`）**：**包外公开**。其他 `package` 只要 `import` 了这个文件夹（且没被 `internal` 门禁拦住），就能访问。







## context

`context` 是 Go 标准库中的一个包，用于在多个函数、goroutine 和服务之间传递**取消信号、超时时间以及请求级别的数据**。

- 不是 Go 的语法关键字，而是 Go 后端开发中重要的一种机制，尤其是在 HTTP 请求、数据库操作、微服务和并发编程中
- 把 context 理解为一个**任务生命周期管理工具**。 context 主要决定了任务**什么时候应该停止、最多能执行多久，以及携带哪些请求级别的信息**。

同一个请求的 context 可以沿着后端调用链不断向下传递。如果用户突然关闭网页，或者请求已经超时，后端就没有必要继续执行相关查询。`context` 可以将取消信号传递给下游操作，让支持 context 的**操作及时停止**，避免浪费服务器资源。

Go 中的 `context.Context` 本质上是一个接口：

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool) // 获取任务的截止时间
    Done() <-chan struct{}  // 返回一个 channel，任务被取消时关闭
    Err() error   // 获取任务被取消的原因
    Value(key any) any  // 获取上下文中存储的数据
}
```

创建context：

- `ctx := context.Background()`  ：创建一个空的根 context，没有超时时间、不会被取消，也不携带数据。  通常用于 `main()`、初始化操作以及独立任务。

- `context.WithCancel`：手动取消任务。

  ```go
  // ctx：新创建的子 context   // cancel：用于取消该 context 的函数
  ctx, cancel := context.WithCancel(context.Background())
  defer cancel()  // 关闭 ctx.Done() 对应的 channel，并将取消信号传递给它的子 context
  ```

- `context.WithTimeout()`：限制任务的最长执行时间

  ```go
  ctx, cancel := context.WithTimeout(
      context.Background(),
      3*time.Second,  // 从现在开始，最多执行多久
  )  // 这个 context 最多有效 3 秒，之后自动取消。
  defer cancel() // 及时释放 context 关联的资源，即使任务提前完成也应该调用
  ```

  - 如果数据库查询超过 3 秒，支持 context 取消的数据库驱动就可以中止相关操作。

- `context.WithDeadline`：与 `WithTimeout()` 类似，但指定的是绝对时间。

  ```go
  ctx, cancel := context.WithDeadline(
      context.Background(),
      time.Now().Add(3*time.Second),
  )  // 最晚执行到什么时间
  defer cancel()
  ```

- `context.WithValue`：在调用链中传递请求级别的数据，例如 Request ID

  ```go
  type contextKey string
  
  ctx := context.WithValue(
      context.Background(),
      contextKey("requestID"),
      "req-123",
  )
  
  id := ctx.Value(contextKey("requestID"))
  fmt.Println(id)
  ```

**context 控制 goroutine：**

- **context 不会强制杀死 goroutine。** 它只是发送取消信号，需要 goroutine 自己监听并退出

```go
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():  // 当 context 被取消或者超时时，该分支就可以执行
            fmt.Println("任务结束:", ctx.Err())
            return

        case <-time.After(time.Second):
            fmt.Println("正在执行任务")
        }
    }
}

func main() {
    ctx, cancel := context.WithTimeout(
        context.Background(),
        3*time.Second,
    )  // 3s后任务超时取消
    defer cancel()

    worker(ctx)
}
```

**context 的父子关系**

- 取消信号从父 context 向子 context 传播，不会反向传播
- 父 context 被取消，所有子 context 都会被取消。
- 但子 context 被取消，不会影响父 context 和其他子 context。

```go
parent, cancel := context.WithCancel(
    context.Background(),
)

child1, cancel1 := context.WithTimeout(parent, time.Second)
child2, cancel2 := context.WithCancel(parent)

defer cancel1()
defer cancel2()

cancel()
```

### 后端应用

例如典型的 Handler → Service → Repository 三层架构。

**Handler 层：获取 HTTP 请求的 context**

```go
func (h Handler) GetUser(c *gin.Context) {
    ctx := c.Request.Context()

    user, err := h.service.GetUser(ctx, 1)
    // 处理返回结果
}
```

**Service 层：继续传递 context**

```go
func (s *Service) GetUser(
    ctx context.Context,
    id int64,
) (User, error) {
    return s.repo.ByID(ctx, id)
}
```

**Repository 层：将 context 交给数据库**

```go
func (r *Repository) ByID(
    ctx context.Context,
    id int64,
) (User, error) {
    var u User

    err := r.db.QueryRowContext(
        ctx,
        "SELECT id, name FROM users WHERE id=$1",
        id,
    ).Scan(&u.ID, &u.Name)

    return u, err
}
```

这样，当客户端断开连接或者请求 context 被取消时，取消信号就可以一直传递到数据库操作。

- 将 `ctx context.Context` 作为函数的第一个参数。
- 不要随意在调用链中重新创建 `context.Background()`，否则会切断原有的取消信号。
- 创建带有 `cancel` 函数的 context 后，确保调用 `cancel()`。





## channel

Channel（通道）是 Go 语言内置的一种数据类型，用于在不同 goroutine 之间进行**数据传递、通信和同步**。

Go 的并发编程主要依赖两个机制：

- **Goroutine**：负责并发执行任务。
- **Channel**：负责 goroutine 之间的通信与协调。

> 不要通过共享内存来通信，而要通过通信来共享内存

把 Channel 理解为一个支持并发安全操作的数据传输管道：

- `ch <- 10` 发送者将数据放入 channel，
- `v:= <-ch` 接收者从 channel 中获取数据

```GO
// 
var ch chan int
//  使用 make() 初始化
ch := make(chan int)

ch1 := make(chan int)
ch2 := make(chan string)
ch3 := make(chan bool)
ch4 := make(chan User)
ch5 := make(chan struct{})
```

- `chan`：Go 的通道类型关键字。
- `int`：通道中允许传递的数据类型。
- `ch`：通道变量名

```go
// 发送数据
ch <- 10
// 接收数据
value := <-ch
// 可以只接收而不保存
<-ch
```

- 不需要使用 `time.Sleep()` 等待子 goroutine，因为 Channel 本身就具有同步能力。

```go
// 关闭 Channel: 发送方不会再向该 Channel 发送新的数据
close(ch)
```



**无缓冲 Channel（Unbuffered Channel）**

```
ch := make(chan int)
```

无缓冲 Channel 的容量为 0，不能暂存数据。

**发送者和接收者必须配对，才能完成数据传输。**

```go
func main() {
    ch := make(chan int)

    go func() {
        ch <- 10 
    }()

    fmt.Println(<-ch)
}
```

- 如果没开启go，会阻塞在当前 main 的 goroutine。

**有缓冲 Channel（Buffered Channel）**

```go
// Channel 最多可以暂存 3 个整数
ch := make(chan int, 3)

ch <- 10
ch <- 20
ch <- 30

len(ch) // 当前缓冲区中的数据数量
cap(ch) // 缓冲区的总容量

fmt.Println(<-ch) // 10
fmt.Println(<-ch) // 20
fmt.Println(<-ch) // 30
```

只要缓冲区没有满，发送操作就不需要等待接收者。

Channel 遵循 FIFO（First In First Out，先进先出）的顺序。

**单向 Channel**

- `chan<- int`	只发送通道
- `<-chan int`	只接收通道

核心作用是**限制操作权限，明确函数职责，在编译阶段防止错误操作**。

```GO
func producer(ch chan<- int) {
    ch <- 100
}

func consumer(ch <-chan int) {
    value := <-ch
    fmt.Println(value)
}

func main() {
    ch := make(chan int)

    go producer(ch)
    consumer(ch)
}
```

- ch 并没有改变。如果 `producer`尝试 接收ch，会报错。

| 类型         | 发送   | 接收   | close  |
| ------------ | ------ | ------ | ------ |
| `chan int`   | 可以   | 可以   | 可以   |
| `chan<- int` | 可以   | 不可以 | 可以   |
| `<-chan int` | 不可以 | 可以   | 不可以 |

**close() 关闭通道**

```go
ch := make(chan int, 2)
ch <- 10
ch <- 20

// for range 遍历 Channel
for value := range ch {
    fmt.Println(value)
}

close(ch)

// 判断 Channel 是否关闭
// value：接收到的数据  // ok：是否成功接收到一个实际发送的值
value, ok := <-ch
if !ok {
    fmt.Println("Channel 已关闭且数据已读完")
}
```

- 关闭 Channel 后，仍然可以读取缓冲区中剩余的数据
- 当 Channel 已经关闭且数据全部读取完毕时，接收操作会立即返回对应类型的零值。

- `range` 会不断接收 Channel 中的数据，直到 Channel 被关闭且数据全部读取完毕。

  如果 Channel 没有关闭，且没有新数据，`range` 就会一直等待

- 通常由发送方负责关闭 Channel，而不是接收方
- 关闭 Channel 可以同时唤醒所有等待从该 Channel 接收数据的 goroutine.

**阻塞（Blocking）**：当前操作暂时无法完成，**当前 goroutine 必须等待**，不能继续执行下一行代码。

- **Channel 阻塞的是 执行该行代码的 goroutine，而不是整个程序**，也通常不会阻塞底层操作系统线程。
- **谁执行了无法立即完成的 Channel 操作，谁就会被阻塞**
- 正常的 Channel 阻塞不会持续占用 CPU，因为 goroutine 被挂起了，而不是不停地循环检查有没有数据

> 阻塞是 goroutine 的一种执行状态，Channel 只是触发阻塞的原因。
>
> 哪个 goroutine 执行了无法完成的操作，哪个 goroutine 就会被挂起，直到该操作能够继续。

| Channel 状态                     | 发送 `ch <- v` | 接收 `<-ch`        |
| -------------------------------- | -------------- | ------------------ |
| 无缓冲，没有对应的接收者或发送者 | 阻塞           | 阻塞               |
| 有缓冲，**缓冲区为空**           | 成功           | **无发送者时阻塞** |
| 有缓冲，缓冲区未满且有数据       | 成功           | 成功               |
| 有缓冲，缓冲区已满               | 阻塞           | 成功               |
| 已关闭，有剩余数据               | panic          | 成功               |
| 已关闭，没有剩余数据             | panic          | 立即返回零值       |
| `nil` Channel                    | 永久阻塞       | 永久阻塞           |

```go
func worker(ctx context.Context, jobs <-chan int) {
    for {
        select {
        case <-ctx.Done():
            return

        case job, ok := <-jobs:
            if !ok {
                return
            }

            fmt.Println("处理任务:", job)
        }
    }
}
```

这个 Worker 在等待任务时，可以同时监听 context 的取消信号。

即使 `jobs` 中一直没有数据，只要 context 被取消，Worker 就可以退出，避免 goroutine 永久阻塞



**Backpressure（背压机制）：**能够限制队列大小，避免任务无限堆积。



### 后端应用

Worker Pool（工作池）是 Channel 在高并发后端开发中的典型应用

假设服务器有大量任务，但不希望为每一个任务都创建新的 goroutine，而是固定创建 3 个 Worker 来处理任务。

- 多个 Worker 从同一个 Channel 中竞争接收任务，每个任务由其中一个 Worker 处理

```go
func worker(id int, jobs <-chan int, wg *sync.WaitGroup) {
    defer wg.Done()

    for job := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, job)
    }
}

func main() {
    jobs := make(chan int, 10)
    var wg sync.WaitGroup

    // 创建 3 个 Worker
    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go worker(i, jobs, &wg)  // 启动并发 Worker
    }
    // 发送 5 个任务
    for i := 1; i <= 5; i++ {
        jobs <- i
    }
	// 通知 Worker 不再有新任务
    close(jobs)
    // 等待所有 Worker 完成
    wg.Wait()
}
```

- 这种模式可以用于秒杀订单异步处理、邮件发送、日志处理、批量数据处理以及并发数量控制
- Channel 是进程内的内存通道，不具备消息持久化和跨服务通信能力，不能直接替代 Kafka、RabbitMQ 等消息队列

|          | Channel            | Mutex                  |
| -------- | ------------------ | ---------------------- |
| 来源     | Go 内置类型        | `sync` 标准库          |
| 核心用途 | 通信与同步         | 保护共享资源           |
| 工作方式 | 发送和接收数据     | 加锁和解锁             |
| 典型场景 | 任务分发、取消通知 | 共享变量、Map 并发读写 |
| 常用操作 | `<-`、`close()`    | `Lock()`、`Unlock()`   |







## goroutine

Goroutine（协程）是由 Go Runtime 管理的**轻量级并发执行单元**。

Goroutine 可以让函数与其他任务并发执行，不需要等待该函数执行结束。

只需要在**函数调用前**添加 `go` 关键字。

- `go` 关键字后面必须是函数或方法调用

```go
func task() {
    fmt.Println("执行任务")
}
//
go task()

// 使用匿名函数创建 Goroutine
go func() {
    fmt.Println("执行任务")
}()
```

注意：**main 本身就是一个 Goroutine**

Go 程序启动时，Runtime 会创建 main goroutine 来执行 `main()` 函数。

> 普通函数调用不会创建新的 Goroutine，只有使用 `go` 关键字才会显式启动新的 Goroutine。

-  **main goroutine 执行结束后，整个 Go 程序就会退出，不会自动等待其他 Goroutine 执行完成。**

Goroutine 并不是操作系统线程，而是 Go Runtime 在操作系统线程之上管理的轻量级执行单元。

| 特性       | 进程 Process | 线程 Thread    | Goroutine     |
| ---------- | ------------ | -------------- | ------------- |
| 管理者     | 操作系统     | 操作系统       | Go Runtime    |
| 内存空间   | 通常独立     | 共享进程内存   | 共享进程内存  |
| 创建成本   | 高           | 较高           | 低            |
| 切换成本   | 高           | 较高           | 通常较低      |
| 初始栈空间 | 不直接比较   | 通常 MB 级预留 | 通常约 2 KB   |
| 调度方式   | OS 调度      | OS 调度        | **Go 调度器** |

- 使用 `go` 关键字保证的是启动并发任务，并不保证任务一定并行执行。

```go
// 控制能够同时执行 Go 用户代码的最大 CPU 并行度
runtime.GOMAXPROCS(1)  // 设置为 1，多个 Goroutine 仍然可以并发执行，只是同一时刻最多有一个在执行 Go 用户代码
```

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Runnable: go func()

    state "Runnable（可运行）" as Runnable
    state "Running（运行中）" as Running
    state "Waiting（阻塞等待）" as Waiting
    state "Dead（执行结束）" as Dead

    Runnable --> Running: 调度器分配执行机会
    Running --> Runnable: 抢占或主动让出
    Running --> Waiting: Channel / IO / Sleep / Lock
    Waiting --> Runnable: 等待条件满足，唤醒
    Running --> Dead: 函数执行结束
    Dead --> [*]

```

- 如果 Channel 中没有数据且没有发送者，这个 Goroutine 就会进入 Waiting 状态。
- 当其他 Goroutine 发送数据时，它会被唤醒，重新进入 Runnable 状态，等待调度器安排执行。

**GMP (Goroutine Machine Processor)** 是 Go Runtime 调度 Goroutine 的核心模型

**Goroutine 什么时候结束**

1. 函数自然执行完毕
2. 执行 return
3. 收到取消信号后主动退出

- **阻塞不等于结束。** 一个 Goroutine 即使永久阻塞，也依然存在，并占用一定的内存资源

```mermaid
flowchart TD
    A["go worker()"] --> B["Goroutine 开始执行"]
    B --> C{"入口函数是否返回？"}
    C -->|是| D["执行剩余的 defer"]
    D --> E["Goroutine 结束"]
    C -->|否| F{"当前操作是否阻塞？"}
    F -->|否| G["继续执行代码"]
    F -->|是| H["Waiting：挂起等待"]
    H -->|条件满足| I["Runnable：等待调度"]
    I --> G
    G --> C

```

**如何知道其他 Goroutine 已经完成任务：**

> Go 没有提供类似 `goroutine.isFinished()` 的 API，也不能直接通过 `go` 关键字获取 Goroutine 对象。
>
> 因此，需要通过同步机制主动通知。

1. `sync.WaitGroup` ：适合等待一个或多个并发任务完成。

> `WaitGroup` 的本质是一个并发安全的计数器，而不是直接监控 Goroutine 的生命周期

```go
func main() {
    var wg sync.WaitGroup

    wg.Add(2)  // 将等待计数器增加 2

    go func() {
        defer wg.Done()  // 将计数器减 1
        fmt.Println("任务 A")
    }()

    go func() {
        defer wg.Done()
        fmt.Println("任务 B")
    }()

    wg.Wait()  // 阻塞当前 Goroutine，直到计数器归零

    fmt.Println("所有任务完成")
}
```

- wg.Wait() 这里阻塞的 是 main goroutine。

2. **使用 Channel 发送完成信号：**   除了等待任务完成，还需要获取任务的结果。

> 用 `chan struct{}`，因为不需要传递具体数据，只需要通知任务已经完成

```go
func main() {
    done := make(chan struct{})

    go func() {
        defer close(done)

        fmt.Println("执行任务")
        time.Sleep(2 * time.Second)
    }()

    <-done

    fmt.Println("任务已完成")
}
```

- 这里 main goroutine 会等待计算结果

**Goroutine 如何返回结果：**

> `go` 语句不是表达式，不能直接获取函数返回值

一般**通过 Channel 传递**结果：

```go
func calculate() int {
    return 100
}

func main() {
    resultCh := make(chan int)

    go func() {
        resultCh <- calculate()
    }()

    result := <-resultCh
    fmt.Println(result)
}
```

如果需要同时返回结果和错误，可以**定义结构体**：

```go
type Result struct {
    Data string
    Err  error
}

ch := make(chan Result)
```

**如何停止 Goroutine**

Go 没有提供直接从外部强制终止某个 Goroutine 的方法。

通常使用  `context` 发送取消信号，让 Goroutine 主动退出。

```go
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("停止任务")
            return

        case <-time.After(time.Second):
            fmt.Println("执行任务")
        }
    }
}

func main() {
    ctx, cancel := context.WithCancel(
        context.Background(),
    )
    defer cancel()

    var wg sync.WaitGroup
    wg.Add(1)

    go func() {
        defer wg.Done()
        worker(ctx)
    }()

    time.Sleep(3 * time.Second)

    cancel()  
    // main 调用 cancel() -> ctx.Done() Channel 被关闭 -> worker 收到取消信号
    wg.Wait()
}
```

**Goroutine 的并发安全**

多个 Goroutine 共享同一个进程的内存空间，因此可能同时修改同一个变量。 存在 **Data Race（数据竞争）**

1. 使用 `sync.Mutex`

```go
var mu sync.Mutex
var count int

func increment() {
    mu.Lock()
    defer mu.Unlock()

    count++
}
```

2. 针对简单计数使用原子操作

```go
var count atomic.Int64

count.Add(1)
```



| 错误                       | 后果             | 解决方法                 |
| -------------------------- | ---------------- | ------------------------ |
| main 提前结束              | 其他任务未完成   | WaitGroup                |
| Channel 永久阻塞           | Goroutine 泄漏   | Context、Select          |
| 并发修改共享变量           | 数据竞争         | Mutex、Atomic            |
| 无限创建 Goroutine         | 内存及资源耗尽   | Worker Pool              |
| 多个任务互相等待           | 死锁             | 合理设计同步机制         |
| 不处理任务取消             | 无效任务持续执行 | Context                  |
| Goroutine 中未恢复的 panic | 整个程序可能崩溃 | 合理的错误处理与 recover |

- Goroutine 虽然轻量，但并不是没有成本。在高并发服务中仍然需要控制并发数量、任务生命周期以及资源使用。





## Mutex / Atomic







## WaitGroup







## `fmt`标准库

`fmt` 是 Go 语言标准库中用于**格式化输入和输出（Formatted I/O）**的包，名称来自 format（格式化）。

它类似于 C 语言中的 `printf()` 和 `scanf()`，但还提供了字符串构建、错误构建、向文件写入、向 HTTP 响应体写入等功能。

- fmt.Print()
  直接输出内容，不自动换行
- fmt.Println()
  在参数之间添加空格，并在末尾自动换行
- fmt.Printf()
  按照指定的格式输出数据，不自动换行

| 占位符 | 含义                   | 示例输出                        |
| ------ | ---------------------- | ------------------------------- |
| `%v`   | 默认格式的值           | Hello                           |
| `%+v`  | 输出结构体时包含字段名 | `{Name:Tom Age:25}`             |
| `%#v`  | Go 语法形式的值        | `main.User{Name:"Tom", Age:25}` |
| `%T`   | 数据类型               | string                          |
| `%%`   | 百分号本身             | %                               |

| 占位符 | 含义         | 示例         |
| ------ | ------------ | ------------ |
| `%d`   | 十进制整数   | 100          |
| `%b`   | 二进制整数   | 1100100      |
| `%o`   | 八进制整数   | 144          |
| `%x`   | 小写十六进制 | 64           |
| `%X`   | 大写十六进制 | FF           |
| `%f`   | 浮点数       | 3.141593     |
| `%.2f` | 保留两位小数 | 3.14         |
| `%e`   | 科学计数法   | 3.141593e+00 |

| 占位符 | 含义                     |
| ------ | ------------------------ |
| `%s`   | 字符串                   |
| `%q`   | 带引号及必要转义的字符串 |
| `%c`   | Unicode 字符             |
| `%t`   | 布尔值                   |
| `%p`   | 指针地址                 |

| 格式    | 含义                       |
| ------- | -------------------------- |
| `%10s`  | 最小宽度为 10，右对齐      |
| `%-10s` | 最小宽度为 10，左对齐      |
| `%05d`  | 最小宽度为 5，不足补零     |
| `%.2f`  | 保留两位小数               |
| `%8.2f` | 最小宽度为 8，保留两位小数 |
| `%+d`   | 显示正负号                 |

`Sprint` 系列函数不会直接输出，而是**将格式化结果作为 string 返回**。

- 控制台不会自动输出任何内容

`Fprint` 系列可以**将格式化数据写入任意实现了** `io.Writer` **接口的对象**

> `fmt.Fprintf()` 不需要知道目标是文件、网络还是内存，只需要知道目标实现了 `Write()` 方法

```go
file, err := os.Create("output.txt")
if err != nil {
    return err
}
defer file.Close()
// 输出到 文件
_, err = fmt.Fprintf(file, "Hello %s\n", "Go")
if err != nil {
    return err
}
```

`fmt.Errorf()` 用于创建带有格式化信息的 error

- **errors.New** 适合固定错误信息
- fmt.Errorf()适合需要动态参数的错误信息



`%w`，用于 Error Wrapping（错误包装）

- `%w` 不只是拼接字符串，它还会保留原始错误之间的关系

```go
err := fmt.Errorf(
    "provider request failed: %w",
    context.DeadlineExceeded,
)

if errors.Is(err, context.DeadlineExceeded) {
    fmt.Println("请求超时")
}
```

| 对比                             | `%v` | `%w` |
| -------------------------------- | ---- | ---- |
| 包含原始错误文本                 | 是   | 是   |
| 保留原始错误关系                 | 否   | 是   |
| 支持沿包装关系使用 `errors.Is()` | 否   | 是   |
| 支持沿包装关系使用 `errors.As()` | 否   | 是   |



| 函数           | 作用                             |
| -------------- | -------------------------------- |
| `fmt.Scan()`   | 从标准输入读取数据               |
| `fmt.Scanln()` | 从标准输入读取数据，遇到换行停止 |
| `fmt.Scanf()`  | 按指定格式读取数据               |
| `fmt.Sscan()`  | 从字符串读取数据                 |
| `fmt.Sscanf()` | 按指定格式解析字符串             |
| `fmt.Fscan()`  | 从指定的 `io.Reader` 读取数据    |
| `fmt.Fscanf()` | 从指定的 Reader 按格式读取       |

```go
var name string
var age int

fmt.Scan(&name, &age)

fmt.Println(name, age)
```

- `Scan()` 需要修改变量的值，所以需要获得变量的地址

不应该把所有日志都通过 `fmt.Println()` 输出。

| 对比         | fmt        | log            | log/slog   |
| ------------ | ---------- | -------------- | ---------- |
| 格式化输出   | 支持       | 支持           | 支持       |
| 自动记录时间 | 否         | 默认支持       | 支持       |
| 日志级别     | 无         | 无原生级别体系 | 支持       |
| 结构化日志   | 无         | 无原生支持     | 支持       |
| JSON 日志    | 无原生支持 | 无原生支持     | 支持       |
| 主要用途     | 通用 I/O   | 简单日志       | 结构化日志 |

```go
log.Printf("model=%s latency=%dms", model, 120)
slog.Info(
    "LLM request completed",
    "model", model,
    "latency_ms", 120,
    "request_id", requestID,
)
```



## **io.Writer**

Go 标准库定义了一个非常重要的接口：

```
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

任何实现了这个方法的对象，都可以作为 `io.Writer` 使用。







## `net/http` 标准库

> **使用后端框架如 Gin、Echo 时，通常不需要直接操作** `w http.ResponseWriter` **和** `r *http.Request`**。**后端框架已经对 HTTP 请求和响应进行了封装，提供了更加方便的 API，让开发者可以专注于业务逻辑。

`w http.ResponseWriter` 和 `r *http.Request` 是 HTTP 请求处理函数（HTTP Handler）的两个标准参数。

```go
func handler(w http.ResponseWriter, r *http.Request) {
    // 处理 HTTP 请求
}
// 没有return
// HTTP Handler 不通过 return 返回 HTTP 响应，而是通过 w 写入 HTTP 响应
```

- `r`**（Request）：客户端发给服务器的请求，用来读取数据。**
- `w`**（ResponseWriter）：服务器返回给客户端的响应，用来写入数据。**
- w，r 由 是  `net/http` HTTP Server 提供。

`http.Request` 是一个 **struct（结构体）**，用于封装 HTTP 请求的信息。`*http.Request` 则是指向这个结构体的指针。

> 使用指针可以避免在传递参数时复制整个结构体，同时允许通过指针访问和修改原始请求对象。

```go
type Request struct {
    Method string
    URL    *url.URL
    Header Header
    Body   io.ReadCloser
    // 其他字段省略
}
```

- `r` 就是客户端发送过来的请求信息的载体

| 代码            | 作用                       |
| --------------- | -------------------------- |
| `r.Method`      | 获取请求方法，如 GET、POST |
| `r.URL.Path`    | 获取请求路径               |
| `r.URL.Query()` | 获取 URL 查询参数          |
| `r.Header`      | 获取请求头                 |
| `r.Body`        | 读取请求体                 |
| `r.Context()`   | 获取请求上下文             |
| `r.RemoteAddr`  | 获取直接连接对端的地址     |

`http.ResponseWriter` 是一个 **interface（接口）**

>  Handler 不需要知道服务器底层是如何发送 HTTP 响应的。至于底层如何实现，由 `net/http` 负责。

```go
type ResponseWriter interface {
    Header() Header
    Write([]byte) (int, error)
    WriteHeader(statusCode int)
}
```

定义了三个方法。
① Header()：设置响应头

```
w.Header().Set("Content-Type", "application/json")
```

- 告诉客户端服务器返回的是 JSON 数据

② WriteHeader()：设置 HTTP 状态码

```go
w.WriteHeader(http.StatusCreated) // 表示资源创建成功，即 HTTP 201
```

| 常量                             | 状态码 | 含义           |
| -------------------------------- | ------ | -------------- |
| `http.StatusOK`                  | 200    | 请求成功       |
| `http.StatusCreated`             | 201    | 创建成功       |
| `http.StatusBadRequest`          | 400    | 请求参数错误   |
| `http.StatusUnauthorized`        | 401    | 未认证         |
| `http.StatusNotFound`            | 404    | 资源不存在     |
| `http.StatusInternalServerError` | 500    | 服务器内部错误 |

③ Write()：写入响应体

```
w.Write([]byte("Hello World"))
```

-  如果没有显式调用 `WriteHeader()`，第一次调用 `Write()` 时会默认发送 HTTP 200

```go
// 先设置响应头，再设置状态码，最后写入响应体
w.Header().Set("Content-Type", "application/json")
w.WriteHeader(http.StatusCreated)
w.Write([]byte(`{"message":"success"}`))
```

当客户端访问： `http://localhost:8080/hello`

Go HTTP Server 内部会执行以下流程：

1. 客户端发送 HTTP 请求
2. HTTP Server 接收并解析请求
3. 构建 `*http.Request` 对象
4. 提供实现了 `http.ResponseWriter` 接口的对象
5. 根据 URL 匹配对应的 Handler
6. 调用 `helloHandler(w, r)`
7. 将 HTTP 响应返回客户端

所以我们只需要定义 Handler，不需要自己创建这两个参数。

```go
import (
    "fmt"
    "net/http"
)
func helloHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello World")
}
func main() {
    http.HandleFunc("/hello", helloHandler)
    http.ListenAndServe(":8080", nil)
}
```



| 操作           | 原生 net/http                          | Gin                      |
| -------------- | -------------------------------------- | ------------------------ |
| 获取请求方法   | `r.Method`                             | `c.Request.Method`       |
| 获取请求路径   | `r.URL.Path`                           | `c.Request.URL.Path`     |
| 获取查询参数   | `r.URL.Query().Get("id")`              | `c.Query("id")`          |
| 获取路径参数   | `r.PathValue("id")`                    | `c.Param("id")`          |
| 获取请求头     | `r.Header.Get("Token")`                | `c.GetHeader("Token")`   |
| 解析 JSON      | `json.NewDecoder(r.Body).Decode(&req)` | `c.ShouldBindJSON(&req)` |
| 设置响应头     | `w.Header().Set(k, v)`                 | `c.Header(k, v)`         |
| 设置状态码     | `w.WriteHeader(200)`                   | `c.Status(200)`          |
| 返回 JSON      | `json.NewEncoder(w).Encode(data)`      | `c.JSON(200, data)`      |
| 返回字符串     | `w.Write([]byte("OK"))`                | `c.String(200, "OK")`    |
| 获取请求上下文 | `r.Context()`                          | `c.Request.Context()`    |



**http.ErrAbortHandler** 是 Go 标准库 `net/http` 中预定义的一个特殊错误值。

```
panic(http.ErrAbortHandler)
```

作用是：**立即中止当前 HTTP Handler 的执行，并通知 Go HTTP Server 异常终止当前响应，同时不打印常规的 panic 堆栈日志。**

| 行为                             | 普通 panic | panic(http.ErrAbortHandler) |
| -------------------------------- | ---------- | --------------------------- |
| 停止当前 Handler                 | 是         | 是                          |
| 执行 defer                       | 是         | 是                          |
| HTTP/1.x 关闭连接                | 是         | 是                          |
| HTTP/2 重置 Stream               | 是         | 是                          |
| 标准 HTTP Server 打印 panic 堆栈 | 是         | 否                          |
| 整个服务器停止运行               | 否         | 否                          |











## HTTP 请求&响应

**请求头（Request Header）是客户端向服务器发送 HTTP 请求时携带的元数据，用来告诉服务器请求的相关信息，以及客户端希望服务器如何处理这次请求。**

与响应头不同：

- 请求头：客户端告诉服务器相关信息。
- 响应头：服务器告诉客户端相关信息。

```
Request Line · 请求行
POST /v1/chat/completions HTTP/1.1

Request Headers · 请求头
Host: gateway.example.com
Authorization: Bearer sk-example
Content-Type: application/json
Accept: text/event-stream
User-Agent: Python-SDK
Content-Length: 79
空行（分隔请求头和请求体）

Request Body · 请求体
{"model":"demo","messages":[{"role":"user","content":"Hello"}],"stream":true}
```

| 组成部分               | 作用                       |
| ---------------------- | -------------------------- |
| Request Line 请求行    | 请求什么资源、执行什么操作 |
| Request Headers 请求头 | 描述请求的相关信息         |
| Request Body 请求体    | 携带真正的业务数据         |

- 每一个请求头字段负责描述不同维度的信息

| 请求头            | 示例值                     | 作用                     |
| ----------------- | -------------------------- | ------------------------ |
| `Host`            | `api.example.com`          | **目标主机**             |
| `Authorization`   | `Bearer sk-xxx`            | **身份认证凭证**         |
| `Content-Type`    | `application/json`         | **请求体**的**数据格式** |
| `Content-Length`  | `1024`                     | 请求体的字节数           |
| `Accept`          | `application/json`         | 客户端**期望的响应格式** |
| `Accept-Encoding` | `gzip, br`                 | 客户端支持的响应压缩方式 |
| `Accept-Language` | `zh-CN`                    | 客户端偏好的语言         |
| `User-Agent`      | `Mozilla/5.0`              | 客户端信息               |
| `Cookie`          | `session=abc123`           | 携带 Cookie              |
| `Origin`          | `https://example.com`      | 请求来源的源信息         |
| `Referer`         | `https://example.com/page` | 请求的来源页面信息       |
| `X-Request-ID`    | `req-1001`                 | 自定义请求追踪编号       |
| `X-API-Key`       | `sk-example`               | 自定义 API Key 认证字段  |

- `Content-Type`：我发送给你的数据是什么格式。
- `Accept`：我希望你返回给我的数据是什么格式。 (并不保证服务器一定会返回对应格式)

```GO
http.Header{
    "Authorization": {"Bearer sk-example"},
    "Content-Type":  {"application/json"},
    "Accept":        {"application/json"},
    "User-Agent":    {"Python-SDK"},
}
http.Header{
    "Accept": {
        "application/json",
        "text/plain",
    },
}
//
req.Header.Set("Authorization", "Bearer sk-example")
req.Header.Set("Content-Type", "application/json")
req.Header.Set("Accept", "application/json")
//
func handler(w http.ResponseWriter, r *http.Request) {
    token := r.Header.Get("Authorization")
    contentType := r.Header.Get("Content-Type")
    accept := r.Header.Get("Accept")
}
// 获取同一个 Key 的多个值
values := r.Header.Values("Accept")
// 遍历所有请求头
for key, values := range r.Header {
    fmt.Println(key, values)
}
```

| 方法                       | 作用           |
| -------------------------- | -------------- |
| `r.Header.Get(key)`        | 获取第一个值   |
| `r.Header.Values(key)`     | 获取所有值     |
| `r.Header.Set(key, value)` | 覆盖已有值     |
| `r.Header.Add(key, value)` | 追加新值       |
| `r.Header.Del(key)`        | 删除字段       |
| `r.Header.Clone()`         | 复制请求头集合 |



**响应头（Response Header）是服务器返回给客户端的 HTTP 响应中的元数据，用来描述响应内容以及告诉客户端应该如何处理这些内容。**

可以把 HTTP 响应理解成一个快递包裹：

- **状态码（Status Code）**：快递是否成功送达。
- **响应头（Response Header）**：快递外面的标签，描述包裹类型、大小、处理方式。
- **响应体（Response Body）**：包裹里面真正的内容。

```
Status Line · 状态行
HTTP/1.1 200 OK

Response Headers · 响应头
Content-Type: application/json
Content-Length: 19
Cache-Control: no-cache
X-Request-ID: req-1001
空行（分隔响应头和响应体）

Response Body · 响应体
{"message":"Hello"}
```

- 响应体完全相同，但是响应头不同，客户端的处理方式也可能不同。
- 一个 HTTP 响应需要描述多个维度的信息，而每一个响应头字段负责描述其中一种信息。

| 响应头                        | 示例值             | 作用                           |
| ----------------------------- | ------------------ | ------------------------------ |
| `Content-Type`                | `application/json` | 描述**数据格式**               |
| `Content-Length`              | `1024`             | **响应体的字节数**             |
| `Content-Encoding`            | `gzip`             | 描述**数据压缩方式**           |
| `Cache-Control`               | `no-cache`         | 控制缓存行为                   |
| `Set-Cookie`                  | `session=abc123`   | **设置客户端 Cookie**          |
| `Location`                    | `/login`           | 指定**重定向等操作的目标地址** |
| `Access-Control-Allow-Origin` | `*`                | 控制跨域访问                   |
| `Transfer-Encoding`           | `chunked`          | HTTP/1.1 分块传输              |
| `Retry-After`                 | `30`               | 建议客户端**多久后重试**       |
| `X-Request-ID`                | `req-1001`         | 请求追踪标识（自定义头）       |

| Content-Type               | 数据类型       |
| -------------------------- | -------------- |
| `application/json`         | **JSON 数据**  |
| `text/plain`               | 普通文本       |
| `text/html`                | **HTML 网页**  |
| `image/png`                | PNG 图片       |
| `application/pdf`          | PDF 文件       |
| `application/octet-stream` | 通用二进制数据 |
| `text/event-stream`        | **SSE 事件流** |

## `Flush()`

`Flush()` 是 Go 中用于**刷新缓冲区（Buffer），将暂存在缓冲区中的数据尽快向下一层发送**的方法。

> Flush 是计算机 I/O 编程中的通用概念。

在 HTTP 和 SSE 流式传输中，`Flush()` 非常重要，因为调用 `Write()` 写入数据，并不意味着客户端会立即收到数据。

- `Write()`：写入数据。
- `Flush()`：催促已经写入的数据向下一层发送。
- `Close()`：关闭资源或数据流。

`Flush()` 不会关闭连接，也不会删除尚未发送的数据

缓冲区通常会在以下情况下被刷新：

- 缓冲区已满。
- 主动调用 `Flush()`。
- HTTP Handler 正常结束，服务器完成响应。

```
底层 HTTP ResponseWriter 实现
 -> http.ResponseWriter 接口:
    - Header()   Write()  WriteHeader()
 -> http.Flusher 接口:
 	- Flush()
```

**使用 http.ResponseController**

```
controller := http.NewResponseController(w)

w.Write([]byte("Hello"))

err := controller.Flush()

if err != nil {
    // 处理错误
}
```

- 与传统的 `http.Flusher` 相比，它支持返回错误，也可以通过支持 `Unwrap()` 的中间件包装层查找底层 ResponseWriter

 **SSE 特别需要 Flush()**：如果没有主动 Flush，少量数据可能一直留在 HTTP 缓冲区中，直到 Handler 结束才一起发送。







## 标准库 `mime`

`mime.ParseMediaType()` 是 Go 标准库 `mime` 包中的一个函数，用于**解析媒体类型（Media Type），将数据类型和附加参数分离出来**。常用于解析请求头和响应头中的 `Content-Type`

```go
func ParseMediaType(v string) (
    mediatype string,
    params map[string]string,
    err error,
)
```

| 参数或返回值 | 类型                | 含义                 |
| ------------ | ------------------- | -------------------- |
| `v`          | `string`            | 待解析的原始字符串   |
| `mediatype`  | `string`            | 解析后的媒体类型     |
| `params`     | `map[string]string` | 附加参数集合         |
| `err`        | `error`             | 解析过程中产生的错误 |

```go
import (
    "fmt"
    "mime"
)
func main() {
    contentType := "application/json; charset=utf-8"
    mediaType, params, err := mime.ParseMediaType(contentType)
    if err != nil {
        fmt.Println(err)
        return
    }
    fmt.Println(mediaType)   # application/json
    fmt.Println(params)     # map[charset:utf-8]
    fmt.Println(params["charset"])  # utf-8
}
```

| 原始 Content-Type                      | mediaType           | params           |
| -------------------------------------- | ------------------- | ---------------- |
| `application/json`                     | application/json    | 空 Map           |
| `application/json; charset=utf-8`      | application/json    | charset: utf-8   |
| `text/html; charset=UTF-8`             | text/html           | charset: UTF-8   |
| `text/event-stream`                    | text/event-stream   | 空 Map           |
| `text/event-stream; charset=utf-8`     | text/event-stream   | charset: utf-8   |
| `multipart/form-data; boundary=abc123` | multipart/form-data | boundary: abc123 |
| `APPLICATION/JSON`                     | application/json    | 空 Map           |

`mime.ParseMediaType()` 还会自动处理：

- 将媒体类型转换为小写。
- 将参数名称转换为小写。
- 去除不必要的空白字符。
- 解析带引号的参数值。
- 检查媒体类型及参数的语法是否合法。

| 函数                      | 作用                       |
| ------------------------- | -------------------------- |
| `mime.ParseMediaType()`   | 解析媒体类型               |
| `mime.FormatMediaType()`  | 构建媒体类型字符串         |
| `mime.TypeByExtension()`  | 根据文件扩展名获取媒体类型 |
| `mime.ExtensionsByType()` | 根据媒体类型获取文件扩展名 |
| `mime.AddExtensionType()` | 注册扩展名与媒体类型的映射 |

其中 `ParseMediaType()` 和 `FormatMediaType()` 可以理解为一对相反的操作



## SSE

HTTP Cache（HTTP 缓存）是一种减少重复网络请求的机制。对于图片、CSS、JavaScript 等静态资源，缓存通常是有益的。

SSE 的特点是服务器持续生成和发送实时事件。客户端通常希望接收本次请求实时生成的数据，而不是之前缓存的旧响应。 因此通常设置： `Cache-Control: no-cache`

| Cache-Control  | 含义                                       |
| -------------- | ------------------------------------------ |
| `max-age=3600` | 缓存在一定条件下可以直接复用 3600 秒       |
| `no-cache`     | 可以存储，但复用前必须向服务器验证         |
| `no-store`     | 要求缓存不要存储该请求或响应               |
| `private`      | 不允许共享缓存存储响应，私人缓存仍可能存储 |
| `no-transform` | 要求中间代理不要转换响应内容               |
