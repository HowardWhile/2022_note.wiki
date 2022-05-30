# NAS

## 關閉NAS預設轉送的port 80
https://hoohoo.top/blog/synology-nas-changes-default-80-port-way/

前往底下的檔案將port 80改城port 81
``` shell
sudo nano /usr/syno/share/nginx/WWWService.mustache 
sudo nano /usr/syno/share/nginx/DSM.mustache 
sudo nano /usr/syno/share/nginx/server.mustache
```

重啟服務
``` shell
synoservicecfg --restart nginx
```



## 轉送port 80到Docker 的 port 8080
https://lzh9102.github.io/2013/10/22/iptables-port-forwarding/

``` shell
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 8080
sudo iptables -t nat -A OUTPUT -p tcp -d localhost --dport 80 -j REDIRECT --to-ports 8080
```

# [Home](Home)