# Network Administration – Lab 5
## Contributors
* Sabaceag Denis
* Thomas Preat
* Thomas Gibroux

## Prerequisite 

* a functional Proxmox infrastructure
* a cluster of two Proxmox hosts that can communicate with internet connection (For this step check tp4)

## First Step 

First step is to install on a VM a new debian install , on which we will install LibreNMS and its requirements which there is quite a few of .
We proceed on the debian site and we proceed to find a version that suits us .
And We upload it here : 

<img width="966" height="410" alt="image" src="https://github.com/user-attachments/assets/c38fb1e8-4886-4d8c-acaa-d5a4632f7529" />

We then create a VM with this ISO (for reference you can check TP1 for the debian install for those steps).

<img width="1014" height="354" alt="image" src="https://github.com/user-attachments/assets/bb47f64d-ad42-45f9-b6af-d903e2987cb7" />

## Second Step : Configuration of the LibreNMS server

### 2.1 Updates Check

We will check that we are up to date with the command "apt update"
<img width="1027" height="220" alt="image" src="https://github.com/user-attachments/assets/8dcfcf4b-e2da-40ad-82f8-74b5c10ec557" />
We encounter this error and in order to fix it we need to enter the sudo mode, but in order to have that we need to install it with su- , and then once installed we launch : 

* sudo apt update 

<img width="902" height="197" alt="image" src="https://github.com/user-attachments/assets/54a230bd-8466-4f3d-9160-d6b57a29e74c" />
Now all packages are up to date so we can continue .

### 2.2 Installing all the proper packages required for LibreNms

In oder to not waste time we install everything at once with this order just copy paste this in the terminal ! 
"apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois'

### 2.3 New LibreNMS User setup 

We need a user dedicated for LibreNMS , it is created with the following command : 

* useradd librenms -d /opt/librenms -M -r -s "$(which bash)"

<img width="689" height="43" alt="image" src="https://github.com/user-attachments/assets/e7116726-5d8d-4c5f-a3dc-1d49f66101c1" />

### 2.4 Download LibreNMS

Just paste in this command in order to download (clone) the LibreNMS reposiory into our /opt.
* cd /opt
* git clone https://github.com/librenms/librenms.git

<img width="747" height="209" alt="image" src="https://github.com/user-attachments/assets/26df6249-a267-4dbe-b604-b7aa8244ff6f" />

### 2.5 Permission Configuration

In order to ensure that LibreNMS works with no issues we need to allow access for it.
Just paste this command lines to make that work : 

* chown -R librenms:librenms /opt/librenms
* chmod 771 /opt/librenms
* setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
* setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/ 

### 2.6 Configuration : 
#### 1. Dependicies PHP : 

 * su - librenms 
 * ./scripts/composer_wrapper.php install --no-dev

<img width="687" height="256" alt="image" src="https://github.com/user-attachments/assets/82071760-0793-429c-9091-53ab63a87a5b" />


#### 2. MariaDB Configuration

1. We will now proceed with the configuration of mariaDB so we could use the LibreNMS functions and in order to do that we need to modify the configuration files

* nano /etc/mysql/mariadb.conf.d/50-server.cnf

2. Then we have to add these lines under "[mysqld]" : 

* innodb_file_per_table=1
* lower_case_table_names=0

<img width="246" height="64" alt="image" src="https://github.com/user-attachments/assets/c1aa418b-7f99-437f-ae6b-986774c1ab5e" />


3. Then we have to relaunch MariaDB in order to apply these settings so just paste these lines : 
* systemctl enable mariadb
* systemctl restart mariadb

4.Create a database using MariaDB for our LibreNMS using this command , then adding the SQL lignes below :  

* mysql -u root
* CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;

<img width="960" height="399" alt="image" src="https://github.com/user-attachments/assets/1e0f540f-3fcc-49db-8a76-f2316421b864" />

In the image below we can confirm that there is a db named librenms !

<img width="624" height="342" alt="image" src="https://github.com/user-attachments/assets/80e52c4c-1c1d-481b-9e97-992663a3d3e6" />

#### 3. Configuration of PHP-FPM

