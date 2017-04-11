## root免密码登录
<pre>
groupadd wheel
usermod -G wheel user_name

vim /etc/pam.d/su
auth       required   pam_wheel.so group=wheel
auth       sufficient pam_wheel.so trust user_uid

注: user_uid (/etc/passwd)
</pre>

## ssh免密码登录
<pre>
apt-get install sshpass
sshpass -p password ssh root@hostname
</pre>

## composer更新加速
<pre>
composer config -g repo.packagist composer https://packagist.phpcomposer.com
</pre>