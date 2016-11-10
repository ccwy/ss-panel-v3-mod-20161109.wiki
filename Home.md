魔改自修改安装面板-仅做备份用

安装使用screen进程安装，防掉线
yum install -y screen
screen -S lnmp

掉线恢复执行：screen -r lnmp
退出执行：exit

安装lnmp一键包1.2老版本：

yum install -y screen
screen -S lnmp
wget http://soft.vpser.net/lnmp/lnmp1.2-full.tar.gz
tar xvzf lnmp1.2-full.tar.gz
cd lnmp1.2-full
./install.sh
exit

安装lnmp一键包1.3新版本：

yum install -y screen
screen -S lnmp
wget -c http://soft.vpser.net/lnmp/lnmp1.3-full.tar.gz && tar zxf lnmp1.3-full.tar.gz && cd lnmp1.3-full && ./install.sh lnmp

exit


解禁PHP函数
FTP下载这个文件：/usr/local/php/etc/php.ini

找到
disable_functions = 这个字段，把后面的一整串内容替换为如下，注意不要替换过头：
passthru,exec,chroot,chgrp,chown,shell_exec,proc_open,proc_get_status,popen,ini_alter,ini_restore,dl,openlog,syslog,readlink,symlink,popepassthru,stream_socket_server

重启PHP生效:
/etc/init.d/php-fpm restart

创建虚拟机
lnmp vhost add

来对 nginx 进行一些细节化配置。

vi  /usr/local/nginx/conf/vhost/www.fiull.ml.conf

然后添加下面这一段到 server

location / {
                        try_files $uri $uri/ /index.php$is_args$args;
                }
同时，root那一行改为

root /home/wwwroot/ss/public;



安装面板程序
cd /home/wwwroot/ss
yum install git -y
git clone https://github.com/ccwy/ss-panel-v3-mod-20161109.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard
chown -R root:root *
chmod -R 755 *
chown -R www:www storage
chattr -i .user.ini
mv .user.ini public
cd public
chattr +i .user.ini
service nginx restart

修改配置
cd /home/wwwroot/ss
cp config/.config.php.example config/.config.php
vi config/.config.php

数据库：kkk.yunxiaoge.win
$System_Config['db_driver'] = 'mysql';
$System_Config['db_host'] = 'kkk.yunxiaoge.win';
$System_Config['db_database'] = 'ss';
$System_Config['db_username'] = 'ss';
$System_Config['db_password'] = 'qiao123456789';
$System_Config['db_charset'] = 'utf8';
$System_Config['db_collation'] = 'utf8_general_ci';
$System_Config['db_prefix'] = '';


重启
service nginx restart


创建管理员
cd /home/wwwroot/ss
php xcat createAdmin

同步用户
cd /home/wwwroot/ss
php xcat syncusers

定时任务
定时器安装：
安装crontab:
yum install vixie-cron
yum install crontabs
chkconfig --level 35 crond on
/sbin/service crond reload 
/sbin/service crond restart

/sbin/service crond start #启动服务
/sbin/service crond stop #关闭服务
/sbin/service crond restart #重启服务
/sbin/service crond reload #重新载入配置
#列出crontab文件
crontab -l
#编辑crontab文件
crontab -e
#删除crontab文件
$ crontab -r


然后 crontab -e ，添加以下五段。
30 22 * * * php /home/wwwroot/ss/xcat sendDiaryMail
*/1 * * * * php /home/wwwroot/ss/xcat synclogin
*/1 * * * * php /home/wwwroot/ss/xcat syncvpn
0 0 * * * php -n /home/wwwroot/ss/xcat dailyjob
*/1 * * * * php /home/wwwroot/ss/xcat checkjob    
*/1 * * * * php -n /home/wwwroot/ss/xcat syncnas


手动执行定时任务代码：

cd /home/wwwroot/ss

php xcat setTelegram

php xcat sendDiaryMail

php xcat synclogin

php xcat syncvpn

php xcat dailyjob

php xcat checkjob 

php xcat syncnas

