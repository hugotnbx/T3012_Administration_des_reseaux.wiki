# Contexte

Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 1 du cours T3012 - Administration des réseaux (Pratique).

# Procédure

## 1. Connexion sur l'interface graphique de l'hyperviseur Proxmox

Pour commencer ce Labo, on se connecte via un navigateur web à l'interface graphique de [l'hyperviseur Proxmox n°2](https://hyp-02.lssystem.be/#v1:0:=node%2Fhyp-02:4:::::::).

**Paramètres de connexion :** 
* Identifiant : stu24
* Mot de passe : Notre mot de passe ("Test1234" à la première connexion)
* Serveur d'authentification : Proxmox VE

![Capture d'écran 2024-10-21 081922](https://github.com/user-attachments/assets/fb5426db-dde9-418d-bbed-d9d646008fc6)

Après la connexion, il est possible d'avoir un message d'avertissement qui dit que nous n'avons pas d'abonnement valide. C'est normal, il faut juste appuyer sur OK et ne pas s'en occuper. 

![Capture d'écran 2024-10-21 082037](https://github.com/user-attachments/assets/54533fab-7eba-454b-be42-13a430c844a8)

## 2. Lancement de la machine virtuelle 

Une fois connecté, on peut trouver la machine virtuelle hyp-stu-241 (machine virtuelle du groupe n°24 pour le Labo 1) dans l'hyperviseur n°2. En cliquant dessus, dans l'onglet "Console", on peut appuyer sur le bouton "Start Now" pour démarrer la machine virtuelle.

![Capture d'écran 2024-10-21 083558](https://github.com/user-attachments/assets/2c141355-28f9-4536-8105-71594a5af264)

## 3. Installation de Proxmox

Pour pouvoir utiliser un hyperviseur Proxmox sur lequel nous pourrons ensuite créer nos propres machines virtuelles, il faut d'abord l'installer. Nous allons le faire via le GUI.

Voici les différentes étapes d'installation à suivre : 

1) Choisir l'installation avec GUI.

![Capture d'écran 2024-10-21 145332](https://github.com/user-attachments/assets/6466cf2e-66be-4e5b-820f-68a09bbe250e)

2) Accepter la licence.

![Capture d'écran 2024-10-21 145408](https://github.com/user-attachments/assets/b01bc422-f384-43d5-b250-151326d07a71)

3) Choisir le disque de 8 Go.

![Capture d'écran 2024-10-21 145450](https://github.com/user-attachments/assets/6af50590-6f99-4c9d-a6cb-8c00e467d035)

4) Choisir les informations de location : 
* Country : Belgium
* Time zone : Europe/Brussels
* Keyboard layout : Belgium-French 

![Capture d'écran 2024-10-21 145522](https://github.com/user-attachments/assets/ef3a2759-b031-4bfe-89aa-0028d6e033e7)

5) Choisir un mot de passe et préciser une adresse mail pour les éventuels alertes importantes.

![Capture d'écran 2024-10-21 145651](https://github.com/user-attachments/assets/47fd0bc4-6e50-4352-b304-2dee4fe554ee)

6) Réaliser la configuration IP : 
* Management Interface : enp6s18 
* Hostname (FQDN) : hyp-stu-241.ephec.lab
* IP Address: 172.16.0.24/24
* Gateway : 172.16.0.1
* DNS Server : 1.1.1.1

_Attention : il faut bien faire attention de choisir l'interface connecté au Bridge "mgmt". Il faut donc choisir le "enp6s" dont la MAC adresse correspond à celle du Bridge "mgmt". Les MAC adresses des Bridges sont visibles dans l'onglet "Hardware" de la machine virtuelle._

![Capture d'écran 2024-10-21 150326](https://github.com/user-attachments/assets/f5667d2f-2c1c-4357-b2aa-5977a6a6fafc)

7) Après avoir vérifier les informations de configuration via le tableau, appuyer sur le bouton "Install" pour finaliser l'installation de Proxmox.

![Capture d'écran 2024-10-21 150336](https://github.com/user-attachments/assets/b5c1242f-6e19-4ae2-9ba1-0e7841298b14)

8) Il est possible qu'un message d'avertissement concernant un faible espace de stockage apparaisse, il ne faut pas en tenir compte et appuyer sur OK.

![Capture d'écran 2024-10-21 150416](https://github.com/user-attachments/assets/a1e2ff1c-bbcf-4652-a60e-2b045d9db6f0)

## 4. Connexion à la machine virtuelle

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe

Une fois connecté, on peut se rendre sur l'interface graphique de Proxmox via l'adresse IP de la machine virtuelle dans un navigateur web. Pour notre groupe, nous irons donc à l'adresse https://172.16.0.24:8006. Pour se faire, nous devons nous connecter à distance via une machine qui se trouve dans le LAN du laboratoire (eduroam). 

![Capture d'écran 2024-10-21 084507](https://github.com/user-attachments/assets/0eaee667-8645-4692-b257-5ff8a6a7615f)

## 5. Connexion RDP

Nous effectuons donc une connexion RDP depuis l'application "Connexion Bureau à distance" sur l'adresse 193.190.65.82:33892.

![Capture d'écran 2024-10-21 090502](https://github.com/user-attachments/assets/725d8c0f-48bc-4feb-8d77-adc1d2a72cb3)

Il est possible de recevoir un message d'avertissement qui dit qu'il est impossible de vérifier l'identité de l'ordinateur distant, il faut simplement appuyer sur "Oui" pour pouvoir se connecter.

![Capture d'écran 2024-10-21 090515](https://github.com/user-attachments/assets/99553b55-d674-440d-be6a-3bbe7a4e1548)

On se connecte à distance au jump de l'hyperviseur n°2.

**Paramètres de connexion :**
* Identifiant : stu24
* Mot de passe : Test1234

![Capture d'écran 2024-10-21 104127](https://github.com/user-attachments/assets/a63634e8-ff46-4e1b-af9b-5ce315f55b84)

## 6. Connexion à l'interface graphique de l'hyperviseur

Une fois connecté en RDP, nous devons nous connecter à l'interface graphique de Proxmox. Pour se faire, il faut ouvrir un navigateur web et aller à l'adresse https://172.16.0.24:8006 qui correspond à l'adresse IP de la machine virtuelle qui accueille l'hyperviseur Proxmox.

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe (celui crée lors de l'installation de Proxmox)
* Serveur d'authentification : Linux PAM

![Capture d'écran 2024-10-21 112144](https://github.com/user-attachments/assets/662bdf76-0688-4d81-b4a8-1972b2f594ab)

Comme vu auparavant, il est possible d'avoir un message d'avertissement qui dit que nous n'avons pas d'abonnement valide. C'est normal, il faut juste appuyer sur OK et ne pas s'en occuper. 

![Capture d'écran 2024-10-21 082037](https://github.com/user-attachments/assets/54533fab-7eba-454b-be42-13a430c844a8)

## 7. Création de nouveaux bridges

Une fois connecté, nous pouvons accéder à notre hyperviseur. Nous allons créer 2 nouveaux Linux Bridge pour lesquels nous allons garder les paramètres par défaut et qui nous serviront plus tard. Pour se faire, nous allons dans l'onglet "System" puis dans l'onglet "Network" de notre hyperviseur.

Voici les étapes réalisées pour créer un nouveau Linux Bridge : 

1) Appuyer sur le bouton "Create"
2) Choisir "Linux Bridge"
3) Choisir le nom du Bridge (vmbr1 pour le premier et vmbr2 pour le second)
4) Appuyer sur le bouton "Create" pour créer le Bridge
5) Appuyer sur le bouton "Apply configuration" pour appliquer les changements effectués

![Capture d'écran 2024-10-21 130106](https://github.com/user-attachments/assets/aa43a7ac-70cf-4255-b65e-63c9c6b43741)

## 8. Création d'un volume ZFS

Nous allons ensuite créer un volume ZFS en niveau de RAID 1 à partir de 2 disques déjà existants. Pour se faire, nous allons dans l'onglet "Disks" puis dans l'onglet "ZFS". 

Voici les étapes réalisées pour créer un nouveau volume ZFS : 

1) Appuyer sur le bouton "Create: ZFS"
2) Choisir le nom du volume
3) Choisir l'option "Mirror" au niveau de RAID (Mirror = RAID 1)
4) Sélectionner les 2 disques déjà existants pour les utiliser en miroir dans le volume

![Capture d'écran 2024-10-21 133216](https://github.com/user-attachments/assets/81804ef0-b6fc-4c67-b54e-10ba8dcd74a6)

## 9. Téléchargement d'une image Linux pour l'installation de machines virtuelles

## 10. Création et configuration des machines virtuelles

### Création

Nous allons créer 3 machines virtuelles : 
* VM0 qui sera connecté au réseau vmbr0, vmbr1 et vmbr2
* VM1 qui sera connecté au réseau vmbr1
* VM2 qui sera connecté au réseau vmbr2

_Pour la machine virtuelle VM0, le vmbr0 est l'accès vers internet. Comme cette machine virtuelle est la seule à avoir une interface connectée directement à internet, elle servira de routeur aux 2 autres machines virtuelles pour qu'elles puissent elles aussi accéder à internet._

Voici les paramètres de configuration pour l'interface dans le réseau vmbr0 : 
* IP : 172.16.0.124
* Passerelle : 172.16.0.1

Nous avons créés et configurées les 3 machines virtuelles en appliquant la procédure se trouvant à [ce lien](test).

Les machines virtuelles VM1 et VM2 ne nécessitent pas plus de configuration. Cependant, nous avons seulement pu réaliser la configuration IP d'une seule des trois interfaces de la VM0. 

### Configuration de VM0

Pour VM0, nous devons donc encore configurer les interfaces dans les réseaux vmbr1 et vmbr2. Pour se faire, nous nous rendons dans l'onglet "Console" de la machine virtuelle et nous nous connectons. 

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe

Une fois connecté, nous pouvons aller modifier le fichier de configuration des interfaces se trouvant au chemin "/etc/network/interfaces" en utilisant la commande `nano /etc/network/interfaces`

# Schéma réseau final

Voici un schéma représentant le réseau que nous obtenons après avoir réalisé le Labo 1 :

![Capture d'écran 2024-10-21 214959](https://github.com/user-attachments/assets/c28f5098-851f-48e3-85e0-d06ca26affb6)
