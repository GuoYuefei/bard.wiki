- [入门](入门)
  + [环境](环境)
  + [编译](编译)
  + [如何放置插件](如何放置插件)
- [如何编写插件](如何编写插件)
  + [插件接口介绍](插件接口介绍)
  + [规范](规范)
  + [示例及工具](示例及工具)
- [如何编写子协议插件](如何编写子协议插件)
  + [子协议的作用](子协议的作用)
  + [规范](规范)
  + [利用AssembleTCSP结构体](利用AssembleTCSP结构体)
- [Windows下如何处理插件问题](windows下如何处理插件问题)

# 入门
## 环境
**环境需求：** 
  1. go的编译环境
  2. 支持go build -buildmode=plugin编译模式的系统。 现在有mac和linux.
当然windows系统有补救方案，可以将编写后的插件放入主程序一起编译。
## 编译
使用以下编译命令编译写好的插件文件
```
go build -buildmode=plugin your plugin file pathname
```
## 如何放置插件
将非子协议的插件放入<code>./client|server/debug/plugins</code>目录下。  
将子协议插件放入<code>./client|server/debug/sub_protocols</code>目录下。  

# 如何编写插件
## 插件接口介绍
```go
// !!!强制规定，所有插件都必须以V作为Symbol Name暴露出来
const (
	PLUGIN_SYMBOL_NAME = "V"
)
type Send = bool
const (
       send = true
       receive = false
)
type IPlugin interface {

	// 表示混淆协议的结束符号
	EndCam() []byte

	// 下面三函数的bool都表示是否是send消息，是执行send消息处理部分，否就执行get消息之后处理部分
	// node 注意 三个函数 在Send为false的情况下都不应该改变[]byte参数的引用，否则将不起作用. send=false此时返回值[]byte应该和传入形参的引用相同 return原实参引用
	// node 注意 当Send为true时返回值的[]byte可以与传入形参的实参的引用不同
	// node 所以 此时我们A函数不提倡使用压缩算法 否则在Receive的时候传入切片将不够用，会出现错误 经过C A函数处理后，长度应该要小于实参cap
	// node 注意 我这边一直强调是引用，而非内容

	// 伪装、混淆， 在socks5协议之前伪装协议头
	// 也就是在socks5之前加一个啥协议什么的 Send==false时无作用
	Camouflage([]byte, Send) ([]byte, int)

	// 加密，
	// socks5握手阶段开始每次socks5连接的io都要经过这个函数。 可以操作传输层之上的所有内容
	AntiSniffing([]byte, Send) ([]byte, int)

	// 此函数废弃，请原封不动返回 或者在优先级设置中屏蔽此函数
	Ornament([]byte, Send) ([]byte, int)

	// 优先级，越是优先越后运行	0是最高优先级
	// 当十六位0001,xxxx,xxxx,xxxx这样格式的，为在socks5协议之前的混淆协议，这时启用Camouflage函数，
	// 当十六位0010,xxxx,xxxx,xxxx格式的，为加密或操作socks协议本身，这个主要防止在建立socks5连接阶段被嗅探,启用AntiSniffing
	// 当十六位0100,xxxx,xxxx,xxxx格式的，为加密或操作传输内容的 启用Ornament函数
	// 每四位表示对应函数的优先级001->最右四位，以此类推
	// 优先级相同时会随机在前在后 这不利于客户端解码 所以请各个插件各自权衡好优先级,也可以配置文件形式给出留给用户设定
	Priority() uint16

	// 判定是是否是同一个插件 在Plugins中用作key以保证同一款插件只被加载一次
	GetID() string

	// 判定插件的Version 如果有多款插件在插件文件夹下面就启用高版本的插件
	// 插件版本形式0.0.0 一般大版本号.小版本号.补丁版本号
	Version() string
}
```
插件暴露出来的变量必须实现以上接口，其中<code> EndCam() []byte</code> 、<code>Camouflage([]byte, Send) ([]byte, int)
 </code>、 <code>AntiSniffing([]byte, Send) ([]byte, int) </code>为功能函数。若不想写逻辑，请通过优先级函数Priority() uint16关闭。其中<code>Ornament([]byte, Send) ([]byte, int)</code>为废弃函数，可以随便实现，最好使用优先级函数将其关闭。  
 <code>Camouflage([]byte, Send) ([]byte, int) </code>这个函数用于实现混淆，只有Send为true时有用. <code> EndCam() []byte</code>此函数返回混淆函数中添加混淆内容的结束符号。如http的post协议常用<code>\r\n\r\n</code>结尾,若混淆为post协议是，EndCam()应该返回<code>\r\n\r\n</code>。  
**其他注意点请观看注释。**
## 规范
插件的SymbolName必须为<code>V</code>。可以参见[bard-plugin-base-server](https://github.com/GuoYuefei/bard-plugin/blob/master/base/server/get_des_cfb_server.go)。  
并且暴露的必须为变量而非其指针，所以接口应该在变量上实现而非变量指针上实现。可以参见[bard-plugin-base](https://github.com/GuoYuefei/bard-plugin/blob/master/base/base.go)。  
## 示例及工具
示例，请移步[bard-plugin](https://github.com/GuoYuefei/bard-plugin/tree/master/base)包下base插件。  
工具，在本人写插件的时候一些实用的函数会抽象到这边[bard-plugin-unil](https://github.com/GuoYuefei/bard-plugin/tree/master/util)