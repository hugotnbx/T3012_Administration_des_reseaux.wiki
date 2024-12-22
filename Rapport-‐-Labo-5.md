# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte
Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 5 du cours T3012 - Administration des réseaux (Pratique).

# Procédure

## 0. Prérequis 
_Les configurations suivantes sont réalisées dans la continuité du [Labo 3](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Rapport-%E2%80%90-Labo-3)._

Pour réaliser le Labo 5, il est nécessaire d'avoir nos 2 hyperviseurs "hyp-stu-241" et "hyp-stu-242" actifs et joignables.

## 1. Création et configuration d'une nouvelle machine virtuelle 

### 1.1. Création de la machine virtuelle

Nous avons créé la machine virtuelle qui servira de serveur de monitoring LibreNMS en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Cr%C3%A9ation-d'une-machine-virtuelle-dans-Proxmox).

### 1.2. Configuration de la machine virtuelle

Nous avons installé le système d'exploitation de la machine virtuelle en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-du-syst%C3%A8me-d'exploitation-d'une-machine-virtuelle).

## 2. Configuration d'un serveur de monitoring LibreNMS

### 2.1. Mise à jour des packages actuels

Nous allons commencer par mettre les packages actuels à jour. Pour ce faire, nous allons utiliser la commande suivante : 

```
apt update
```

Il est possible de rencontrer l'erreur visible sur l'image ci-dessous lors de la mise à jour des packages.

