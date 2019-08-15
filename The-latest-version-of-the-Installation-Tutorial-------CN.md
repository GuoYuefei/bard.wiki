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
1. 运行安装脚本  
server： 
```shell
# 如果还没有权限运行就加运行权限
chmod +x install-bard-server.bash
./install-bard-server.bash
```
安装脚本会在最后的时候要求你配置你的运行配置文件。 配置文件问题请转移到配置文件介绍页面。
