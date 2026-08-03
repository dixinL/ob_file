---
source: https://jingyan.baidu.com/article/fcb5aff762caf4edaa4a71e6.html
---
* 更新：2019-01-08 17:19

大家好，今天给大家带来的是 W10的磁盘分区教程，这个教程已经很常见了。

但是对于电脑小白而言，还是有很多小白不懂得，感觉磁盘分区会很复杂，希望这篇教程可以给予他们一些帮助。

本篇教程，目录如下：

**目录：**

**一、进入磁盘管理常见办法**

**二、磁盘分区**

**三、删除磁盘**

**四、扩展磁盘**

**五、C盘磁盘保护**

[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/3ac79f3df8dcd1000873c9ad7f8b4710b8122f4a.jpg)
步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=1)

## 一、进入磁盘管理的常见办法

1. 1
	
	在 win10左下角 开始图标上，鼠标右键，在右键菜单中，就可以快速找到 磁盘管理，打开即可。
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/f3d3572c11dfa9ec92e3679b6fd0f703908fc168.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=2)
	
2. 2
	
	在win10 我的电脑，鼠标右键，在右键的菜单中点击打开 管理。
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/77c6a7efce1b9d168060abedfedeb48f8d546492.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=3)
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/54fbb2fb43166d22689024184b2309f79152d252.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=4)
	
3. 3
	
	按住 “windows键”，就是 键盘左下角 四个方格的，先按住 win键不放，再按住R键，
	
	会弹出 命令框，然后 输入：diskmgmt.msc 完成后，点击确定 就可以打开磁盘管理器了。
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/0d338744ebf81a4c6ad5dd45da2a6059242da652.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=5)
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/203fb80e7bec54e759372b92b4389b504ec26a66.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=6)
	
	END
	

## 二、磁盘分区

1. 1
	
	这是磁盘管理器的图。
	
	小编我是 一个 机械硬盘+固态，所以这里是两个磁盘，磁盘O和磁盘1。
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/caef76094b36acaf4ad5a67071d98d1001e99c00.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=7)
	
2. 2
	
	分区讲解：
	
	首先，1GB=1024MB，但是如果真的按这样子去分区的话，
	
	例如：300GB=300X1024MB=307200MB，但是实际格式转化会变为 299G，
	
	所以我们需要额外的多给他一些：
	
	300GB=300X1024MB+150MB=307350MB
	
	这里的150M，你可以替换为 100M 200M都可以，不要偏差太大就好。
	
3. 3
	
	分区流程：
	
	【选择一个 磁盘】，右键 【选择 压缩卷】
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/8d5494eef01f3a29a813e4429425bc315d607c66.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=8)
	
4. 4
	
	【输入压缩空间大小】
	
	例如：分100GB=1024MBX100+150MB=102550MB
	
	点击 【压缩】
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/adaf2edda3cc7cd9ea1804553401213fb80e9100.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=9)
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/4ec2d5628535e5dd90c194537bc6a7efcf1b6248.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=10)
	
5. 5
	
	这时候，在我的电脑 磁盘里并没有显示，【未分配】的磁盘，是无法显示的。
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/d009b3de9c82d1585b59683d8d0a19d8bd3e4266.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=11)
	
6. 6
	
	右键【未分配】磁盘，选择 【新建简单卷】
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/aec379310a55b3190240b2f94ea98226cefc1784.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=12)
	
7. 7
	
	直接下一步
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/78310a55b319ebc45dc146158f26cffc1f171684.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=13)
	
8. 8
	
	煎蛋卷大小：一般默认是整个的 未分配磁盘空间大小，
	
	直接下一步就好，你可以自定义分配，这里直接下一步。
	
	[![](./_resources/【搞机作战室】Win10磁盘分区教程-百度经验/34fae6cd7b899e51dc0b0a984fa7d933c9950db0.jpg)
	步骤阅读](http://jingyan.baidu.com/album/fcb5aff762caf4edaa4a71e6.html?picindex=14)
	
9. 12
	
	新建分区已经完成，这里可以看到，在磁盘管理界面出现了 【新加卷 I】100.15GB，
	
	在我的电脑磁盘里哦面，可以看到 【新加卷 I】100GB。
	
	END
	

## 四、扩展磁盘

1. 3
	
	默认会选择 未分配的磁盘空间，因为我们只有一个。
	
	选择空间量，这个自由分配，还是 1GB=1024MB。
	
	这里我选择的都是默认，选择 下一步。
	

## 五、C盘 磁盘保护

1. 1
	
	很多人在刚收到机子的时候，很多厂商并不会给你分盘，经常会出现C盘是整个的一个磁盘的情况。
	
	那自己分盘，一般给C盘留一个 80G~100G左右，发现无法按自己想法去分盘，想保留80G空间，无法保留。这是由于win10默认的系统保护引起的，这里教大家如何关闭。
	
2. 9
	
	按上面步骤操作就关闭了磁盘分区，那么 现在C盘，就可以按自己的想法来分区了。
	
3. 10
	
	本篇教程到此结束，感谢观看
	
	END
	

经验内容仅供参考，如果您需解决具体问题(尤其法律、医学等领域)，建议您详细咨询相关领域专业人士。
[举报](#)

Measure
Measure
