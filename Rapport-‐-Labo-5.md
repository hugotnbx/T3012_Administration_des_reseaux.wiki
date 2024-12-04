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

## 1. Ajout des serveur Windows dans le monitoring
