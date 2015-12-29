```
---
title: github-wiki-gollum
date: 2015-12-29 15:52:28
tags:
---
```

# gollum

## 简介

简单而强悍的wiki系统，本wiki既是建立于gollum-wiki系统之上。
具体介绍可看[github官网](https://github.com/gollum/gollum)

## 安装及设置

按照github官网中的方法安装即可，安装过程中的个人经验做下总结。

### 注意问题

在安装之后，如果将现有markdown文件放入wiki目录下，再启动gollum是不会显示新文件的，因为该文件没有加入git。

官网的解释原文是：

    Navigate to your git repository (wiki) via the command line.

即必须有git。

### 格式优化

单启动gollum只会启动wiki的最基本服务，通过以下办法可以增加新的插件。

#### 侧边栏显示该文件的目录

在wiki的git主目录下新建文件 `_Sidebar.md`，将目录显示宏写入文件内保存：

```python
    {[_TOC_]] #将第一个{改为[
```
由于此文章本身是在wiki中编写，因此不能写入此宏代码，需要将左边第一个"{"符号改为"`[`"。

