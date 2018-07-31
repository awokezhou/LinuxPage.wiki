# 概述

* git checkout -- [file]，从.git将文件还原

* git reset -- [commitver]，回退到指定提交版本

* git show [commitver]，显示查看指定提交版本的具体改动

* git commit --amend --author "awokezhou \<awokezhou@gmail.com\>"，修改提交的信息中作者为“”中的内容
## 解决冲突
冲突可能发生在以下几种情况
* A对某个文件做了改动，已经提交&push，而B也对某个文件做了改动(这些改动不需要)，已经提交但是未push。此时B进行pull会提示冲突，好的解决办法是B使用命令reset HEAD~1撤销最新的提交，然后将冲突文件checkout，再pull，再push

## 从github上同步
从github上克隆项目到本地使用命令
