# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte
Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 5 du cours T3012 - Administration des réseaux (Pratique).

# 0. Procédure

## Procédure d'installation d'une VM Debian 12 pour le monitoring

Cette procédure décrit comment installer et configurer une machine virtuelle Debian 12 dédiée au monitoring. Vous trouverez ci-dessous les étapes à suivre et comment résoudre un problème courant lors de l'installation des packages.

### 0.1 Installation de la VM Debian 12
Pour installer une VM Debian 12, suivez les instructions de la page suivante : [Instalations de Debian 12](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-du-syst%C3%A8me-d'exploitation-d'une-machine-virtuelle)

### 0.2. Résolution du problème avec apt
Lors de l'installation des packages, vous pourriez rencontrer l'erreur suivante :

![Capture_decran_2024-12-04_180356](https://github.com/user-attachments/assets/16e223dd-4113-4c47-acf5-c6f1e42538af)

### 0.3. Solution : Pour résoudre ce problème, vous devez modifier le fichier de sources APT afin d'ajouter les dépôts nécessaires.

Étapes :
Ouvrez le fichier /etc/apt/sources.list avec la commande : ```sudo nano /etc/apt/sources.list```
Ajoutez les lignes suivante :

![Capture d'écran 2024-12-04 181532](https://github.com/user-attachments/assets/3518b866-4c94-4d53-9d28-f6138749d739)

### 0.4. Installation des packages requis
Une fois les sources configurées, exécutez la commande suivante pour installer les packages nécessaires au monitoring.
``` 
apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois
```

### 0.5. Ajout du User librenms

Ajoutez un utilisateur dédié à LibreNMS en utilisant la commande suivante :

```useradd librenms -d /opt/librenms -M -r -s "$(which bash)"```

![Capture d'écran 2024-12-04 194948](https://github.com/user-attachments/assets/6de65696-d221-4441-af94-59d9b6e26eca)

### 0.6. Installation de LibreNMS 

Clonez le dépôt Git de LibreNMS dans le répertoire /opt à l'aide des commandes suivantes :

```
cd /opt
git clone https://github.com/librenms/librenms.git
```
<img width="719" alt="Capture_decran_2024-12-04_a_19 18 38" src="https://github.com/user-attachments/assets/75a1a314-6a5e-4189-864d-93cb23078516">

### 0.7. Ajout des permissions

Configurez les permissions nécessaires pour garantir que LibreNMS peut accéder et gérer ses fichiers correctement :

```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
<img width="1286" alt="Capture_decran_2024-12-04_a_19 21 18" src="https://github.com/user-attachments/assets/73a72516-9d09-4c3b-8d01-dbc7c2fac530">

### 0.8. Installations des dépendance PHP

Installez les dépendances PHP requises pour LibreNMS en exécutant les commandes suivantes sous l'utilisateur librenms :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
```

<img width="342" alt="Capture_decran_2024-12-04_a_19 24 23" src="https://github.com/user-attachments/assets/94c37f0c-0103-4047-82b9-fc9e3294705c">

<img width="691" alt="Capture_decran_2024-12-04_a_19 23 33" src="https://github.com/user-attachments/assets/e7262911-5291-41d3-9791-b79b1f0b0235">


### 00.9. Configuration du fuseau horaire

Configurez le fuseau horaire sur Europe/Brussels pour la machine et mettez-le à jour dans les fichiers de configuration PHP.

Configurer le fuseau horaire de la machine

timedatectl set-timezone Europe/Brussels

Ajoutez ou modifiez la ligne suivante dans les fichiers php.ini :

ini
Copier le code
date.timezone = Europe/Brussels
Pour cela, éditez les fichiers suivants :

bash
Copier le code
nano /etc/php/8.2/fpm/php.ini
nano /etc/php/8.2/cli/php.ini
```
nano /etc/php/8.2/fpm/php.ini
nano /etc/php/8.2/cli/php.ini
```

<img width="503" alt="Capture_decran_2024-12-04_a_19 33 43" src="https://github.com/user-attachments/assets/f843f5cc-20bc-48af-ad87-8f19e59a4f64">

<img width="502" alt="Capture_decran_2024-12-04_a_19 34 54" src="https://github.com/user-attachments/assets/79c61b93-2854-4a00-b5c0-a171e1877b50">

<img width="612" alt="Capture_decran_2024-12-04_a_19 37 08" src="https://github.com/user-attachments/assets/602fe312-6f75-415d-a3c3-4e06ca6a9623">


## 1. Ajout des serveur Windows dans le monitoring
