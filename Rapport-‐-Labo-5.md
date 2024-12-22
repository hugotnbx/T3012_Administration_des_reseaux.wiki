# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte
Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 5 du cours T3012 - Administration des réseaux (Pratique).

# 1. Procédure

## Procédure d'installation d'une VM Debian 12 pour le monitoring

Cette procédure décrit comment installer et configurer une machine virtuelle Debian 12 dédiée au monitoring. Vous trouverez ci-dessous les étapes à suivre et comment résoudre un problème courant lors de l'installation des packages.

### 1.1 Installation de la VM Debian 12

Pour installer une VM Debian 12, suivez les instructions de la page suivante : [Instalations de Debian 12](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-du-syst%C3%A8me-d'exploitation-d'une-machine-virtuelle)

### 1.2. Résolution du problème avec apt
Lors de l'installation des packages, vous pourriez rencontrer l'erreur suivante :

![Capture_decran_2024-12-04_180356](https://github.com/user-attachments/assets/16e223dd-4113-4c47-acf5-c6f1e42538af)

### 1.3. Solution  

Pour résoudre ce problème, vous devez modifier le fichier de sources APT afin d'ajouter les dépôts nécessaires.

Ouvrez le fichier /etc/apt/sources.list avec la commande : 

```sudo nano /etc/apt/sources.list```

Ajoutez les lignes suivante : 

```
deb http://deb.debian.org/debian bookworm main contrib non-free
deb http://security.debian.org/debian-security bookworm-security main contrib non-free
deb http://deb.debian.org/debian bookworm-updates main contrib non-free
```

![Capture d'écran 2024-12-04 181532](https://github.com/user-attachments/assets/3518b866-4c94-4d53-9d28-f6138749d739)

### 1.4. Installation des packages requis
Une fois les sources configurées, exécutez la commande suivante pour installer les packages nécessaires au monitoring.
``` 
apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois
```

### 1.5. Ajout du User librenms

Ajoutez un utilisateur dédié à LibreNMS en utilisant la commande suivante :

```useradd librenms -d /opt/librenms -M -r -s "$(which bash)"```

![Capture d'écran 2024-12-04 194948](https://github.com/user-attachments/assets/6de65696-d221-4441-af94-59d9b6e26eca)

### 1.6. Installation de LibreNMS 

Clonez le dépôt Git de LibreNMS dans le répertoire /opt à l'aide des commandes suivantes :

```
cd /opt
git clone https://github.com/librenms/librenms.git
```
<img width="719" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/75a1a314-6a5e-4189-864d-93cb23078516">

### 1.7. Ajout des permissions

Configurez les permissions nécessaires pour garantir que LibreNMS peut accéder et gérer ses fichiers correctement :

```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
<img width="1286" alt="Capture_decran_2024-12-04_a_19 21 18" src="https://github.com/user-attachments/assets/73a72516-9d09-4c3b-8d01-dbc7c2fac530">

### 1.8. Installations des dépendance PHP

Installez les dépendances PHP requises pour LibreNMS en exécutant les commandes suivantes sous l'utilisateur librenms :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
```

<img width="342" alt="Capture_decran_2024-12-04_a_19 24 23" src="https://github.com/user-attachments/assets/94c37f0c-0103-4047-82b9-fc9e3294705c">

<img width="691" alt="Capture_decran_2024-12-04_a_19 23 33" src="https://github.com/user-attachments/assets/e7262911-5291-41d3-9791-b79b1f0b0235">


### 1.9. Configuration du fuseau horaire

Pour garantir que toutes les opérations liées à la date et à l'heure utilisent le fuseau horaire correct, configurez le système et mettez à jour les fichiers de configuration PHP.

Étape 1 : Modifier les fichiers de configuration PHP
Éditez les fichiers suivants avec les commandes ci-dessous :
```
nano /etc/php/8.2/fpm/php.ini
nano /etc/php/8.2/cli/php.ini
```
Ajoutez ou modifiez la ligne suivante dans chaque fichier :
`date.timezone = Europe/Brussels`

Étape 2 : Configurer le fuseau horaire de la machine
Exécutez la commande suivante pour définir le fuseau horaire système sur Europe/Brussels :

```timedatectl set-timezone Europe/Brussels```


<img width="503" alt="Capture_decran_2024-12-04_a_19 33 43" src="https://github.com/user-attachments/assets/f843f5cc-20bc-48af-ad87-8f19e59a4f64">


<img width="502" alt="Capture_decran_2024-12-04_a_19 34 54" src="https://github.com/user-attachments/assets/79c61b93-2854-4a00-b5c0-a171e1877b50">


<img width="612" alt="Capture_decran_2024-12-04_a_19 37 08" src="https://github.com/user-attachments/assets/602fe312-6f75-415d-a3c3-4e06ca6a9623">


<img width="581" alt="Capture_decran_2024-12-04_a_19 32 16" src="https://github.com/user-attachments/assets/7c079014-0579-4878-b63c-d73d0663460a">


### 1.10. Configuration de MariaDB

Cette section explique comment configurer MariaDB pour qu'elle fonctionne correctement avec LibreNMS.

Étape 1 : Modifier le fichier de configuration MariaDB
Ouvrez le fichier de configuration MariaDB avec la commande suivante :

```nano /etc/mysql/mariadb.conf.d/50-server.cnf```

![Capture d'écran 2024-12-04 215059](https://github.com/user-attachments/assets/65485658-86db-4174-bcf8-c974864a071a)


Ajoutez les lignes suivantes dans le fichier pour activer les options nécessaires :

```
innodb_file_per_table=1
lower_case_table_names=0
```

<img width="465" alt="Capture_decran_2024-12-04_a_19 40 50" src="https://github.com/user-attachments/assets/0bdf3cf5-6fa7-4d3f-a6e5-33a8a8e258b4">


Étape 2 : Redémarrer MariaDB
Appliquez les modifications en redémarrant MariaDB avec les commandes suivantes :
```
systemctl enable mariadb
systemctl restart mariadb
```
<img width="1154" alt="Capture_decran_2024-12-04_a_19 41 17" src="https://github.com/user-attachments/assets/83557c3d-3704-4394-a8a2-53015641a2ec">

Étape 3 : Créer une base de données LibreNMS
Connectez-vous à MariaDB en tant que root :

```mysql -u root```


Exécutez les commandes SQL suivantes pour créer la base de données et l'utilisateur associé :

```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
```
<img width="905" alt="Capture_decran_2024-12-04_a_19 44 43" src="https://github.com/user-attachments/assets/43f64583-5b44-4d6f-b0a6-cfddf4c5450c">
<img width="916" alt="Capture_decran_2024-12-04_a_19 44 52" src="https://github.com/user-attachments/assets/3ab9a059-a7aa-4bee-9c63-ce730a5d1839">
<img width="826" alt="Capture_decran_2024-12-04_a_19 53 13" src="https://github.com/user-attachments/assets/a03361a3-1cca-4bab-8a07-50cdeefa0247">

### 1.11. Configuration de PHP-FPM

Cette section explique comment configurer PHP-FPM pour l'utilisateur et le groupe LibreNMS.

Étape 1 : Copier et modifier le fichier de configuration
Exécutez les commandes suivantes :
 
```
cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
nano /etc/php/8.2/fpm/pool.d/librenms.conf
```
<img width="1095" alt="Capture_decran_2024-12-04_a_19 55 19" src="https://github.com/user-attachments/assets/79058dd0-39b7-49e5-99c3-ed928b3cc652">

Étape 2 : Modifier le fichier de configuration
Dans le fichier ouvert, apportez les modifications suivantes :

* Remplacez [www] par [librenms].
* Configurez les paramètres suivants :
> ``user = librenms``

> ``group = librenms``

> ``listen = /run/php-fpm-librenms.sock``


<img width="1512" alt="Capture_decran_2024-12-04_a_19 56 33" src="https://github.com/user-attachments/assets/37ec5be2-3f97-4585-87d1-9e73a1bb8a6c">

<img width="1512" alt="Capture_decran_2024-12-04_a_19 57 52" src="https://github.com/user-attachments/assets/d324f82b-c6ba-43fb-9b4a-dbe156c537bb">

### 1.12. Configuration du service Nginx pour LibreNMS

Cette section décrit comment configurer une interface graphique pour faciliter l'utilisation de l'outil LibreNMS :

Tout d'abord, il est nécessaire de créer un vhost pour LibreNMS dans le fichier suivant :

```nano /etc/nginx/sites-enabled/librenms.vhost```

Ajoutez-y les configurations suivantes : 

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

<img width="1511" alt="conf_nginx" src="https://github.com/user-attachments/assets/5b3e409a-b5bb-410f-87d7-c28d928bbf88" />



Ensuite, supprimez la configuration par défaut de Nginx pour ne conserver que celle de LibreNMS : 

```
rm /etc/nginx/sites-enabled/default
```

<img width="1025" alt="rm_default_ls" src="https://github.com/user-attachments/assets/c1bfee1a-8517-4664-99c4-4f62a4e49024" />

Enfin, démarrez les services Nginx et PHP-FPM :

```
systemctl reload nginx
systemctl restart php8.2-fpm
```
<img width="1025" alt="start_nginx" src="https://github.com/user-attachments/assets/239a8b9b-7fc1-445d-8167-a359f77c88b8" />

### 1.13. Enable lnms

Pour activer la commande lnms, exécutez les commandes suivantes :

```
ln -s /opt/librenms/lnms /usr/bin/lnms
cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/
```

<img width="1044" alt="Enable_lnms" src="https://github.com/user-attachments/assets/e8df18ad-8c30-41dc-8eed-08dd5be3744a" />

Cela permet de créer un lien symbolique vers l'exécutable lnms et de configurer la complétion automatique pour le terminal, facilitant ainsi son utilisation.


### 1.14. Configurer snmpd 

La configuration de SNMPD consiste à modifier le fichier snmpd.conf afin de personnaliser la communauté SNMP avec une chaîne de caractères de votre choix.

Commencez par copier et éditer le fichier de configuration :

```
cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
nano /etc/snmp/snmpd.conf
```


<img width="987" alt="config_snmpd" src="https://github.com/user-attachments/assets/cdd31927-be9d-4446-b5c3-59631ffd163b" />


Ajoutez ensuite le script nécessaire pour détecter la distribution du système d'exploitation :

```
curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro
```

<img width="911" alt="curl_snmpd" src="https://github.com/user-attachments/assets/6bfc9654-5b48-4003-a718-03d120d8ccee" />

<img width="422" alt="chmod_snmpd" src="https://github.com/user-attachments/assets/cb1bf914-e0ed-4a81-826b-9a019bcf3956" />

Enfin, activez et redémarrez le service SNMPD pour appliquer les modifications :

```
systemctl enable snmpd
systemctl restart snmpd
```

<img width="1512" alt="restart_snmpd" src="https://github.com/user-attachments/assets/c358170f-228f-4cfe-b8f3-49b8aaeb281c" />



### 1.15.  Configurer la tâche planifiée (Cron job)

Copiez le fichier de configuration pour le cron :

```
cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
```

<img width="975" alt="cron" src="https://github.com/user-attachments/assets/7d4bef8c-303f-4e8a-ba29-ab373206fb8f" />


Cette commande configure une tâche planifiée (cron job) pour exécuter automatiquement les scripts de maintenance de LibreNMS, comme les vérifications régulières, la suppression de données obsolètes, etc.

### 1.16. Activer le planificateur (Scheduler)

Le planificateur (scheduler) est utilisé pour exécuter automatiquement les tâches régulières de LibreNMS, comme les mises à jour ou les vérifications de données.

Copiez les fichiers du service et du timer pour le planificateur :

```
cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/
```

![Capture d'écran 2024-12-22 164331](https://github.com/user-attachments/assets/6f27a5b8-5e59-4b2e-9d13-ff17cc6c9498)


Activez et démarrez le timer du planificateur :

```
systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

<img width="1512" alt="enable_restart_scheduler" src="https://github.com/user-attachments/assets/fbd64d43-4332-43a7-a4f7-c5443240f34e" />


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

### 2.4. Création de l'utilisateur administrateur

Configurez l'utilisateur administrateur pour gérer LibreNMS. Renseignez un nom d'utilisateur, une adresse e-mail et un mot de passe.

![admin_installation](https://github.com/user-attachments/assets/be701d43-e455-4aa4-b12c-b0f04cbc56a9)

### 2.5. Finalisation de l'installation

Une fois toutes les étapes complétées, terminez l'installation pour commencer à utiliser LibreNMS.

![Finish_install_librenms](https://github.com/user-attachments/assets/66fa462d-18c0-4601-8478-21671dff8019)


## 3. Ajout des serveur Windows dans le monitoring






# Bibliographie

- https://docs.librenms.org/Installation/Install-LibreNMS/#enable-lnms-command-completion
- https://wiki.esia-sa.com/snmp/snmp_proxmox
