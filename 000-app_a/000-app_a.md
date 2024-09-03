# 付録A 駆け足で学ぶGoの基礎

## A.1 Hello World
プロジェクトの中心となるファイル(go.md)を作成する     
```golang
go mod init helloworld
```
main.goを作成する
```golang
package main

import "fmt"

func main() {
	fmt.Println("Hello World")
}
```
コンパイル&実行
```golang
go build
./helloworld
```