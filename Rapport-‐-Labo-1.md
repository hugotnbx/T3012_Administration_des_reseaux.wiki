# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte

Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 1 du cours T3012 - Administration des réseaux (Pratique).

# Procédure

## 1. Connexion sur l'interface graphique de l'hyperviseur Proxmox

Pour commencer ce Labo, nous nous connectons via un navigateur web à l'interface graphique de [l'hyperviseur Proxmox n°2](https://hyp-02.lssystem.be/#v1:0:=node%2Fhyp-02:4:::::::).

**Paramètres de connexion :** 
* Identifiant : stu24
* Mot de passe : Notre mot de passe ("Test1234" à la première connexion)
* Serveur d'authentification : Proxmox VE

![Capture d'écran 2024-10-21 081922](https://github.com/user-attachments/assets/fb5426db-dde9-418d-bbed-d9d646008fc6)

Après la connexion, il est possible d'avoir un message d'avertissement qui dit que nous n'avons pas d'abonnement valide. C'est normal, il faut juste appuyer sur OK et ne pas s'en occuper. 

![Capture d'écran 2024-10-21 082037](https://github.com/user-attachments/assets/54533fab-7eba-454b-be42-13a430c844a8)

## 2. Lancement de la machine virtuelle 

Une fois connecté, nous pouvons trouver la machine virtuelle "hyp-stu-241" (machine virtuelle du groupe n°24 pour le Labo 1) dans l'hyperviseur n°2. En cliquant dessus, dans l'onglet "Console", nous pouvons appuyer sur le bouton "Start Now" pour démarrer la machine virtuelle.

![Capture d'écran 2024-10-21 083558](https://github.com/user-attachments/assets/2c141355-28f9-4536-8105-71594a5af264)

## 3. Installation de Proxmox

Une fois la machine virtuelle démarrée, nous allons installer Proxmox sur celle-ci afin d'ensuite pouvoir l'utiliser comme hyperviseur. 

Nous avons installer Proxmox en suivant la procédure complète se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-de-Proxmox).

## 4. Connexion à la machine virtuelle

Une fois l'installation de Proxmox terminée, nous pouvons nous connectés à la machine virtuelle.

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe

Une fois connecté, on peut se rendre sur l'interface graphique de Proxmox via l'adresse IP de la machine virtuelle dans un navigateur web. Pour notre groupe, nous irons donc à l'adresse https://172.16.0.24:8006. Pour ce faire, nous devons nous connecter à distance en RDP via une machine qui se trouve dans le LAN du laboratoire. 

_Attention : pour que la connexion en RDP fonctionne, il faut impérativement être soit sur une machine EPHEC, soit sur une machine personnelle mais qui est connectée au réseau "eduroam" de l'EPHEC._

![Capture d'écran 2024-10-21 084507](https://github.com/user-attachments/assets/0eaee667-8645-4692-b257-5ff8a6a7615f)

## 5. Connexion RDP

Pour effectuer la connexion RDP, nous ouvrons l'application (sur notre machine) "Connexion Bureau à distance" et nous nous connectons sur l'adresse "193.190.65.82:33892".

![Capture d'écran 2024-10-21 090502](https://github.com/user-attachments/assets/725d8c0f-48bc-4feb-8d77-adc1d2a72cb3)

Il est possible de recevoir un message d'avertissement qui dit qu'il est impossible de vérifier l'identité de l'ordinateur distant, il faut simplement appuyer sur "Oui" pour pouvoir se connecter.

![Capture d'écran 2024-10-21 090515](https://github.com/user-attachments/assets/99553b55-d674-440d-be6a-3bbe7a4e1548)

Ensuite, nous nous connectons à distance au jump de l'hyperviseur n°2.

**Paramètres de connexion :**
* Identifiant : stu24
* Mot de passe : Test1234

![Capture d'écran 2024-10-21 104127](https://github.com/user-attachments/assets/a63634e8-ff46-4e1b-af9b-5ce315f55b84)

## 6. Connexion à l'interface graphique de l'hyperviseur

Une fois connecté en RDP, nous devons nous connecter à l'interface graphique de Proxmox. Pour ce faire, il faut ouvrir un navigateur web et aller à l'adresse https://172.16.0.24:8006 qui correspond à l'adresse IP de la machine virtuelle qui accueille l'hyperviseur Proxmox.

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe (celui crée lors de l'installation de Proxmox)
* Serveur d'authentification : Linux PAM

![Capture d'écran 2024-10-21 112144](https://github.com/user-attachments/assets/662bdf76-0688-4d81-b4a8-1972b2f594ab)

Comme vu auparavant, il est possible d'avoir un message d'avertissement qui dit que nous n'avons pas d'abonnement valide. C'est normal, il faut juste appuyer sur OK et ne pas s'en occuper. 

![Capture d'écran 2024-10-21 082037](https://github.com/user-attachments/assets/54533fab-7eba-454b-be42-13a430c844a8)

## 7. Création de nouveaux bridges

Une fois connecté, nous pouvons accéder à notre hyperviseur. Nous allons créer 2 nouveaux Linux Bridge pour lesquels nous allons garder les paramètres par défaut et qui nous serviront plus tard. Pour ce faire, nous allons dans l'onglet "System" puis dans l'onglet "Network" de notre hyperviseur.

Voici les étapes réalisées pour créer un nouveau Linux Bridge : 

1) Appuyer sur le bouton "Create"
2) Choisir "Linux Bridge"
3) Choisir le nom du Bridge (vmbr1 pour le premier et vmbr2 pour le second)
4) Appuyer sur le bouton "Create" pour créer le Bridge
5) Appuyer sur le bouton "Apply configuration" pour appliquer les changements effectués

![Capture d'écran 2024-10-21 130106](https://github.com/user-attachments/assets/aa43a7ac-70cf-4255-b65e-63c9c6b43741)

## 8. Création d'un volume ZFS

Nous allons ensuite créer un volume ZFS en niveau de RAID 1 à partir de 2 disques déjà existants. Pour ce faire, nous allons dans l'onglet "Disks" puis dans l'onglet "ZFS". 

Voici les étapes réalisées pour créer un nouveau volume ZFS : 

1) Appuyer sur le bouton "Create: ZFS"
2) Choisir le nom du volume
3) Choisir l'option "Mirror" au niveau de RAID (Mirror = RAID 1)
4) Sélectionner les 2 disques déjà existants pour les utiliser en miroir dans le volume

![Capture d'écran 2024-10-21 133216](https://github.com/user-attachments/assets/81804ef0-b6fc-4c67-b54e-10ba8dcd74a6)

## 9. Téléchargement d'une image Linux pour l'installation de machines virtuelles

Nous allons ensuite ensuite télécharger une image Linux pour créer nos machines virtuelles. Pour ce faire, nous nous rendons dans le dossier "Storage" qui se trouve en dessous de notre hyperviseur, puis dans "local (hyp-stu-241)". Nous allons ensuite dans l'onglet "ISO Images" et nous cliquons sur le bouton "Download from URL". 

Voici les champs à remplir : 
* URL : https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso
* File name : debian-12.7.0-amd64-netinst.iso

Ensuite, nous appuyons sur le bouton "Download" et nous attendons que l'image se télécharge. Une fois l'image téléchargée, nous pouvons créer nos machines virtuelles.

![Capture d'écran 2024-10-24 082851](https://github.com/user-attachments/assets/3bb5209b-0978-431c-8d93-3ba2cdccbd92)

_Pour ce labo, nous avons utilisé l'image Debian version 12.7.0._

## 10. Création des machines virtuelles

Nous allons créer 3 machines virtuelles : 
* VM0 qui sera connectée aux Bridges vmbr0, vmbr1 et vmbr2
* VM1 qui sera connectée au Bridge vmbr1
* VM2 qui sera connectée au Bridge vmbr2

_Pour la machine virtuelle VM0, le vmbr0 est l'accès vers internet. Comme cette machine virtuelle est la seule à avoir une interface connectée directement à internet, elle servira de routeur aux 2 autres machines virtuelles pour qu'elles puissent elles aussi accéder à internet._

Il faut donc lui créer 2 nouvelles interfaces pour les connecter aux deux autres machines virtuelles. Pour ce faire, nous allons dans l'onglet "Hardware" de la machine virtuelle, et nous appuyons sur le bouton "Add". Nous sélectionnons ensuite le Bridge dans lequel nous voulons ajouter l'interface. 

![Capture d'écran 2024-10-24 083243](https://github.com/user-attachments/assets/a4633185-cf20-43c9-8cac-4b93e1c0fed2)

_Nous répétons cette manoeuvre une deuxième fois pour le Bridge vmbr2._

Ensuite, nous avons créé les 3 machines virtuelles en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Cr%C3%A9ation-d'une-machine-virtuelle-dans-Proxmox).

## 11. Configuration des machines virtuelles

### Configuration de VM0, VM1 et VM2

Voici les paramètres de configuration IP pour l'interface de VM0 qui est liée au Bridge vmbr0 : 
* IP : 172.16.0.124
* Passerelle : 172.16.0.1

_Attention : Pour la machine virtuelle VM0, on ne pourra réaliser la configuration IP que pour une seule des trois interfaces lors de l'installation du système d'exploitation de la machine virtuelle. Il faut configurer celle connecté au vmbr0, sinon il est possible de rencontrer des problèmes avec "apt" plus tard dans le Labo et de devoir réinstaller toute la machine virtuelle._

Nous avons installé le système d'exploitation de chaque machine virtuelle en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-du-syst%C3%A8me-d'exploitation-d'une-machine-virtuelle).

Les machines virtuelles VM1 et VM2 ne nécessitent pas plus de configuration. Cependant, nous avons seulement pu réaliser la configuration IP d'une seule des trois interfaces de VM0. 

### Configuration supplémentaire de VM0

Pour VM0, nous devons donc encore configurer les interfaces liées aux Bridges vmbr1 et vmbr2. Pour ce faire, nous nous rendons dans l'onglet "Console" de la machine virtuelle et nous nous connectons. 

**Paramètres de connexion :**
* Identifiant : root
* Mot de passe : Notre mot de passe

Une fois connecté, nous pouvons aller modifier le fichier de configuration des interfaces se trouvant au chemin "/etc/network/interfaces" en utilisant la commande : 

`nano /etc/network/interfaces`

Nous ajoutons les interfaces ens19 et ens20 qui sont respectivement liées aux Bridges vmbr1 et vmbr2 et nous leur attribuons leur adresse IP respective.

![Capture d'écran 2024-10-24 164238](https://github.com/user-attachments/assets/c99c59a3-eb26-40b6-8316-a1f3a5ca26c1)

_Après avoir fait cela, la VM0 peut faire de la communication IP avec la VM1, la VM2 et internet. Cependant, les machines virtuelles VM1 et VM2 ne peuvent ni communiquer entre elles, ni communiquer avec internet._

## 12. Activation de l'IP forwarding sur VM0

Pour que VM1 et VM2 puissent communiquer ensemble, nous devons activer le forwarding IPv4 sur la VM0 qui sert de routeur pour les deux autres machines virtuelles. Pour ce faire, nous allons modifier le fichier de configuration système se trouvant au chemin "/etc/sysctl.conf" en utilisant la commande : 

`nano /etc/sysctl.conf`

Dans ce fichier, nous enlevons le "#" devant la ligne `net.ipv4.ip_forward = 1` qui sert a mettre la ligne en commentaire afin d'activer l'IP forwarding.

![Capture d'écran 2024-10-24 162406](https://github.com/user-attachments/assets/9f1d71fa-56a3-4fd4-b405-a2de714079d2)

Ensuite, on utilise la commande `sysctl -p` afin d'appliquer les changements réalisés.

![Capture d'écran 2024-10-24 162336](https://github.com/user-attachments/assets/7a6bfc97-aea1-4938-b057-d145b7967fdb)

Une fois cette étape réalisée, toutes les machines virtuelles peuvent faire de la communication IP entre elles.

![Capture d'écran 2024-10-24 162635](https://github.com/user-attachments/assets/cdc03252-fbed-4500-ac41-fceb05a015aa)

_Screenshot d'un ping de VM1 vers VM2._

![Capture d'écran 2024-10-24 162734](https://github.com/user-attachments/assets/7395704b-9060-4f7f-9eb4-f8c44e27187a)

_Screenshot d'un ping de VM2 vers VM1._

## 13. Configuration de la NAT sur VM0

Pour que VM1 et VM2 puissent communiquer avec internet, nous devons activer la NAT sur la VM0. Pour configurer la NAT, nous allons utiliser "iptables".

Dans la console de VM0, nous allons utiliser la commande `iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE` afin de fournir l'accès à internet aux autres machines virtuelles.

![Capture d'écran 2024-10-24 162520](https://github.com/user-attachments/assets/a8721e86-926e-4a42-bcd0-4ca0fabd7f4f)

Iptables est un outil de gestion de règles de pare-feu sous Linux. 

Voici l'explication de chaque paramètre de la commande : 
* `-t nat` : spécifie que nous voulons manipuler la table NAT
* `-A POSTROUTING` : spécifie que nous voulons ajouté une règle à la fin de la chaine "POSTROUTING" qui est une chaine qui spécifie les paquets qui ont été routés et qui s'apprêtent à quitter une interface réseau
* `-o ens18` : spécifie l'interface réseau de sortie
* `-j MASQUERADE`: spécifie que l'adresse source des paquets doit être modifiée en fonction de l'adresse IP de l'interface de sortie

Pour que cette règle reste appliquée aux prochains démarrages, nous installons "iptables-persistent" via la commande `apt install iptables-persistent`.

![Capture d'écran 2024-10-24 162533](https://github.com/user-attachments/assets/e01a7cca-1bf6-44f6-868a-3b2944138f06)

Une fois ces étapes réalisées, les machines virtuelles VM1 et VM2 peuvent également effectuer de la communication IP avec internet.

![Capture d'écran 2024-10-24 162815](https://github.com/user-attachments/assets/fe59c61f-8d74-465b-965f-475a39f10c03)

_Screenshot d'un ping de VM1 vers internet._

![Capture d'écran 2024-10-24 162752](https://github.com/user-attachments/assets/f0b41584-6de5-45bc-93f6-47026a7ca99e)

_Screenshot d'un ping de VM2 vers internet._

# Schéma réseau final

Voici un schéma représentant le réseau que nous obtenons après avoir réalisé le Labo 1 :

![Capture d'écran 2024-10-21 214959](https://github.com/user-attachments/assets/c28f5098-851f-48e3-85e0-d06ca26affb6)
