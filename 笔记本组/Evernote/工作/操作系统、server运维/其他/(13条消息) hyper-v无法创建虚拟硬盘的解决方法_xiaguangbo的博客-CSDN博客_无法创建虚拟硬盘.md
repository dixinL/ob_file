---
source: https://blog.csdn.net/qq_41544116/article/details/105586833
---
# hyper-v无法创建虚拟硬盘的解决方法

文章标签： [hyper-v](https://blog.csdn.net/qq_41544116/article/details/105586833undefined)

这是因为创建的虚拟机的名字和虚拟机存储目录下有重名

![](./_resources/(13条消息)_hyper-v无法创建虚拟硬盘的解决方法_xiaguangbo的博客-CSDN博客_无法创建虚拟硬盘/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.png)

要么改名，要么删除重名的虚拟机文件

删除虚拟机文件：

右击 开始 >> 磁盘管理 >> 找到虚拟机的磁盘（是一个单独出现的磁盘），右击它，然后左击 分离VHD >> 进入虚拟机存储目录，删除虚拟机

如果不分离VHD，删除vhdx文件会提示 已在Systeam开启