We now need to configure PHP-FPM in order to use it for LibreNMS , first we will make a copy of the file where the config of librenms is and add a couple of lines like below : 

* cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
* nano /etc/php/8.4/fpm/pool.d/librenms.conf


Once open now we replace the "www" with librenms and add theses lines : 

* user = librenms
* group = librenms
* listen = /run/php-fpm-librenms.sock

<img width="716" height="498" alt="image" src="https://github.com/user-attachments/assets/37e90c68-8a44-4e30-a0b5-0aa9bba992e1" />

<img width="342" height="64" alt="image" src="https://github.com/user-attachments/assets/b35a9c0f-7f8c-4f0d-8d15-d5444272abda" />

#### 4. Configuration of Nginx

We need this in order to use the user interface of Librenms so we will create a Virtual Host in a new folder by pasting these lignes below and add the configuration onto the file : 
* nano /etc/nginx/sites-enabled/librenms.vhost

Add this to the file : 

'''server {
 listen      80;
 server_name librenms.example.com;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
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
'''

<img width="962" height="415" alt="image" src="https://github.com/user-attachments/assets/534caa34-a7af-42ef-9dd7-c1b13ecfd175" />

Important ! We need to delete the default file if we want the one we did to be used : 

* rm /etc/nginx/sites-enabled/default

<img width="426" height="117" alt="image" src="https://github.com/user-attachments/assets/93979afe-65f7-4f58-8f2f-b40471cc1ba0" />

#### 5.LNMS commands 

We wanted to install the lnms commands to facilitate the use of Librenms with theses 2 lines of code : 

* ln -s /opt/librenms/lnms /usr/bin/lnms

* cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/

#### 6.Configuration of SNMPD 

In order to configure we will first need to access the snmp configuration file with the commands below : 
* cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
* nano /etc/snmp/snmpd.conf

And we need to change the RANDOMSTRINGGOESHERE into "monitoring" : 

<img width="621" height="49" alt="image" src="https://github.com/user-attachments/assets/7bb121e5-c6bf-420b-9e54-50909ae4dbcf" />

and here it is changed just like this : 

<img width="420" height="44" alt="image" src="https://github.com/user-attachments/assets/80a1880d-b0b3-40e3-b806-097c3349c43f" />

We will then add this 

* curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro

<img width="706" height="91" alt="image" src="https://github.com/user-attachments/assets/3434538b-162b-4029-b5e3-83d23d9274f0" />


* chmod +x /usr/bin/distro

And then restart the snmpd with "systemctl enable snmpd" and "systemctl restart snmpd" .


# LibreNMS terminal Third STEP 

We connect to the terminal by using the ip we gave nginx as the server name , in our case 10.23.0.62 and put it in the browser in a different vm that we have on the same vlan , in our case I created one quick one named 'test'. 

<img width="1108" height="594" alt="image" src="https://github.com/user-attachments/assets/7cf03853-67f1-43a5-aa58-3a2a7982905a" />

Here you can see we did all corectly for the PHP setup and we will continue with the settings for the DB

## Database Credentials 

<img width="667" height="529" alt="image" src="https://github.com/user-attachments/assets/39e2d887-d18b-4a5b-8c74-d83a7a46489b" />

In the picture you can see that we need to put host/port and user and passwd for the connection to it .

After that you click check credentials and you get the screen below : 

<img width="656" height="501" alt="image" src="https://github.com/user-attachments/assets/67f8777d-477d-479c-a02b-a72a067785d2" />

and then Build database !

Just choose a good password for your admin user and now just complete the install like here :

<img width="703" height="569" alt="image" src="https://github.com/user-attachments/assets/53eb27ab-1aeb-4301-8a5c-63ac72d54268" />

and then connect to it : 

<img width="524" height="344" alt="image" src="https://github.com/user-attachments/assets/9968e7d9-b8b4-4c25-a425-52a1c2509223" />

## Adding the Devices 

So now that we have installed and connected to LibreNMS and hosted the access server succesfully we need to add devices so we can monitor them from the LibreNMS interface .

We can see here we have no devices : 

