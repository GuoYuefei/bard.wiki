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
