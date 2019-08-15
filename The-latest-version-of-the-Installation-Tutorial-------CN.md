- [入门](#入门)
  + [环境](环境)
  + [下载](#下载)
  + [安装](#安装)
- [插件](#插件)
- [配置](#配置)
- [如何运行](#如何运行)
- [License](#license)
- [Preface](#preface)

# 入门
## 环境
**脚本环境需求：** 
  1. go的编译环境（版本1.11以上）
  2. git工具。  
  3. windows应该跑在git bash下。
## 下载
在本项目的发布页面下载最新版本的安装脚本。下载是可以根据需要下载server端或者client端的安装脚本和对应的运行脚本。安装脚本命名以install开头，运行脚本命名以bard开头。其中客户端安装脚本分windows和其他unix-like系统。请windows用户下载带win字样的安装脚本。
## 安装
运行安装脚本  
1. server： 
```shell
# 如果还没有权限运行就加运行权限
chmod +x install-bard-server.bash
./install-bard-server.bash
```
安装脚本会在最后要求你配置配置文件。 配置文件问题请移步配置文件的wiki页面，或者直接根据初始配置文件的注释填写。
2. client:  
客户端分为两种，记住windows的客户端安装shell应该运行在git bash下，或者其他能运行shell的终端下。  
windows:   
```shell
# 如果觉得名字太长，请修改名字后在运行。 因为此时按tab无软用
chmod +x install-bard-client-winx86and86_64.sh
./install-bard-client-winx86and86_64.sh
```
linux and mac:  
```shell
chmod +x install-bard-client.bash
./install-bard-client.bash
```
安装脚本会在最后要求你配置配置文件。 配置文件问题请移步配置文件的wiki页面，或者直接根据初始配置文件的注释填写。

# 插件
windows不支持插件，unix-like系统支持。  
windows有原始带有的加密、控制子协议等功能的插件，但无法在编译后动态的添加插件。  
linux和mac支持在程序编译好后向插件文件夹下添加.so文件来动态的添加插件。  插件文件夹（若不存在请自行创建）暂定<code>./(server|client)/debug/plugins</code>和<code>./(server|client)/debug/sub_protocols</code>. 前者和后置插件编写方式有所不同，具体请参照plugin的wiki页面。

# 配置