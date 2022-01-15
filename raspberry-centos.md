### 联网
<pre>
查找wifi
nmcli d wifi

连接wifi
wifi名：fenggese
wifi密码：meiyoumima
nmcli d wifi connect fenggese password 'meiyoumima'
</pre>

### 磁盘扩容
<pre>
fdisk -l
lsblk

growpart /dev/mmcblk0 3

resize2fs /dev/mmcblk0p3
</pre>