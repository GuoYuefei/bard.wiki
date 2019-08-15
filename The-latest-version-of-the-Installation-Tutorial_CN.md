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
```yaml
# 服务器： 必填，这个是服务器的ip或者是域名 这个对于服务器没有实际作用，但是它会影响到服务器开启之后终端的提示显示。
# 客户端： 必填，这个是客户端将要连接的服务器端的地址
server: 47.100.167.83

# 服务器： 必填，这个是服务器打开监听的端口号
# 客户端： 必填，这个是客户端将要连接的服务器的端口号
server_port: 1081

# timeout时间，单位为秒。 客户端和服务器端配置中的最小值是最终连接的timeout时间
timeout: 60

# 仅客户端有用，监听本地网络，当设置回环网络地址的时候仅本机可用此代理。当设置局域网地址时可给局域网用户提供代理服务
local_address: 127.0.0.1
# 仅客户端有用，监听本地网络的端口号
local_port: 1082


# Supported authentication methods                             支持的认证方式 ， 这边服务程序只支持一种验证方式，需要在以下二者中选择一种认知方式
# 0 Represents that validation is not required                 表示无验证
# 2 Indicates that account password verification is required   表示进行账号密码认证
# 客户端的本地服务器下，建议设置为0，本地无需认证。 否则只能用以下配置的账号密码登录本地服务器
# 服务器端建议设置2，保护服务器的安全性。
authority_method: 0

# 该设置，在远程代理服务器下为服务器设定用户信息。
# 该设置，在本地服务器下为连接远程服务器用户信息(数组第一项) 和 如果本地服务器需要验证，那么也是本地服务器的账户密码(整个数组)
users:
  - username: bard
    password: bard1234
    com_config:
      plugins:
        - base
      TCSP: Default
  - username: bard2
    password: bard21234

# 全局通讯配置
com_config:
  plugins:
    - base
  TCSP: Default

## Debugging Open Switch and Switch of Logging System
## default： false
debug: true
slog: true
```

