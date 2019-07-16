# Guzzle

## 概述

我们使用[guzzle](https://github.com/guzzle/guzzle)作为**HTTP Client**, 其中我们针对`Guzzle`做了一层封装调用, 主要封装了

* 同步调用请求
* 异步调用请求

## 特性

### 1. 添加`REQUEST_ID`

和`Docker`镜像配合, 添加日志追踪`ID`. 每次请求的`REQUEST_ID`会串联:

* 系统日志
* 应用日志

### 2. 数据压缩

默认数据采用`gzip`请求压缩

### 3. 超时时间

默认设置请求超时时间