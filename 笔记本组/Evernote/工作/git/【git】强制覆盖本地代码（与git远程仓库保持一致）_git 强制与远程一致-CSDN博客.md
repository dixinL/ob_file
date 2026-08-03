---
source: https://blog.csdn.net/sinat_36184075/article/details/80115000
---
# 【git】强制覆盖本地代码（与git远程仓库保持一致）

**git强制覆盖**：

    1git fetch --all2git reset --hard origin/master3git pull

git强制覆盖本地命令（单条执行）：
     git fetch --all &&  git reset --hard origin/master && git pull

第一个是：拉取所有更新，不同步；
第二个是：本地代码同步线上最新版本(会覆盖本地所有与远程仓库上同名的文件)；
第三个是：再更新一次（其实也可以不用，第二步命令做过了其实）

备注： 命令连接符 && 的意思是 前一条命令执行成功才执行后一条命令。
扩展：命令连接符 ;; 的意思是 不论前一条是否执行成功都继续执行后一条命令。

奇怪的姿势又增加了！！！G\_G

	文章知识点与官方知识档案匹配，可进一步学习相关知识

[Git技能树](https://edu.csdn.net/skill/git/?utm_source=csdn_ai_skill_tree_blog)[首页](https://edu.csdn.net/skill/git/?utm_source=csdn_ai_skill_tree_blog)[概览](https://edu.csdn.net/skill/git/?utm_source=csdn_ai_skill_tree_blog)7586 人正在系统学习中