![Capture_decran_2024-12-04_180356](https://github.com/user-attachments/assets/16e223dd-4113-4c47-acf5-c6f1e42538af)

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

![Capture d'écran 2024-12-04 181532](https://github.com/user-attachments/assets/3518b866-4c94-4d53-9d28-f6138749d739)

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

![Capture d'écran 2024-12-04 194948](https://github.com/user-attachments/assets/6de65696-d221-4441-af94-59d9b6e26eca)

### 2.4. Téléchargement de LibreNMS 

Nous allons ensuite cloner le dépôt Git de LibreNMS dans le répertoire "/opt" en exécutant les commandes suivantes :

```
cd /opt
git clone https://github.com/librenms/librenms.git
```
<img width="719" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/75a1a314-6a5e-4189-864d-93cb23078516">

### 2.5. Configuration des permissions

Nous configurons les permissions nécessaires afin de garantir que LibreNMS puisse accéder et gérer les fichiers correctement :

```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
<img width="1286" alt="Capture_decran_2024-12-04_a_19 21 18" src="https://github.com/user-attachments/assets/73a72516-9d09-4c3b-8d01-dbc7c2fac530">

### 2.6. Installation des dépendances PHP

Nous installons les dépendances PHP requises pour LibreNMS en exécutant les commandes suivantes sous l'utilisateur "librenms" :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
```

<img width="342" alt="Capture_decran_2024-12-04_a_19 24 23" src="https://github.com/user-attachments/assets/94c37f0c-0103-4047-82b9-fc9e3294705c">

<img width="691" alt="Capture_decran_2024-12-04_a_19 23 33" src="https://github.com/user-attachments/assets/e7262911-5291-41d3-9791-b79b1f0b0235">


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
_Il ne faut pas oublier d'enlever le ";" qui se trouve devant afin de décommenter la ligne._

<img width="80%" alt="Capture_decran_2024-12-04_a_19 32 16" src="https://github.com/user-attachments/assets/7c079014-0579-4878-b63c-d73d0663460a">

### 2.8. Configuration de MariaDB

Nous allons maintenant configurer MariaDB afin d'avoir une base de données qui fonctionne correctement avec LibreNMS.

Nous allons modifier le fichier de configuration de MariaDB avec la commande suivante :

```
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

![Capture d'écran 2024-12-04 215059](https://github.com/user-attachments/assets/65485658-86db-4174-bcf8-c974864a071a)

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

<img width="905" alt="Capture_decran_2024-12-04_a_19 44 43" src="https://github.com/user-attachments/assets/43f64583-5b44-4d6f-b0a6-cfddf4c5450c">
<img width="916" alt="Capture_decran_2024-12-04_a_19 44 52" src="https://github.com/user-attachments/assets/3ab9a059-a7aa-4bee-9c63-ce730a5d1839">
<img width="826" alt="Capture_decran_2024-12-04_a_19 53 13" src="https://github.com/user-attachments/assets/a03361a3-1cca-4bab-8a07-50cdeefa0247">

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

<img width="80%" alt="config_snmpd" src="https://github.com/user-attachments/assets/cdd31927-be9d-4446-b5c3-59631ffd163b"/>

Dans ce fichier, nous allons modifier le "RANDOMSTRINGGOESHERE" et allons l'appeler "monitoring".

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

![Capture d'écran 2024-12-22 164331](https://github.com/user-attachments/assets/6f27a5b8-5e59-4b2e-9d13-ff17cc6c9498)

Nous activons et démarrons ensuite le Scheduler : 

```
systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

<img width="80%" alt="enable_restart_scheduler" src="https://github.com/user-attachments/assets/fbd64d43-4332-43a7-a4f7-c5443240f34e" />

### 1.17. Configurer la rotation des journaux (Logrotate)

Copiez le fichier de configuration pour logrotate :

```
cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
```

<img width="1246" alt="lograte" src="https://github.com/user-attachments/assets/e38c9f60-3972-42cc-a31c-f83bc319f661" />


LibreNMS génère des journaux dans /opt/librenms/logs. Ces fichiers peuvent devenir volumineux avec le temps.
Le fichier de configuration logrotate configure une rotation automatique des journaux, limitant leur taille et supprimant les fichiers obsolètes.
Une fois copié, logrotate gérera automatiquement les journaux selon les règles définies. Aucune autre action n'est nécessaire.


## 2. Installations de LibreNMS sur le Web

### 2.1. Accéder à l'interface d'installation

Depuis un navigateur web sur la machine de monitoring, accédez à l'URL suivante :
```http://monitoring.stu24.lab/install/check```
Vous serez redirigé vers l'interface d'installation de LibreNMS.

### 2.2. Vérification des prérequis

La première étape consiste en une vérification des prérequis pour l'installation. Assurez-vous que toutes les conditions sont remplies avant de continuer.

<img width="1510" alt="preinstal_librenms" src="https://github.com/user-attachments/assets/e1053b3d-9c11-457c-a43a-a95da6986666" />

### 2.3. Configuration de la base de données
Dans cette étape, liez LibreNMS à la base de données créée précédemment. Renseignez les informations d'accès (hôte, nom de la base, utilisateur, mot de passe).

<img width="847" alt="databasecreéationLibreNMS" src="https://github.com/user-attachments/assets/b59495a5-dd88-43e7-8892-4d0f358b46d9" />
<img width="1085" alt="build_database" src="https://github.com/user-attachments/assets/45087b83-7a1c-4c46-a0d5-d6bceda3d53c" />


### 2.4. Création de l'utilisateur administrateur

Configurez l'utilisateur administrateur pour gérer LibreNMS. Renseignez un nom d'utilisateur, une adresse e-mail et un mot de passe.

![admin_installation](https://github.com/user-attachments/assets/be701d43-e455-4aa4-b12c-b0f04cbc56a9)
![admin_created](https://github.com/user-attachments/assets/2e0dac87-b747-4d97-9340-d97afa5cd259)


### 2.5. Finalisation de l'installation

Une fois toutes les étapes complétées, terminez l'installation pour commencer à utiliser LibreNMS.

![validate_install](https://github.com/user-attachments/assets/345d4f96-13b2-4694-a7e6-ae0cbfa1fe52)
![Finish_install_librenms](https://github.com/user-attachments/assets/66fa462d-18c0-4601-8478-21671dff8019)



### Je sais pas 

![database_configuration](https://github.com/user-attachments/assets/90ecb0ea-2242-43bf-8380-d7f32b77c3d2)

## 3. Ajout des serveurs Windows au monitoring

### 3.1. Connexion à LibreNMS

Connectez-vous à LibreNMS avec les identifiants de l'utilisateur administrateur.

![login_libreNMS](https://github.com/user-attachments/assets/95987f40-ca4f-43ec-838a-bae9c75f81f0)

### 3.2. Ajout des dispositifs

Rendez-vous dans le menu Devices > Add Device pour ajouter les serveurs à surveiller.

![add_devices](https://github.com/user-attachments/assets/219c3589-7e7f-4fb7-a353-9dc723f0e73d)

### 3.3. Configuration des hyperviseurs

Une fois sur la page d'ajout, fournissez les informations nécessaires concernant les hyperviseurs à monitorer (adresse IP, communauté SNMP, etc.).

![add_devices](https://github.com/user-attachments/assets/72bb4ebe-5f2c-4c3e-8257-48decb31ff97)

### 3.4. Erreur de ping

Si un message d'erreur s'affiche indiquant que l’hyperviseur est inaccessible via le ping :

![no_ping](https://github.com/user-attachments/assets/1b77ad05-73c3-4a1e-b5c6-a722ed76b280)

Cela est dû au fait que le pare-feu bloque encore la communication entre la machine de monitoring et l’hyperviseur.

### 3.5. Modification des règles du pare-feu

* Côté pare-feu de l’hyperviseur :

Modifiez les listes de contrôle d'accès (ACL) pour autoriser le trafic ICMP (ping) et UDP/161 (port SNMP) depuis la machine de monitoring.

![firewall_management](https://github.com/user-attachments/assets/8c01ca3f-2055-4c6c-89b6-059af006090f)


* Côté machine de monitoring :

Configurez également le pare-feu pour permettre l'interaction avec l’hyperviseur.

![firewall_monitoring](https://github.com/user-attachments/assets/83b845f8-d6ed-4afb-8063-493ec212d010)


### 3.6. Erreur liée à SNMP
Après avoir corrigé les règles du pare-feu, si vous obtenez une erreur liée à SNMP :

![SNMPD_error](https://github.com/user-attachments/assets/6294b35b-4bb6-44d7-9a4d-bc905b9bc02b)

Cela signifie que le service SNMP n’est pas activé sur l’hyperviseur.

### 3.7. Installation et configuration de SNMP

* Connectez-vous à l’hyperviseur et installez SNMPD avec la commande :

![install_snmpd](https://github.com/user-attachments/assets/12a157a2-f2fb-4112-8ec9-92ff970648e9)

* Configurez le fichier /etc/snmp/snmpd.conf pour ajouter les paramètres nécessaires, notamment l'accès SNMP depuis la machine de monitoring.

Ajoutez ou modifiez les deux lignes suivantes :

> agentAddress udp:161
> rocommunity public default -V systemonly

![configurations_snmpd](https://github.com/user-attachments/assets/188af689-3fe9-4309-89ef-fbcda39764be)


* Redémarrez le service SNMPD pour appliquer les changements :

![restart_snmpd](https://github.com/user-attachments/assets/e0bc3778-846f-4be5-8bd0-56a78ffd2c35)

### 3.8. Finalisation
Retournez sur la machine de monitoring, fournissez les informations nécessaires dans LibreNMS pour connecter l’hyperviseur, et ajoutez-le.

![add_device](https://github.com/user-attachments/assets/d162602d-c32b-4abe-9c91-edfb8b9fa465)


### 3.9. Vérification et répétition
Une fois l’hyperviseur correctement ajouté, répétez les mêmes étapes pour le second hyperviseur.

![resultat_dashboard](https://github.com/user-attachments/assets/07ade32a-cb8f-400f-a05b-a5c9e9654219)


# Bibliographie

- https://docs.librenms.org/Installation/Install-LibreNMS/#enable-lnms-command-completion
- https://wiki.esia-sa.com/snmp/snmp_proxmox
