---
title: "教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客"
source: "https://blog.csdn.net/qq_42257666/article/details/120721561"
created: 2026-01-26
description: "这篇博客详细介绍了如何卸载Ubuntu双系统，包括设置默认Windows启动、删除Ubuntu分区及启动引导项。通过DiskGenius软件删除Ubuntu分区，并使用命令行删除开机启动引导项，确保系统干净移除。"
tags:
  - "#ubuntu"
  - "#windows"
  - "#卸载双系统"
  - "#DiskGenius"
  - "#磁盘分区"
  - "#卸载ubuntu"
  - "#删除ubuntu"
---
我们卸载Ubuntu双系统，可能出于以下原因：

```
1、Ubuntu系统内核损坏无法正常进入 
2、Ubuntu系统分配空间不足，直接扩区较为复杂
3、以后不再使用Ubuntu，清理留出空间
```

无论出于哪种原因，我们都是要卸载干净它。下面教大家如何将Ubuntu系统卸载干净，让电脑磁盘重新回到安装前的清爽状态。

| 我的电脑状态 | 双系统 |
| --- | --- |
| 联想拯救者Y7000 512G固态硬盘 | Ubuntu18.04 Win10 |

### 1、把开机启动项设为默认Windows启动

我们安装双系统后，一般会在开机后显示Ubuntu、Ubuntu高级选项、win10这样的启动项选择界面，如果不选择，默认进入Ubuntu。现在我们要把win10移动到最上面实现开机默认启动。

开机之后出现图标，立马按F2进入BIOS界面（不同电脑进入BIOS的快捷键不同，具体可以搜索），然后进入【BOOT】选项。可以看到EFI中Ubuntu在win10前面。

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/90a8b5c8b334689b99baa41b33a1a012_MD5.jpg) 
选择win10，然后上移到Ubuntu前，如下图所示：

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/8d878ee700a90062ced87d03fb63aced_MD5.jpg) 
然后到【Exit】中，选择第【Exit Saving Changes】回车，即保存并退出。

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/1127df301b7df37fa965b5b19b198915_MD5.jpg)

### 2、删除Ubuntu系统分区

使用磁盘管理软件 [DiskGenius](https://blog.csdn.net/qq_42257666/article/details/117814980) 删除Ubuntu系统的几个分区，包括它的EFI分区。==注意不要删除win10的EFI分区==。

**1、打开DiskGenius，可以看到自己的磁盘分区情况，红线框中是我的Ubuntu分区，因为当时安装Ubuntu设置的分区大小就是这样，所以比较肯定。**

> - 当然，如果你忘记哪些是你的Ubuntu分区也没关系，按下面几步进行筛选。
> 1. 首先你知道你win10的EFI启动盘，一般是260M，这个千万不要动！
> 2. 下面有个很小的只有16M的MSR分区，这个是保留分区，也不要动它。
> 3. 然后会有C盘、D盘、E盘等win10的磁盘，这些你肯定也清楚，不需要动。
> 4. 最后还会有个1000M大小的分区，那个是电脑的恢复分区，也不要动它。
> - 除这些外，都是Ubuntu的分区了，排除法做题；而且Ubuntu的磁盘下面都有明显的挂载点信息，比如/home、/、swap等等，很容易辨别出。

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/587377f3e8d3338550e7b3975fefe65f_MD5.png)  
**2、知道了Ubuntu分区后，我们就要删除这些分区，右击选中这些分区，然后选中【删除分区】**  
![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/e37c43c0762462afbac057916b0bd569_MD5.png)

**3、删除完成后，可以看到DiskGenius帮我们把这些空闲分区合并成一块了。**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/9df93bde2443926c5505c49f1fca37bb_MD5.png)

**4、然后选择【磁盘】——>【保存分区表】，这样分区才能生效。**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/d8ae2ac44ef2f5b4bb80042f095898b0_MD5.png)

**5、如果想回收空闲分区，右击空闲的磁盘，可以选择【将空闲空间分配给】你其他磁盘。注意只能分配给你空闲磁盘相邻的前/后磁盘。保证逻辑上相邻，物理上也相邻。像我这里空闲磁盘前是E盘，后面没有磁盘，所以只能分给E盘。**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/af8975708a020f4955936cc82868ede5_MD5.jpg) 
**6、我这里将空闲磁盘分给我的E盘，选中之后弹出提示框，确认无误点击【是】，就会帮你合并好分区了。**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/f012c669b5e66d807d491a73b9bc5852_MD5.png)

**7、下面就是合并好之后的电脑磁盘信息，我们再次保存分区表，使得分区生效，然后就可以关闭DiskGenius了。**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/befb00279e4afde7b637e7f8e20fa87b_MD5.png)

### 3、删除开机启动引导项

删除了Ubuntu系统所有分区后，Windows的EFI分区里仍然会有Ubuntu系统的引导项，我们第一步是将它隐藏了，是为了后面重启不会跳出检测磁盘的蓝色信息，但是还没有删除。不删除它的话开机更改启动顺序时Ubuntu系统将仍然存在。

**1、win+R打开命令行，输入以下命令**

```
diskpart
list disk
```

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/fb4a7e5e4fcfc83ac7bbdf2e1e317fd8_MD5.png)

**2、选择Windows的安装磁盘，启动项一般都是在磁盘0，然后查看该磁盘的分区信息**

```
select disk 0
list partition
```

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/d8a19128b9b9baddaa3bf171881fd0e9_MD5.png)

**3、确定Windows的EFI分区，一般是200多M，我这里是分区1，然后为它分配盘符。**

盘符不可与已有盘符重复，比如你电脑已有CDE盘，那么就分配26个字母中排在E后面的字母F、G、H等等，最好隔几个字母，防止你插上U盘和驱动器。

```
select partition 1
assign letter=J
```

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/4d353b174ba4cdf1ca558e1650a71333_MD5.png)

**4、此时，Win+E 打开此电脑，就会有刚刚分配的盘符J**  
![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/4a7214ba405c53610c960fa625d63091_MD5.png)

**5、由于权限不够，不能直接打开该磁盘，可通过记事本间接打开。在Windows附件中，用管理员权限运行记事本。**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/a7f1720ead97bbbad8efc3f2fc558d84_MD5.png)

**6、打开记事本后，左上角【文件】——>【打开】，选择刚刚新增的J盘，会看到里面有个EFI文件夹**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/5f23d2223f8c455e6d6b38b8950e2006_MD5.png)

**7、进入EFI文件夹，删除Ubuntu文件夹**

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/705f0b4c1b410158eb93b438a011967a_MD5.png)

**8、返回刚刚的命令行，删除刚刚分配的盘符。可以看到又回归原来状态**

```
remove letter=J
```

![](./_resources/教你彻底卸载Ubuntu双系统，去污不残留_双系统删除ubuntu-CSDN博客/45718605426c0eb1462f0db354c2af93_MD5.png)  
至此，Ubuntu卸载完成，大家可以开机享受Windows的快乐了！

> 如果需要重装Ubuntu，可以直接参考我的这篇博客：[Win10安装Ubuntu18.04双系统，图文详解，全网最详细教程](https://blog.csdn.net/qq_42257666/article/details/123709678)

 