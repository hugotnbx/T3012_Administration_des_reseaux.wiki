# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte
Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 5 du cours T3012 - Administration des réseaux (Pratique).

<details>
<summary><h1>Procédure</h1></summary>

## 0. Prérequis 
_Les configurations suivantes sont réalisées dans la continuité du [Labo 3](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Rapport-%E2%80%90-Labo-3)._

Pour réaliser le Labo 5, il est nécessaire d'avoir nos 2 hyperviseurs "hyp-stu-241" et "hyp-stu-242" actifs et joignables.

<details>
<summary><h2>1. Création et configuration d'une nouvelle machine virtuelle</h2></summary>

### 1.1. Création de la machine virtuelle

Nous avons créé la machine virtuelle qui servira de serveur de monitoring LibreNMS en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Cr%C3%A9ation-d'une-machine-virtuelle-dans-Proxmox).

### 1.2. Configuration de la machine virtuelle

Nous avons installé le système d'exploitation de la machine virtuelle en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-du-syst%C3%A8me-d'exploitation-d'une-machine-virtuelle).

</details>

<details>
<summary><h2>2. Configuration d'un serveur de monitoring LibreNMS</h2></summary>

### 2.1. Mise à jour des packages actuels

Nous allons commencer par mettre les packages actuels à jour. Pour ce faire, nous allons utiliser la commande suivante : 

```
apt update
```

Il est possible de rencontrer l'erreur visible sur l'image ci-dessous lors de la mise à jour des packages.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/16e223dd-4113-4c47-acf5-c6f1e42538af">

Si c'est le cas, nous allons modifier le fichier de sources d'APT afin d'ajouter les dépôts nécessaires. Pour ce faire, nous ouvrons le fichier "/etc/apt/sources.list" avec la commande : 

```
nano /etc/apt/sources.list
```

Et nous remplaçons les lignes existantes par les lignes suivantes : 

```
deb http://deb.debian.org/debian bookworm main contrib non-free
deb http://security.debian.org/debian-security bookworm-security main contrib non-free
deb http://deb.debian.org/debian bookworm-updates main contrib non-free
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/3518b866-4c94-4d53-9d28-f6138749d739">

Nous pouvons ensuite mettre à jour les packages actuels avec la commande `apt update`.

### 2.2. Installation des packages requis

Après avoir mis les packages actuels à jour, nous pouvons installer les packages nécessaires pour créer et configurer un serveur de monitoring LibreNMS en exécutant la commande suivante : 

``` 
apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois
```

### 2.3. Création d'un nouvel utilisateur pour LibreNMS

Nous allons maintenant créer un nouvel utilisateur qui sera dédié à LibreNMS. Nous utilisons la commande suivante :

```
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/6de65696-d221-4441-af94-59d9b6e26eca">

### 2.4. Téléchargement de LibreNMS 

Nous allons ensuite cloner le dépôt Git de LibreNMS dans le répertoire "/opt" en exécutant les commandes suivantes :

```
cd /opt
git clone https://github.com/librenms/librenms.git
```
<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/75a1a314-6a5e-4189-864d-93cb23078516">

### 2.5. Configuration des permissions

Nous configurons les permissions nécessaires afin de garantir que LibreNMS puisse accéder et gérer les fichiers correctement :

```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
<img width="80%" alt="Capture_decran_2024-12-04_a_19 21 18" src="https://github.com/user-attachments/assets/73a72516-9d09-4c3b-8d01-dbc7c2fac530">

### 2.6. Installation des dépendances PHP

Nous installons les dépendances PHP requises pour LibreNMS en exécutant les commandes suivantes sous l'utilisateur "librenms" :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
```

<img width="40%" alt="Capture_decran_2024-12-04_a_19 24 23" src="https://github.com/user-attachments/assets/94c37f0c-0103-4047-82b9-fc9e3294705c">

<img width="80%" alt="Capture_decran_2024-12-04_a_19 23 33" src="https://github.com/user-attachments/assets/e7262911-5291-41d3-9791-b79b1f0b0235">


### 2.7. Configuration du fuseau horaire

