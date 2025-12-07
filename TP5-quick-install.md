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
