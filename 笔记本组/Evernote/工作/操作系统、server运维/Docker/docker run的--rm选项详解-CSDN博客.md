---
title: "docker run的--rm选项详解-CSDN博客"
source: "https://blog.csdn.net/taiyangdao/article/details/73076770"
created: 2026-01-20
description: "本文介绍了Docker中如何通过--rm选项实现容器退出后自动清理文件系统的功能,包括其工作原理及注意事项。"
tags:
  - "#docker"
  - "#run"
  - "#rm"
  - "#volume"
---
在Docker容器退出时，默认容器内部的文件系统仍然被保留，以方便调试并保留用户数据。

但是，对于foreground容器，由于其只是在开发调试过程中短期运行，其用户数据并无保留的必要，因而可以在容器启动时设置--rm选项，这样在容器退出时就能够自动清理容器内部的文件系统。示例如下：

docker run --rm ba-208

等价于

docker run --rm=true ba-208

显然，--rm选项不能与-d同时使用（或者说同时使用没有意义），即只能自动清理foreground容器，不能自动清理detached容器。

注意，--rm选项也会清理容器的匿名data volumes。

所以，执行docker run命令带--rm命令选项，等价于在容器退出后，执行docker rm -v。

参考链接：

https://docs.docker.com/engine/reference/run/
