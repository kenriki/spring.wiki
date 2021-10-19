```vim
[root@localhost /]# systemctl start firewalld
[root@localhost /]# firewall-cmd --add-service=http --permanent
success
[root@localhost /]# firewall-cmd --reload
success
[root@localhost /]# firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: enp0s3
  sources:
  services: ssh dhcpv6-client http
  ports:
  protocols:
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:

[root@localhost /]# systemctl start httpd
[root@localhost /]# systemctl status httpd
œ httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled; vendor preset: disabled)
   Active: active (running) since Sat 2019-10-05 10:12:21 UTC; 9s ago
     Docs: man:httpd(8)
           man:apachectl(8)
 Main PID: 6505 (httpd)
   Status: "Total requests: 0; Current requests/sec: 0; Current traffic:   0 B/sec"
   CGroup: /system.slice/httpd.service
           tq6505 /usr/sbin/httpd -DFOREGROUND
           tq6506 /usr/sbin/httpd -DFOREGROUND
           tq6507 /usr/sbin/httpd -DFOREGROUND
           tq6508 /usr/sbin/httpd -DFOREGROUND
           tq6509 /usr/sbin/httpd -DFOREGROUND
           mq6510 /usr/sbin/httpd -DFOREGROUND

Oct 05 10:12:21 localhost.localdomain systemd[1]: Starting The Apache HTTP Server...
Oct 05 10:12:21 localhost.localdomain httpd[6505]: AH00558: httpd: Could not relia...e
Oct 05 10:12:21 localhost.localdomain systemd[1]: Started The Apache HTTP Server.
Hint: Some lines were ellipsized, use -l to show in full.
```

# コマンド各種  
## psはLinux上で現在動作しているプロセスを表示するコマンド  
```vim
ps - aux
```

# 参考  

## Apache httpd  
[https://www.rem-system.com/httpd-ius-install/](https://www.rem-system.com/httpd-ius-install/)

## vagrantのネットワークについて  
[https://qiita.com/ftakao2007/items/0ec05c2ef3c14cdbea11](https://qiita.com/ftakao2007/items/0ec05c2ef3c14cdbea11)