<img width="241" height="252" alt="image" src="https://github.com/user-attachments/assets/ee019768-dacf-4e5f-ac38-3bc3934dd110" />

First before adding it from libreNMS , we are going to make sure to have 2 ready devices for this and up to date with snmp installed .
For this we will use the test vm and the bomb vm (the second one we created for this)

We do an 'apt update' and make sure all its up to date , then we do an 'apt install snmp' : 

<img width="652" height="408" alt="image" src="https://github.com/user-attachments/assets/54504d38-0f70-4b1e-a239-c98b9393fd95" />

then we go to configure the snmpd file with this "nano /etc/snmp/snmpd.conf" and add the following lines : 

-rocommunity ip-address , Here we need to give the right ip of the LibreNMS VM main, there is rocommunity6 but thats for ipv6 and we dont have to care for that one

<img width="470" height="61" alt="image" src="https://github.com/user-attachments/assets/56115609-31e3-4508-a4b0-db3383fdbc31" />


-"agentAddress udp:161" , 161 because that is the standard port SNMP "front door"

<img width="271" height="33" alt="image" src="https://github.com/user-attachments/assets/2f86cab9-3887-4259-ab20-09230d87b8e8" />

-sysLocation  Proxmox Name

-sysContact   YourName <you@example.com> , with this we can see on LibreNMS who it is and identify it

<img width="413" height="64" alt="image" src="https://github.com/user-attachments/assets/8c7da6db-9c61-47f8-be7a-f260cf362cf7" />

We do a little restart and status to check how we are doing : 

<img width="668" height="251" alt="image" src="https://github.com/user-attachments/assets/af41b942-9d24-44d0-8bb2-08d1f6125dd7" />

we can obersve its active so we pass back on LibreNMS now! 

<img width="564" height="54" alt="image" src="https://github.com/user-attachments/assets/96f9f951-ff40-4d21-b8c2-a26c30d8f286" />

Here in the picture we can see if we do the command "snmpwalk -v 2c -c librenms ip 1.3.6.1.2.1.1.5" that actually gives the names of our 2 vms so it means the snmp works on all 3 vms and the port 161 is open and good !

Now we add them using the button Add Devices from the interface of LibreNMS : 

<img width="542" height="448" alt="image" src="https://github.com/user-attachments/assets/989d4f6f-e0f4-4ac8-9537-a18af0cdf4f2" />

And now we can see our devices here !

<img width="1109" height="410" alt="image" src="https://github.com/user-attachments/assets/174f86b2-e9be-47ae-952a-0d3ac439d340" />

Here we can see and monitor them with no issues ! 

<img width="1106" height="430" alt="image" src="https://github.com/user-attachments/assets/43cea26f-f510-4f27-9316-acb3047c9140" />
## Needed functions 
!! You need to pay attention to the up/down time which means that 'never polled' so it requires some extra functions installed:

we just simply run this commands : 

cd /opt/librenms

cp dist/librenms.cron /etc/cron.d/librenms

cp dist/librenms-scheduler.service dist/librenms-scheduler.timer /etc/systemd/system/

systemctl daemon-reload

systemctl enable librenms-scheduler.timer

systemctl start librenms-scheduler.timer

and then we force one pull with :

sudo -u librenms php artisan schedule:run

sudo -u librenms ./poller.php -h all

And we can see the results right in the picture below : 

<img width="1111" height="176" alt="image" src="https://github.com/user-attachments/assets/4f4225c3-c7d0-4253-a368-bdf019c806d2" />

## Putting the actual Promox as devices ! 

We just follow the simple installations steps for a normal device on the console of the hypervisors , and then we check with snmpwalk to see that it gets a connection ! 

And just add its IP here : 

<img width="545" height="490" alt="image" src="https://github.com/user-attachments/assets/24c6cb8e-d0e7-442e-af74-ee0566fd246d" />

<img width="1116" height="400" alt="image" src="https://github.com/user-attachments/assets/f550a0c3-dbbc-4def-b8af-959aca681f60" />

here we can see the state on the left is yellow , which is a wwarning , probably because eveything was restarted recently (<24)