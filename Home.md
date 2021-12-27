### #更新系统
```
apt update
```

### #下载内核
```
wget https://debian.sipwise.com/debian-security/pool/main/l/linux/linux-image-4.9.0-4-amd64_4.9.65-3+deb9u1_amd64.deb
```

### #如果需要其他组件也可使用
```
wget http://snapshot.debian.org/archive/debian/20180309T044028Z/pool/main/l/linux/linux-compiler-gcc-6-x86_4.9.65-3_amd64.deb
```
```
wget http://snapshot.debian.org/archive/debian/20180309T044028Z/pool/main/l/linux/linux-kbuild-4.9_4.9.65-3_amd64.deb
```
```
wget http://snapshot.debian.org/archive/debian/20180309T044028Z/pool/main/l/linux/linux-headers-4.9.0-4-common_4.9.65-3_all.deb
```
```
wget http://snapshot.debian.org/archive/debian/20180309T044028Z/pool/main/l/linux/linux-headers-4.9.0-4-amd64_4.9.65-3_amd64.deb
```
```
wget http://snapshot.debian.org/archive/debian/20180309T044028Z/pool/main/l/linux/linux-image-4.9.0-4-amd64_4.9.65-3_amd64.deb
```

### #下载时候如遇以下错误请安装ca-certificates
```
apt-get install ca-certificates
```

### #安装内核
```
dpkg -i linux-image-4.9.0-4-amd64*.deb
```

### #查看所有内核
```
dpkg -l|grep linux-image
```

### #卸载其他内核
```
apt-get purge <旧内核名称，除了下载的那个其余全部删除>
```

### #内核更新
```
update-grub
```

### #防止更新内核
```
apt-mark hold linux-image-***
```

例如

```
apt-mark hold linux-image-4.9.0-4-amd64
```
```
apt-mark hold linux-headers-4.9.0-4-amd64
```
```
apt-mark hold linux-headers-4.9.0-4-common
```
```
apt-mark hold linux-compiler-gcc-6-x86
```
```
apt-mark hold linux-kbuild-4.9
```

### #重启
```
reboot
```

### #安装锐速
```
bash <(wget --no-check-certificate -qO- https://raw.githubusercontent.com/PatrikYang/LotServer-Debian9/master/Install.sh) install 4.9.0-4-amd64
```

### #更新许可，使用ifconfig查看网卡mac地址，替换00:00:00:00:00:00 
```
wget -qO /appex/etc/apx.lic 'https://api.moeclub.org/lotServer?mac=00:00:00:00:00:00'
```

### #编辑sysctl.conf
```
fs.file-max = 65536
net.core.rmem_max = 67108864
net.core.wmem_max = 67108864
net.core.rmem_default = 65536
net.core.wmem_default = 65536
net.core.netdev_max_backlog = 4096
net.core.somaxconn = 4096
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_tw_recycle = 0
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_keepalive_time = 1200
net.ipv4.ip_local_port_range = 10000 65000
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.tcp_max_tw_buckets = 5000
net.ipv4.tcp_rmem = 4096 87380 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864
net.ipv4.tcp_mtu_probing = 1
net.ipv4.neigh.default.base_reachable_time_ms = 600000
net.ipv4.neigh.default.mcast_solicit = 20
net.ipv4.neigh.default.retrans_time_ms = 250
net.ipv4.conf.all.rp_filter=0
net.ipv4.conf.eth0.rp_filter=0
net.ipv4.conf.eth1.rp_filter=0
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=htcp
net.ipv4.tcp_fastopen=3
net.ipv6.conf.lo.disable_ipv6=1
net.ipv6.conf.all.disable_ipv6=1
net.ipv6.conf.default.disable_ipv6=1
net.ipv6.conf.eth0.disable_ipv6=1
```

### #更新设置
```
sysctl -p
```

