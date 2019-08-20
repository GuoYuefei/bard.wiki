- [入门](#入门)
  + [环境](环境)
  + [下载](#下载)
  + [安装](#安装)
- [插件](#插件)
- [配置](#配置)
- [如何运行](#如何运行)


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
安装脚本会在最后要求你配置配置文件。 配置文件问题请移步配置文件介绍，或者直接根据初始配置文件的注释填写。  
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
安装脚本会在最后要求你配置配置文件。 配置文件问题请移步配置文件介绍，或者直接根据初始配置文件的注释填写。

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

# 服务器： 用户信息数组，用于记录可以登录本服务器的用户信息
# 客户端： 1. 该设置，客户端会使用该配置数组的第一个数据当做用户信息来请求服务器验证
# 客户端： 2. 该设置，在设置anthority_mothod为2时，配置的整个数组的作用与服务器端下相同。
users:                                       # 用户信息
  - username: bard                           # 用户名
    password: bard1234                       # 对应的密码
    com_config:                              # 通讯配置信息
      plugins:                               # 通讯使用的插件，数组形式，可以配备多个。 
        - base                               # 插件的id
      TCSP: Default                          # 通讯配备的通讯子协议， 单个， Default为默认子协议的id。
  - username: bard2
    password: bard21234

# 全局通讯配置 用于在没有确认用户前的通讯和没有配置通讯信息的用户的通讯过程
com_config:
  plugins:
    - base
  TCSP: Default


# debug默认为false， 可以不填。为true是会输出一些调试信息
debug: true

# 日志系统。会将一些异常记录到bard.log文件中. 默认为false
slog: true
```

# 如何运行
在下载阶段除了下载了安装脚本(install-*.bash or sh)，还下载了<code>bard-server.bash</code>和<code>bard-client.sh</code>。在之前同一个文件夹下运行以下命令
```shell
# 开启服务器
./bard-server.bash start

# 关闭服务器
./bard-server.bash stop

# 开启客户端
./bard-client.sh start

# 关闭客户端
./bard-client stop
```
