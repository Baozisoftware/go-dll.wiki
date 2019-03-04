# 一. 前提
安装MinGW32(以生成32位DLL),MinGW64(以生成64位DLL).

# 二. Go语言部分
```go
package main

import "C"
import "fmt"

//export Sum
func Sum(arg1, arg2 int32) int32 {
	return arg1 + arg2
}

//export Hello
func Hello() {
	fmt.Println("hello world from go dll!")
}

//export GetStr
func GetStr() string {
	return "Hello 世界!"
}

//export GetBytes
func GetBytes() []byte {
	return []byte(fmt.Sprintf("%s\n%s",GetStr(),"世界、こんにちは！"))
}

func main(){}
```
## 解释:
1.  按照Go语言本身的导出规则编码,并用`//export 函数名` 进行注释以作为静态库的导出函数;
2.  `main`函数仍是必须的,即使它什么都没有;
3.  如有必要,依然可以加入`init`函数.

# 三. 编译静态库
## 环境变量问题
```sh 
set CGO_ENABLED=1
set GOARCH=386
set %mingw%=x:\...\32(64)\bin
set path=%path%;%mingw%
```
以上第一二行是为交叉编译准备,如果不执行,`set CGO_ENABLED=1`,将无法进行交叉编译.

第三四行为配置MinGW的路径,注意**MinGW**的平台应和**GOARCH**的平台**一致**.

编译静态库非常简单,就是在编译普通程序的命令行的基础上添加`-buildmode=c-archive`参数即可,即:

`go build -buildmode=c-archive test.go`

执行完毕后会在当前目录生成`test.a,test.h`文件.

# 四. 用GCC生成DLL文件
## DEF文件的编写
```def
EXPORTS
    Sum
    Hello
    GetStr
    GetBytes
```
### 解释
DEF文件以`EXPORTS`开头,第二行开始每行一个导出函数名称,与Go源文件中带有`//export`注释的导出函数对应.
## 用GCC命令行生成DLL
`gcc test.def test.a -shared -lwinmm -lWs2_32 -o test.dll -Wl,--out-implib,test.lib`

执行完毕后会在当前目录生成`test.dll,test.lib`文件.
# 五. 补充说明
以上一轮操作可以生成32或64位的DLL文件,如果需要生成另一个平台的文件,请重新设置上面的`GOARCH`和`mingw`变量值,并重复第三,四步即可.

**UPX压缩:** Go版的DLL和Go版的可执行文件一样可以使用UPX压缩,压缩率在40%左右.
# make.bat
```bat
@echo off

rd bin /s /q
mkdir bin\32
mkdir bin\64

set fn=test
set gn=test.go
set dn=test.def

set tmp=%path%
::使跨平台编译使用CGO
set CGO_ENABLED=1

::设置32位GCC
set path=%tmp%;c:\mingw\i686\bin
::设置目标平台(32位)
set GOARCH=386
::编译32位静态库
go build -buildmode=c-archive -o bin\32\%fn%.a %gn%
::生成DLL,LIB文件
gcc %dn% bin\32\%fn%.a -shared -lwinmm -lWs2_32 -o bin\32\%fn%.dll -Wl,--out-implib,bin\32\%fn%.lib

::设置64位GCC
set path=%tmp%;c:\mingw\x86_64\bin
::设置目标平台(64位)
set GOARCH=amd64
::编译64位静态库
go build -buildmode=c-archive -o bin\64\%fn%.a %gn%
::生成DLL,LIB文件
gcc %dn% bin\64\%fn%.a -shared -lwinmm -lWs2_32 -o bin\64\%fn%.dll -Wl,--out-implib,bin\64\%fn%.lib
```