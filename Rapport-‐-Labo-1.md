# Connexion sur l'interface graphique de l'hyperviseur Proxmox

Pour commencer ce Labo, on se connecte via un navigateur web à l'interface graphique de [l'hyperviseur Proxmox n°2](https://hyp-02.lssystem.be/#v1:0:=node%2Fhyp-02:4:::::::).

**Paramètres de connexion :** 
* Identifiant : stu24
* Mot de passe : Le mot de passe que nous avons changé pour des raisons de sécurité ("Test1234" à la première connexion)
* Serveur d'authentification : Proxmox VE

![Capture d'écran 2024-10-21 081922](https://github.com/user-attachments/assets/fb5426db-dde9-418d-bbed-d9d646008fc6)

Après la connexion, il est possible d'avoir un message d'avertissement qui dit que nous n'avons pas d'abonnement valide. C'est normal, il faut juste appuyer sur OK et ne pas s'en occuper. 

![Capture d'écran 2024-10-21 082037](https://github.com/user-attachments/assets/54533fab-7eba-454b-be42-13a430c844a8)

# Lancement de la machine virtuelle 

Une fois connecté, on peut trouver la machine virtuelle hyp-stu-241 (machine virtuelle du groupe n°24 pour le Labo 1) dans l'hyperviseur n°2. En cliquant dessus, dans l'onglet "Console", on peut appuyer sur le bouton "Start Now" pour démarrer la machine virtuelle.

![Capture d'écran 2024-10-21 083558](https://github.com/user-attachments/assets/2c141355-28f9-4536-8105-71594a5af264)

# Installation de Proxmox

Pour pouvoir utiliser un hyperviseur Proxmox sur lequel nous pourrons ensuite créer nos propres machines virtuelles, il faut d'abord l'installer. Nous allons le faire via le GUI.

Voici les différentes étapes d'installation à suivre : 
1) Choisir l'installation avec GUI
2) Choisir le disque de 8Go
3) Réaliser la configuration IP : 
* IP : 172.16.0.24/24
* Passerelle : 172.16.0.1
* DNS : 1.1.1.1
* FQDN : hyp-stu-241.ephec.lab
4) Choisir l'interface connecté au bridge "lan" (la MAC addresse se trouve dans le menu "Hardware" de la machine virtuelle")

# Connexion à la machine virtuelle

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe

Une fois connecté, on peut se rendre sur l'interface graphique de Proxmox via l'adresse IP de la machine virtuelle dans un navigateur web. Pour notre groupe, nous irons donc à l'adresse https://172.16.0.24:8006. Pour se faire, nous devons nous connecter à distance via une machine qui se trouve dans le LAN du laboratoire (eduroam). 

![Capture d'écran 2024-10-21 084507](https://github.com/user-attachments/assets/0eaee667-8645-4692-b257-5ff8a6a7615f)

# Connexion RDP

Nous effectuons donc une connexion RDP depuis l'application "Connexion Bureau à distance" sur l'adresse 193.190.65.82:33892.

![Capture d'écran 2024-10-21 090502](https://github.com/user-attachments/assets/725d8c0f-48bc-4feb-8d77-adc1d2a72cb3)

Il est possible de recevoir un message d'avertissement qui dit qu'il est impossible de vérifier l'identité de l'ordinateur distant, il faut simplement appuyer sur "Oui" pour pouvoir se connecter.

![Capture d'écran 2024-10-21 090515](https://github.com/user-attachments/assets/99553b55-d674-440d-be6a-3bbe7a4e1548)

On se connecte à distance au jump de l'hyperviseur n°2.

**Paramètres de connexion :**
* Identifiant : stu24
* Mot de passe : Test1234

![Capture d'écran 2024-10-21 104127](https://github.com/user-attachments/assets/a63634e8-ff46-4e1b-af9b-5ce315f55b84)

# Connexion à l'interface graphique de l'hyperviseur

Une fois connecté en RDP, nous devons nous connecter à l'interface graphique de Proxmox. Pour se faire, il faut ouvrir un navigateur web et aller à l'adresse https://172.16.0.24:8006 qui correspond à l'adresse IP de la machine virtuelle qui accueille l'hyperviseur Proxmox.

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe (celui crée lors de l'installation de Proxmox)
* Serveur d'authentification : Linux PAM

![Capture d'écran 2024-10-21 112144](https://github.com/user-attachments/assets/662bdf76-0688-4d81-b4a8-1972b2f594ab)

Comme vu auparavant, il est possible d'avoir un message d'avertissement qui dit que nous n'avons pas d'abonnement valide. C'est normal, il faut juste appuyer sur OK et ne pas s'en occuper. 

![Capture d'écran 2024-10-21 082037](https://github.com/user-attachments/assets/54533fab-7eba-454b-be42-13a430c844a8)

# Création de nouveaux bridges

Une fois connecté, nous pouvons accéder à notre hyperviseur. Nous allons créer 2 nouveaux Linux Bridge pour lesquels nous allons garder les paramètres par défaut et qui nous serviront plus tard. Pour se faire, nous allons dans l'onglet "System" puis dans l'onglet "Network" de notre hyperviseur. Voici les étapes réalisées pour créer un nouveau Linux Bridge : 

1) Appuyer sur le bouton "Create"
2) Choisir "Linux Bridge"
3) Choisir le nom du Bridge (vmbr1 pour le premier et vmbr2 pour le second)
4) Appuyer sur le bouton "Create" pour créer le Bridge
5) Appuyer sur le bouton "Apply configuration" pour appliquer les changements effectués

![Capture d'écran 2024-10-21 130106](https://github.com/user-attachments/assets/aa43a7ac-70cf-4255-b65e-63c9c6b43741)

# Création d'un volume ZFS

Nous allons ensuite créer un volume ZFS en niveau de RAID 1 à partir de 2 disques déjà existants. Pour se faire, nous allons dans l'onglet "Disks" puis dans l'onglet "ZFS". Voici les étapes réalisées pour créer un nouveau volume ZFS : 

1) Appuyer sur le bouton "Create: ZFS"
2) Choisir le nom du volume
3) Choisir l'option "Mirror" au niveau de RAID (Mirror = RAID 1)
4) Sélectionner les 2 disques déjà existants pour les utiliser en miroir dans le volume

![Capture d'écran 2024-10-21 133216](https://github.com/user-attachments/assets/81804ef0-b6fc-4c67-b54e-10ba8dcd74a6)

# Téléchargement d'une image Linux pour l'installation de machines virtuelles

# Installation de machines virtuelles

# Schéma réseau final

Voici un schéma représentant le réseau que nous obtenons après avoir réalisé le Labo 1 :

![Réseau final VMs](https://github.com/user-attachments/assets/962c7565-47a8-4fbe-8d91-542801bd26ef)