Afin de garantir que toutes les opérations liées à la date et à l'heure utilisent le même fuseau horaire, nous allons reconfigurer le fuseau horaire dans le système, ainsi que dans les fichiers PHP. Nous allons ici utiliser le fuseau horaire de Bruxelles.

Pour configurer le fuseau horaire du système, nous exécutons la commande suivante : 

```
timedatectl set-timezone Europe/Brussels
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 37 08" src="https://github.com/user-attachments/assets/602fe312-6f75-415d-a3c3-4e06ca6a9623">

Pour configurer le fuseau horaire dans les fichiers d'initialisation de PHP, nous allons éditer les fichiers "/etc/php/8.2/fpm/php.ini" et "/etc/php/8.2/cli/php.ini" en exécutant les commandes suivantes :

```
nano /etc/php/8.2/fpm/php.ini
nano /etc/php/8.2/cli/php.ini
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 33 43" src="https://github.com/user-attachments/assets/f843f5cc-20bc-48af-ad87-8f19e59a4f64">
<img width="80%" alt="Capture_decran_2024-12-04_a_19 34 54" src="https://github.com/user-attachments/assets/79c61b93-2854-4a00-b5c0-a171e1877b50">

Et nous remplaçons dans chaque fichier le fuseau horaire en remplaçant la ligne "date.timezone" dans la section "[Date]" par celle-ci :

```
date.timezone = "Europe/Brussels"
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 32 16" src="https://github.com/user-attachments/assets/7c079014-0579-4878-b63c-d73d0663460a">

_Il ne faut pas oublier d'enlever le ";" qui se trouve devant afin de décommenter la ligne._

### 2.8. Configuration de MariaDB

Nous allons maintenant configurer MariaDB afin d'avoir une base de données qui fonctionne correctement avec LibreNMS.

Nous allons modifier le fichier de configuration de MariaDB avec la commande suivante :

```
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/65485658-86db-4174-bcf8-c974864a071a">

Nous ajoutons les lignes suivantes dans la section "[mysqld]" afin de régler certaines options de MariaDB :

```
innodb_file_per_table=1
lower_case_table_names=0
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 40 50" src="https://github.com/user-attachments/assets/0bdf3cf5-6fa7-4d3f-a6e5-33a8a8e258b4">

Nous redémarrons ensuite MariaDB afin d'appliquer les changements en exécutant les commandes suivantes :

```
systemctl enable mariadb
systemctl restart mariadb
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 41 17" src="https://github.com/user-attachments/assets/83557c3d-3704-4394-a8a2-53015641a2ec">

Nous allons maintenant créer une base de données pour LibreNMS. Pour ce faire, nous nous connectons à MariaDB avec l'utilisateur root : 

```
mysql -u root
```

Et nous exécutons les lignes SQL suivantes afin de créer la base de données et l'utilisateur associé :

```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 44 43" src="https://github.com/user-attachments/assets/43f64583-5b44-4d6f-b0a6-cfddf4c5450c">
<img width="80%" alt="Capture_decran_2024-12-04_a_19 44 52" src="https://github.com/user-attachments/assets/3ab9a059-a7aa-4bee-9c63-ce730a5d1839">
<img width="80%" alt="Capture_decran_2024-12-04_a_19 53 13" src="https://github.com/user-attachments/assets/a03361a3-1cca-4bab-8a07-50cdeefa0247">

### 2.9. Configuration de PHP-FPM

Nous allons maintenant configurer PHP-FPM pour l'utilisateur et le groupe LibreNMS.

Nous allons faire une copie du fichier de base dans un nouveau fichier appelé "librenms.conf" et nous allons ouvrir ce fichier : 
 
```
cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
nano /etc/php/8.2/fpm/pool.d/librenms.conf
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 55 19" src="https://github.com/user-attachments/assets/79058dd0-39b7-49e5-99c3-ed928b3cc652">

Nous allons modifié le fichier "librenms.conf" en apportant les modifications suivantes :

1) Remplacer la section "[www]" par "[librenms]".
2) Configurer les paramètres suivants :

