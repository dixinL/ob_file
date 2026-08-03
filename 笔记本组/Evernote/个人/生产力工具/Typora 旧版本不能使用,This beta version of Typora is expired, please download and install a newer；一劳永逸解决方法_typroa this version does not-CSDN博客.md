---
title: "Typora 旧版本不能使用,This beta version of Typora is expired, please download and install a newer；一劳永逸解决方法_typroa this version does not-CSDN博客"
source: "https://blog.csdn.net/qq_42583206/article/details/125860415"
created: 2026-02-02
description:
tags:
  - "#java"
  - "#后端"
  - "#excel"
  - "#windows"
---
### Typora 0.11.18 beta版不能使用，一劳永逸解决方法。修改注册表权限)

2022/7/10，打开Typora发现  
![](./_resources/Typora_旧版本不能使用,This_beta_version_of_Typora_is_expired,_please_download_and_install_a_newer；一劳永逸解决方法_typroa_this_version_does_not-CSDN博客/fb8b77638921312e9ade984263d862c6_MD5.png)

**亲测可行的方法，方便永久**

##### 1.打开注册表

cmd–>[regedit](https://so.csdn.net/so/search?q=regedit&spm=1001.2101.3001.7020)

##### 2.修改Typora权限

**计算机\\HKEY\_CURRENT\_USER\\Software\\Typora**

![](./_resources/Typora_旧版本不能使用,This_beta_version_of_Typora_is_expired,_please_download_and_install_a_newer；一劳永逸解决方法_typroa_this_version_does_not-CSDN博客/1ccd20c18b86da7e81e4f4ea62dfeb0d_MD5.png)  
**右键Typora选择权限打开，组或用户名选择Administrators 然后选择拒绝**  
![](./_resources/Typora_旧版本不能使用,This_beta_version_of_Typora_is_expired,_please_download_and_install_a_newer；一劳永逸解决方法_typroa_this_version_does_not-CSDN博客/de88d1768b2e61d7f19312e2f58f7e71_MD5.png)

**再次打开Typora即可正常打开。**
