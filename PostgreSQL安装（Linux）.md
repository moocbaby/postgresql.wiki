作者:moocbaby
时间: 2019-4-3

-------------------------------------
环境准备 ：linux 服务器 1台，root用户名 

步骤1.下载安装文件
https://www.postgresql.org/
进入后点击download就来到下载页，这里点击Linux下面的Other Linux选项，然后点击下方的tar.gz archive下载二进制归档，

步骤2.利用winscp或FileZilla工具上传安装文件

解压数据库安装文件,放到目录

步骤3.准备安装用户及设置环境变量 
groupadd postgres
useradd -g postgres postgres
passwd postgres

在/home/postgres 下设置环境变量 
PATH=$PATH:$HOME/.local/bin:$HOME/bin
export PGHOME=/app/pgsql
export PGDATA=/app/pgsql_data
export PATH=$PATH:$PGHOME/bin

步骤4.初始化 启动数据库 
initdb
启动
pg_ctl start

查看进程 ：
ps -ef|grep postgres