```
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 57 52" src="https://github.com/user-attachments/assets/d324f82b-c6ba-43fb-9b4a-dbe156c537bb">

### 2.10. Configuration de nginx

Nous allons configurer un serveur web nginx pour pouvoir ensuite facilement utiliser l'interface graphique de LibreNMS :

Nous allons créer un Virtual Host pour LibreNMS dans un nouveau fichier en exécutant la commande suivante :

```
nano /etc/nginx/sites-enabled/librenms.vhost
```

Nous y ajoutons la configuration suivante : 

```
server {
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

``` 

<img width="80%" alt="conf_nginx" src="https://github.com/user-attachments/assets/5b3e409a-b5bb-410f-87d7-c28d928bbf88" />

Ensuite, nous supprimons la configuration par défaut de nginx pour ne conserver que celle de LibreNMS : 

```
rm /etc/nginx/sites-enabled/default
```

<img width="80%" alt="rm_default_ls" src="https://github.com/user-attachments/assets/c1bfee1a-8517-4664-99c4-4f62a4e49024" />

Et nous terminons en redémarrant nginx afin d'appliquer les changements réalisés : 

```
systemctl reload nginx
systemctl restart php8.2-fpm
```
<img width="80%" alt="start_nginx" src="https://github.com/user-attachments/assets/239a8b9b-7fc1-445d-8167-a359f77c88b8" />

### 2.11. Activation de la tabulation pour les commandes lnms

Nous allons activer la tabulation permettant de compléter les commandes lnms. Cela permet de faciliter son utilisation.

Pour ce faire, nous exécutons les commandes suivantes :

```
ln -s /opt/librenms/lnms /usr/bin/lnms
cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/
```

<img width="80%" alt="Enable_lnms" src="https://github.com/user-attachments/assets/e8df18ad-8c30-41dc-8eed-08dd5be3744a"/>

### 2.12. Configuration de snmpd 

Nous allons maintenant configurer snmpd. Le protocole SNMP est le protocole qui va permettre plus tard au serveur LibreNMS de récupérer les données auprès des nodes, ce qui nous permettra ensuite de faire du monitoring.

Nous allons créer un nouveau fichier de configuration de snmpd appelé "snmpd.conf" à partir du fichier d'exemple déjà existant, et nous allons ouvrir ce nouveau fichier : 

```
cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
nano /etc/snmp/snmpd.conf
```

Dans ce fichier, nous allons modifier le "RANDOMSTRINGGOESHERE" et allons l'appeler "monitoring".

<img width="80%" alt="config_snmpd" src="https://github.com/user-attachments/assets/cdd31927-be9d-4446-b5c3-59631ffd163b"/>

Nous ajoutons ensuite le script nécessaire pour détecter la distribution du système d'exploitation en exécutant les commandes suivantes :

```
curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro
```

<img width="80%" alt="curl_snmpd" src="https://github.com/user-attachments/assets/6bfc9654-5b48-4003-a718-03d120d8ccee" />

<img width="80%" alt="chmod_snmpd" src="https://github.com/user-attachments/assets/cb1bf914-e0ed-4a81-826b-9a019bcf3956" />

Et nous terminons en redémarrant snmpd afin d'appliquer les changements réalisés : 

```
systemctl enable snmpd
systemctl restart snmpd
```

<img width="80%" alt="restart_snmpd" src="https://github.com/user-attachments/assets/c358170f-228f-4cfe-b8f3-49b8aaeb281c" />

### 2.13. Configuration d'un Cron job

Nous allons configurer une tâche planifiée (Cron job) afin d'exécuter automatiquement les scripts de maintenance de LibreNMS, comme les vérifications régulières et la suppression de données obsolètes.

Pour ce faire, nous allons copier le fichier de configuration pour le cron dans le fichier dédié au librenms :

```
cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
```

<img width="80%" alt="cron" src="https://github.com/user-attachments/assets/7d4bef8c-303f-4e8a-ba29-ab373206fb8f" />

### 2.14. Activation du Scheduler

Nous allons activer le planificateur (Scheduler) qui est utilisé pour exécuter automatiquement les tâches régulières de LibreNMS, comme les mises à jour ou les vérifications de données.

Pour ce faire, nous allons copier les fichiers du service et du timer pour le Scheduler dans le système de la machine virtuelle en exécutant la commande suivante :

```
cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/6f27a5b8-5e59-4b2e-9d13-ff17cc6c9498">

Nous activons et démarrons ensuite le Scheduler : 

```
systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

<img width="80%" alt="enable_restart_scheduler" src="https://github.com/user-attachments/assets/fbd64d43-4332-43a7-a4f7-c5443240f34e" />

### 2.15. Configuration du Logrotate

LibreNMS génère des journaux dans le fichier "/opt/librenms/logs". Ce fichier peut devenir volumineux avec le temps.
Le fichier de configuration logrotate configure une rotation automatique des journaux, limitant leur taille et supprimant les fichiers obsolètes.

Nous allons copier le fichier de configuration pour logrotate :

```
cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
```

<img width="80%" alt="lograte" src="https://github.com/user-attachments/assets/e38c9f60-3972-42cc-a31c-f83bc319f661" />

</details>

<details>
<summary><h2>3. Installation de LibreNMS via son interface graphique</h2></summary>

### 3.1. Accéder à l'interface d'installation

Depuis un navigateur web sur notre machine virtuelle de monitoring, nous allons accéder à l'interface web de LibreNMS en allant à l'URL suivant : http://monitoring.stu24.lab/install.

### 3.2. Vérification des prérequis

Nous vérifions que nous avons tous les prérequis et cliquons sur le l'icône de base de données pour continuer.

<img width="80%" alt="preinstal_librenms" src="https://github.com/user-attachments/assets/e1053b3d-9c11-457c-a43a-a95da6986666" />

### 3.3. Connexion à la base de données

Nous allons maintenant connecter LibreNMS à la base de données que nous avons précédemment créée. Pour ce faire, nous entrons les informations de connexion suivantes : 
- **Host** : localhost
- **Port** : 3306
- **User** : librenms
- **Password** : Notre mot de passe
- **Database Name** : librenms

<img width="80%" alt="databasecreéationLibreNMS" src="https://github.com/user-attachments/assets/b59495a5-dd88-43e7-8892-4d0f358b46d9" />

Nous pouvons ensuite build la base de données.

<img width="80%" alt="build_database" src="https://github.com/user-attachments/assets/45087b83-7a1c-4c46-a0d5-d6bceda3d53c" />

### 3.4. Création de l'utilisateur administrateur

Nous allons configurer l'utilisateur administrateur qui permettra de gérer LibreNMS. Nous devons entrer le nom de l'utilisateur admin, lui attribuer un mot de passe, et indiquer une adresse e-mail.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/be701d43-e455-4aa4-b12c-b0f04cbc56a9">

Nous pouvons voir que notre utilisateur admin a correctement été créé.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/2e0dac87-b747-4d97-9340-d97afa5cd259">

### 3.5. Finalisation de l'installation

Une fois l'utilisateur admin créé, nous cliquons sur l'icône de validation.

Nous gardons les paramètres de base et cliquons sur le bouton "Finish install".

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/66fa462d-18c0-4601-8478-21671dff8019">

Nous cliquons sur le bouton "Validate install" afin de terminer l'installation de LibreNMS.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/345d4f96-13b2-4694-a7e6-ae0cbfa1fe52">

Une fois LibreNMS installé, nous arrivons sur le menu et allons pouvoir ajouter nos nodes à monitorer.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/5593a850-a26b-4e3b-bd5b-4e2a8cf1b334">

</details>

<details>
<summary><h2>4. Ajout des nodes à monitorer</h2></summary>

### 4.1. Connexion à LibreNMS

Nous nous connectons à LibreNMS avec les identifiants de l'utilisateur administrateur que nous avons précédemment créé.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/95987f40-ca4f-43ec-838a-bae9c75f81f0">

### 4.2. Ajout d'un node à monitorer

Nous allons maintenant ajouter nos hyperviseurs "hyp-stu-241" et "hyp-stu-242" qui sont les nodes que nous voulons monitorer. Pour ce faire, nous cliquons sur "Devices", puis sur "Add Device".

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/219c3589-7e7f-4fb7-a353-9dc723f0e73d">

Nous encodons les informations demandées concernant l'hyperviseur "hyp-stu-241" : 
- **Hostname or IP** : 172.16.0.24
- **SNMP Port** : 161/udp
- **Community** : public

Les autres informations sont réglées comme cela par défaut.

Nous appuyons ensuite sur le bouton "Add device" afin d'ajouter le node.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/72bb4ebe-5f2c-4c3e-8257-48decb31ff97">

Il est possible qu'un message d'erreur s'affiche indiquant que le serveur LibreNMS n'a pas pu réaliser un ping vers l'hyperviseur. Si c'est le cas, il faut vérifier que l'hyperviseur soit bien actif, et si il n'y a pas des règles de firewall qui pourrait bloquer les requêtes. 

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/0872d7de-31f2-4e70-a0ce-2f5ff6f80423">

Dans notre cas, c'est le firewall qui bloquait les requêtes. Nous avons donc été modifier les règles sur notre firewall pfSense.

Nous avons ajouter des règles de NAT afin de rediriger le trafic ICMP et UDP pour le SNMP sur une adresse accessible à l'hyperviseur.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/8c01ca3f-2055-4c6c-89b6-059af006090f">

Nous avons ajouter une règle de firewall afin de laisser passer le trafic IPv4 de notre serveur LibreNMS vers les hyperviseurs PROXMOX.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/83b845f8-d6ed-4afb-8063-493ec212d010">

Une fois ces règles ajoutées, nous réessayons d'ajouter l'hyperviseur.

Nous pouvons constater que nous rencontrons une nouvelle erreur qui est cette fois-ci liée à SNMP. Cette erreur signifie que SNMP n'est pas activé sur l'hyperviseur. 

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/300fc4bd-be92-494b-8a94-bec0e1402824">

### 4.3. Installation et configuration de SNMP sur l'hyperviseur

Nous nous connectons à notre hyperviseur et nous installons SNMP en exécutant la commande suivante : 

```
apt install snmpd
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/12a157a2-f2fb-4112-8ec9-92ff970648e9">

Nous allons ensuite configurer le fichier "/etc/snmp/snmpd.conf" afin d'ajouter les paramètres nécessaires, notamment l'accès SNMP depuis la machine de monitoring.

Nous remplaçons les lignes concernant les propriétés "agentAdress" et "rocommunity" par les lignes suivantes : 

```
agentAddress udp:161
rocommunity public default -V systemonly
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/188af689-3fe9-4309-89ef-fbcda39764be">

Nous redémarrons ensuite le service SNMPD afin d'appliquer les changements :

```
systemctl restart snmpd
```

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/e0bc3778-846f-4be5-8bd0-56a78ffd2c35">

Une fois SNMP installé sur l'hyperviseur, nous retournons sur la page d'ajout d'un node, rentrons les informations nécessaires et l'ajoutons en appuyant sur le bouton "Add device". 

Nous pouvons cette fois constater que l'hyperviseur a correctement été ajouté.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/96aededb-9129-4f9f-89a8-5165c5e56e0b">

Nous répétons ensuite les mêmes étapes pour ajouter notre deuxième hyperviseur "hyp-stu-242".

Nous pouvons finalement voir tous les nodes ajoutés. Nous pouvons maintenant monitorer nos hyperviseurs.

<img width="80%" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/07ade32a-cb8f-400f-a05b-a5c9e9654219">

</details>

</details>

<details>
<summary><h1>Synthèse SNMP</h1></summary>

## Qu'est-ce que le SNMP et à quoi sert-il ?

SNMP (Simple Network Management Protocol) est un protocole de la famille TCP/IP (et plus précisément de la couche application) qui permet la transmission et la récupération de données de gestion entre les dispositifs réseau. 

Pour le reformuler plus simplement on utilise principalement ce protocole lorsqu'on doit faire du monitoring de plusieurs dispositifs au sein de notre réseau.

Le principe de base d'SNMP dit que les systèmes de gestion de réseau sont basés sur ces éléments principaux :
* Un superviseur (manager)
* Des noeuds (nodes)
* Des agents SNMP
* MIB 
* OID SNMP

### Base de données d'informatique de gestion

Une MIB décrit la manière dont les informations sont échangés dans le système SNMP. Chaque agent SNMP possède sa propre base de données qui contient les informations concernant l'appareil qui est monitoré. Elle sert de base de données partagées entre l'agent et le gestionnaire SNMP (manager).

### OID SNMP

L'OID SNMP veut dire Object ID, son rôle est de fournir une adresse à des composants afin qu'ils soient identifiable par le système. On dit que les objets définis par une et une seule instance sont qualifiés de scalaires contrairement à ceux qui sont définis par plusieurs instances qui sont regroupés dans des tables MIB. On les appelle les tableaux.

### Community strings

Les community strings en SNMP agissent comme une forme d'authentification pour les appareils utilisant SNMPv1 et SNMPv2 entre les agents et le manager. 

On peut le voir comme une paire d'utilisateur/mot de passe qui nous permet de nous connecter à un agent SNMP.

Cependant cette méthode a été abandonnée depuis l'arrivée d'SNMPv3.

## SNMPv3

La version 3 d'SNMP est fournie avec une méthode d'authentification par user et des protocoles de chiffrage. On dit qu'elle est plus sécurisée, selon IBM la version 3 d'SNMP permet aussi de : 
* Vérifier l'intégrité des données (pour vérifier qu'elles ne soient modifiées pendant un MIM par exemple).
* Vérifier l'origine des données pour s'assurer que la demande ou la réponse provient bien de la source attendue (Authentification).
* Vérifier l'actualité des messages/la confidentialité des données pour protéger contre les MIM.

### User-Based Security Model (USM)

Depuis l'arrivée d'SNMP 3 on n'utilise plus les commmunity strings mais une méthode d'authentification par utilisateur. Dorénavant on vérifie l'agent/manager SNMP qui envoie une requête. Les managers et agents se partagent les utilisateurs et pour chaque utilisateur on a une clé définie.

Lorsque un appareil utilisant SNMP3 envoie une message, cette clé créer un hash à partir du message envoyé et cet hash sera ajouté à la fin du message pour vérifier si le destinataire est bien l'appareil attendue. Si le destinataire arrive a recrée le même hash, alors le message est qualifié de valide venant d'une source (utilisateur) authentifiée.

## SNMP Trap

SNMP Trap est un protocole data unit (PDU) qui permet à un agent de faire une requête pour notifier le manager d'un événement important.

De manière générale les traps sont caractérisée par : 
* Un élément déclencheur
* Une configuration côté périphérique
* Requêtes asynchrone

Il existe 2 types de SNMP Traps:
* **Standard/generic trap** : Elles sont définies ppar le RFC 1215, il y en a 6 : coldStart, warmStart, linkDown, linkUp, authenticationFailure et egpNeighborLoss.
* **Enterprise-specific trap** : Ce sont des traps personnalisables pour différents tâches.

## Trace Wireshark

L'objectif de cette trace est d'analyser et de comprendre les communications entre le serveur LibreNMS et les hyperviseurs, afin de vérifier la bonne collecte des données de monitoring via le protocole SNMP.

### Lancement de la trace

Afin de visualiser le trafic entre notre serveur de monitoring LibreNMS et nos 2 hyperviseurs "hyp-stu-241" et "hyp-stu-242", nous allons lancé la capture du trafic sur l'interface "ens18" de notre serveur LibreNMS qui est l'interface connectée à notre firewall pfSense.

<img src="https://github.com/user-attachments/assets/e8e7139b-c88d-45d7-8af3-4a7b3d615af0" width="80%">

### Contexte

Sur la trace Wireshark, nous allons avoir 3 adresses IPs qui vont principalement communiquer : 
- **10.24.4.1** : Serveur LibreNMS
- **172.16.0.24** : Hyperviseur "hyp-stu-241"
- **172.16.0.224** : Hyperviseur "hyp-stu-242"

### Connexion aux hyperviseurs

Le serveur LibreNMS va d'abord utiliser le protocole ICMP pour envoyer des pings aux hyperviseurs. L'utilisation d'ICMP permet de s'assurer que les hyperviseurs sont joignables avant de tenter toute communication SNMP. Une absence de réponse ICMP pourrait indiquer un problème réseau ou un hyperviseur hors ligne.

<img src="https://github.com/user-attachments/assets/794c2a09-e030-4de0-97de-8839c2c6d9f3" width="80%">

### Récupération des données de monitoring

Si la connexion est correctement établie, le serveur LibreNMS va commencer à envoyer des paquets via le protocole SNMP sur le port 161 afin de récupérer les informations de monitoring auprès des hyperviseurs. Le serveur LibreNMS va faire un certain nombre de requêtes afin de récupérer les différentes métriques de monitoring des hyperviseurs (utilisation du CPU, de la RAM, du stockage, etc).

Nous pouvons ici observer qu'il y a 3 types de requêtes/réponses : 
- **get-request** : Le serveur LibreNMS interroge l'hyperviseur pour un ou plusieurs OIDs en particulier (par exemple : l'utilisation du CPU ou de la RAM).
- **getBulkRequest** : Le serveur LibreNMS interroge l'hyperviseur pour plusieurs sous-OIDs faisant partie d'une même table ou d'une même séquence (par exemple : toutes les interfaces réseau).
- **get-response** : L'hyperviseur répond au serveur LibreNMS avec la valeur correspondant à l'OID demandé.

Le ou les numéros visibles tout à droite de chaque ligne correspondent chacun à un numéro d'OID.

<img src="https://github.com/user-attachments/assets/987c8029-5b14-4ddd-ba59-a2f0b252df21" width="80%">
<img src="https://github.com/user-attachments/assets/ffc88349-2112-41c2-add9-f7564dce09f5" width="80%">

### Exemple

Aux lignes 119 et 120, le serveur LibreNMS demande à l'hyperviseur "hyp-stu-241" les données pour l'OID de numéro "1.3.6.1.4.1.2021.11" (cet OID est spécifique aux statistiques sur l'utilisation du CPU). Le serveur LibreNMS effectue ici une **getBulkRequest** afin de récupérer les données pour tous les sous-OIDs de l'OID demandé. 

Voici les sous-OIDs de l'OID de numéro "1.3.6.1.4.1.2021.11" : 
- **1.3.6.1.4.1.2021.11.9** : temps utilisateur
- **1.3.6.1.4.1.2021.11.10** : temps système
- **1.3.6.1.4.1.2021.11.11** : temps inactif

L'hyperviseur répond ensuite au serveur LibreNMS en lui renvoyant les données correspondantes à l'OID demandé. 

<img src="https://github.com/user-attachments/assets/20e3f2fc-92c5-4d3f-9c24-c6cd3a6ea249" width="80%">

</details>

# Bibliographie

Voici les différentes sources que nous avons utilisé pour nous documenter et pour réaliser ce Labo : 

- LibreNMS. (s. d.). Installing LibreNMS - LibreNMS Docs. https://docs.librenms.org/Installation/Install-LibreNMS/#enable-lnms-command-completion
- SNMP Proxmox - Esia Wiki. (s. d.). https://wiki.esia-sa.com/snmp/snmp_proxmox
- Qu’est-ce que le protocole SNMP (Simple Network Management Protocol) ? Est-elle sécurisée ? | Fortinet. (s. d.). Fortinet. https://www.fortinet.com/fr/resources/cyberglossary/simple-network-management-protocol#:~:text=SNMP%20permet%20aux%20administrateurs%20de,plus%20efficacement%20dans%20le%20r%C3%A9seau.
- Contributeurs aux projets Wikimedia. (2024, 11 juillet). Simple network Management protocol. https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol
- AIX 7.3. (s. d.). https://www.ibm.com/docs/fr/aix/7.3?topic=management-snmpv3
- What is an “SNMP Community String” ? | PRTG. (s. d.). https://www.paessler.com/it-explained/what-is-an-snmp-community-string
