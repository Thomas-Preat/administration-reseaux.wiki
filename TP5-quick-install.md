https://green.cloud/docs/greencloud-documents/linux-operating-systems/how-to-install-librenms-on-debian-12-nginx-ezd_plus-php-fpm-ezd_plus-mariadb/
sed -i 's|^;*date.timezone =.*|date.timezone = Etc/Paris|' /etc/php/8.4/fpm/php.ini
sed -i 's|^;*date.timezone =.*|date.timezone = Europe/Paris|' /etc/php/8.4/cli/php.ini 
timedatectl set-timezone Europe/Paris
systemctl restart php8.4-fpm