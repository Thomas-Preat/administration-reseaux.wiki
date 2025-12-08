https://green.cloud/docs/greencloud-documents/linux-operating-systems/how-to-install-librenms-on-debian-12-nginx-ezd_plus-php-fpm-ezd_plus-mariadb/
sed -i 's|^;*date.timezone =.*|date.timezone = Europe/Paris|' /etc/php/8.4/fpm/php.ini
sed -i 's|^;*date.timezone =.*|date.timezone = Europe/Paris|' /etc/php/8.4/cli/php.ini 
timedatectl set-timezone Europe/Paris
systemctl restart php8.4-fpm
fastcgi_pass unix:/run/php-fpm-librenms.sock;
nano /etc/php/8.4/fpm/pool.d/librenms.conf
php-fpm8.4 -t
systemctl restart php8.4-fpm
systemctl restart nginx
ls -l /run/php-fpm-librenms.sock

error 

See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.

systemctl status nginx --no-pager

snmpwalk -v 2c -c librenms 10.23.0.63 sysName
× nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: failed (Result: exit-code) since Sun 2025-12-07 20:24:57 CET; 2min 29s ago
   Duration: 1h 14min 25.632s
 Invocation: 3ed87b376f8b4e2db110cf3ab18fc765
       Docs: man:nginx(8)
    Process: 4435 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=1/FAILURE)
   Mem peak: 1.8M
        CPU: 23ms

Dec 07 20:24:57 debian systemd[1]: Starting nginx.service - A high performance web server and a revers…rver...
Dec 07 20:24:57 debian nginx[4435]: 2025/12/07 20:24:57 [emerg] 4435#4435: directive "gzip_types" is n…host:10
Dec 07 20:24:57 debian nginx[4435]: nginx: configuration file /etc/nginx/nginx.conf test failed
Dec 07 20:24:57 debian systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
Dec 07 20:24:57 debian systemd[1]: nginx.service: Failed with result 'exit-code'.
Dec 07 20:24:57 debian systemd[1]: Failed to start nginx.service - A high performance web server and a…server.
Hint: Some lines were ellipsized, use -l to show in full.

nano /etc/nginx/sites-enabled/librenms.vhost

server {
 listen      80;
 server_name 10.23.0.62;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;

 gzip on;

 gzip_types text/css application/javascript text/javascript application/x-javas>;

 location / {

  try_files $uri $uri/ /index.php?$query_string;

 }
 location ~ [^/]\.php(/|$) {

  fastcgi_pass unix:/run/php-fpm-librenms.sock;

  fastcgi_split_path_info ^(.+\.php)(/.+)$;

  include fastcgi.conf;

 }

 location ~ /\.(?!well-known).* {

  deny all;

 }
}

systemctl status nginx --no-pager

ss -tlnp | grep ':80'

ip a

snmpwalk -v 2c -c librenms 10.23.0.63 sysName

snmpwalk -v 2c -c librenms 10.23.0.63 1.3.6.1.2.1.1.5

systemctl status snmpd --no-pager
ss -ulnp | grep 161
cat /etc/snmp/snmpd.conf

bomb = 10.23.0.50
test = 10.23.0.63

cd /opt/librenms

cp dist/librenms.cron /etc/cron.d/librenms

cp dist/librenms-scheduler.service dist/librenms-scheduler.timer /etc/systemd/system/

systemctl daemon-reload

systemctl enable librenms-scheduler.timer

systemctl start librenms-scheduler.timer

sudo -u librenms php artisan schedule:run

sudo -u librenms ./poller.php -h all




