# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte

Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 3 du cours T3012 - Administration des réseaux (Pratique).

# Procédure

## 0. Prérequis 
_Les configurations suivantes sont réalisées dans la continuité du [Labo 2](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Rapport-%E2%80%90-Labo-2)._

Pour réaliser le Labo 3, il est nécessaire d'effectuer quelques modifications sur l'infrastructure que nous avons à la fin du Labo 2. Ces modifications sont développées ci-dessous.

### Suppression de l'espace de stockage ZFS

Nous allons d'abord supprimer l'espace de stockage ZFS que nous avions créé sur les disques locaux de nos deux hyperviseurs afin de le remplacer par un nouvel espace de stockage de type Directory. Celui-ci nous permettra de stocker les ISO des machines virtuelles Windows Server 2022 qui sont assez volumineux.

Pour ce faire, nous nous rendons dans l'onglet "ZFS" de l'un de nos hyperviseurs, et nous cliquons sur le bouton "More", puis sur l'option "Destroy". 

<img src="https://github.com/user-attachments/assets/5498fcd3-c1e1-4595-b3c4-f8f67aa2b37d" width="80%">

Un pop-up de confirmation s'affiche et il nous suffit d'entrer le nom du volume ZFS et de cliquer sur le bouton "Remove" afin de confirmer la suppression.

<img src="https://github.com/user-attachments/assets/b59a26ed-88bb-45e9-91e7-627fbe871438" width="80%">

Nous allons ensuite également le supprimer dans l'onglet "Storage" de notre cluster "Datacenter".

<img src="https://github.com/user-attachments/assets/70e22e6b-bcb9-41a6-bbed-7be9b800d65b" width="80%">

### Création d'un nouvel espace de stockage de type Directory

Nous allons donc créer 2 espaces de stockage de type Directory afin de remplacer le ZFS.

Nous créons le premier sur notre hyperviseur "hyp-stu-241". Pour ce faire, nous allons dans l'onglet "Disks", puis dans l'onglet "Directory". 
Nous cliquons ensuite sur le bouton "Create: Directory" et choisissons le premier disque disponible sur lequel le stocker. 

<img src="https://github.com/user-attachments/assets/9d8d4dcb-9b9d-4143-8e65-cc502eee627c" width="80%">

Nous allons créer le deuxième sur le cluster. Dans l'onglet "Storage", nous cliquons sur le bouton "Add" et choisissons l'option "Directory".

<img src="https://github.com/user-attachments/assets/8b022519-6e3a-4099-a0b2-bcb2be000c3c" width="80%">

Nou choisissons les deux hyperviseur dans "Node" afin que les deux puissent accéder à cet espace de stockage et nous choisissons ISO image pour le "Content" car cet espace servira à stocker les images ISO des machines virtuelles.

<img src="https://github.com/user-attachments/assets/4c54b5d9-79ba-4ca8-a644-3b15050e4fd4" width="80%">

## 1. Création des machines virtuelles Windows Server 2022

### 1.1. Téléchargements des images ISO

Nous allons ensuite ensuite télécharger une image Linux pour créer nos machines virtuelles. Pour ce faire, nous nous rendons dans le dossier "Storage" qui se trouve en dessous de notre hyperviseur, puis dans "local (hyp-stu-241)". Nous allons ensuite dans l'onglet "ISO Images" et nous cliquons sur le bouton "Download from URL".

Afin de pouvoir créer les machines virtuelles Windows Server 2022, nous allons devoir télécharger deux ISO : 
- L'image de la machine virtuelle Windows Server 2022 : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US
- L'image d'un matériel virtuel de type "virtio" qui nous permettra d'ajouter des drivers dans Windows : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

Pour télécharger ces images, nous nous rendons dans le dossier "Storage" qui se trouve en dessous de notre hyperviseur, puis dans l'espace de stockage Directory que nous avons précédemment créé. Nous allons ensuite dans l'onglet "ISO Images" et nous cliquons sur le bouton "Download from URL".

<img src="https://github.com/user-attachments/assets/c261f519-2a5b-4a21-984b-38d2948bab21" width="80%">

<img src="https://github.com/user-attachments/assets/f9d87c9c-73aa-49a4-b80c-1df518facecc" width="80%">

### 1.2. Création des machines virtuelles

Dans le cadre de l'Active Directory, nous allons créer 2 machines virtuelles Windows Server 2022. Une des deux jouera le rôle de serveur et donc de contrôleur de domaine, et l'autre sera un simple client du domaine.

Nous avons créer les 2 machines virtuelles Windows Server 2022 en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Création-d'une-machine-virtuelle-Windows-Server-2022).

## 2. Installation du système d'exploitation Windows Server 2022 sur les machines virtuelles

## 2.1. Installation du système d'exploitation

Nous avons installer Windows Server 2022 sur les machines virtuelles en appliquant la procédure disponible à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Installation-de-Windows-Server-2022-sur-une-machine-virtuelle).

## 2.2. Connexion au compte de l'administrateur

Une fois la machine virtuelle démarrée, nous arrivons sur cette page : 

<img src="https://github.com/user-attachments/assets/4228511d-e128-424f-b665-eced8ff5a24d" width="80%">

Pour arriver à la page de connexion, l'utilisation du "Ctrl+Alt+Delete" ne marche pas car elle s'applique sur la machine hôte de l'utilisateur. Pour régler le problème, il faut ouvrir la barre de contrôle sur le côté gauche de l'écran. Ensuite, il faut appuyer sur le premier bouton et une nouvelle série d'options s'affichent. Il faut cliquer sur le dernier bouton de la liste, celui-ci réalise l'équivalent du "Ctrl+Alt+Delete". 

<img src="https://github.com/user-attachments/assets/e1969cc6-a81a-4bf1-b7e5-d30194f02e41" width="80%">

Nous avons maintenant accès à la page de connexion et pouvons entrer notre mot de passe. 

<img src="https://github.com/user-attachments/assets/8db7e5e0-d1f0-48d5-aef6-3472675f843b" width="80%">

## 3. Configurations de base de la machine virtuelle 

Nous allons maintenant réaliser les configurations de base de notre machine serveur et de notre machine client. Les opérations ci-dessous sont donc à réaliser sur les deux machines.

Au lancement de la machine virtuelle, l'application "Server Manager" va automatiquement s'ouvrir. C'est dans cette interface que nous allons pouvoir renommer la machine, lui attribuer une adresse IP, changer son Time zone, gérer l'Active Directory, etc. Nous pouvons remarquer qu'il n'y a pas d'option permettant d'attribuer une adresse IP à la machine. Cela veut dire qu'il n'y a aucune carte réseau d'installer. 

![server_manager](https://github.com/user-attachments/assets/3f1c71e6-c9eb-49f0-ba63-8ada271cf9db)

### 3.1. Installation d'une carte réseau

Nous allons donc installer une carte réseau afin de pouvoir attribuer une adresse IP statique à notre machine. Pour ce faire, nous nous rendons sur le driver VirtiO et utilisons le wizard "virtio-win-gt-x64".

![wizardLocation](https://github.com/user-attachments/assets/b32e3f82-268b-452e-b575-bc493eae8795)

Nous cliquons sur l'option "Next".

![startWiz](https://github.com/user-attachments/assets/fdc7e3da-1869-4ca6-b3fb-9a35244ebcb7)

Nous acceptons les termes et cliquons sur l'option "Next".

![Terms](https://github.com/user-attachments/assets/3ef0cb66-ca9f-4800-8145-6d83a83ded36)

Nous laissons les fonctionnalités par défaut qui vont être installées et cliquons sur l'option "Next".

![network](https://github.com/user-attachments/assets/761f14d7-790c-46df-b216-7261f600f3f4)

Nous cliquons sur l'option "Install" afin d'installer la carte réseau et cliquons sur "Finish" après que l'installation soit terminée.

![installer](https://github.com/user-attachments/assets/12dd4bb3-3196-482f-af84-4772ee30c1fa)
![Capture d'écran 2024-11-07 091040](https://github.com/user-attachments/assets/b4ee61d1-e696-4c9d-9981-d3d652924b1d)

Une fois l'installation terminé, nous pouvons constater qu'un paramètre "Ethernet" est apparu dans l'interface du Server Manager.

![Capture d'écran 2024-11-07 091219](https://github.com/user-attachments/assets/2060648b-cc00-496e-903e-3271ffca1708)

### 3.2. Attribution d'une adresse IP

Afin d'attribuer une adresse IP à la machine, nous allons cliquer sur le texte bleu à droite du paramètre "Ethernet". Cela va ouvrir la l'onglet "Network Connections" où sont regroupés les différents réseau de la machine. Nous cliquons sur le réseau "Ethernet".

![Capture d'écran 2024-11-07 091244](https://github.com/user-attachments/assets/311fed22-6e31-40db-a841-91d08c5c393f)

Nous cliquons sur l'option "Properties".

![Capture d'écran 2024-11-07 091303](https://github.com/user-attachments/assets/f309fb70-992d-42d5-ad95-d7f794003e2e)

Nous choisissons le protocole IPv4 et cliquons à nouveau sur l'option "Properties".

![Capture d'écran 2024-11-07 091324](https://github.com/user-attachments/assets/595c980c-61f5-40b4-b5e4-bac4485f8c44)

Nous choisissons l'option "Use the following IP address" et nous pouvons maintenant attribuer une adresse IP statique à notre machine. Nous remplissons également le masque de sous-réseau, la passerelle par défaut, ainsi que le serveur DNS.

![Capture d'écran 2024-11-07 091452](https://github.com/user-attachments/assets/6127ff14-50af-437d-988a-7687209daf03)

### 3.3. Changement du Time zone de la machine

Nous allons modifier le Time zone de la machine en cliquant sur le texte bleu à droite du paramètre "Time zone". Nous choisissons le Time zone "(UTC+01:00) Brussels". 

![Capture d'écran 2024-11-07 091653](https://github.com/user-attachments/assets/397c8988-9d43-4f0c-9e96-14a315a0eb7d)

### 3.4. Changement du nom de la machine virtuelle

La machine virtuelle à reçu un nom automatiquement lors de sa création et de sa configuration. Pour que ce soit clair dans notre infrastructure, nous allons changer son nom à notre guise. Pour ce faire, nous cliquons sur le texte bleu à droite du paramètre "Computer name".

![Capture d'écran 2024-11-07 091745](https://github.com/user-attachments/assets/15cc4b51-62ce-4293-8cbf-05711dcc31c1)

Nous cliquons sur l'option "Change" et nous pouvons ensuite entrer notre nouveau nom de machine.

![Capture d'écran 2024-11-07 091833](https://github.com/user-attachments/assets/1ce31a7c-3008-441f-b90b-afcb79605d64)

Nous appliquons ensuite les changements effectués en cliquant sur l'option "Apply".

![Capture d'écran 2024-11-07 091907](https://github.com/user-attachments/assets/b1fbfe9b-8def-4192-8e98-a750468d465a)

Et nous redémarrons la machine pour que les changements puissent être correctement appliqués.

![Capture d'écran 2024-11-07 091915](https://github.com/user-attachments/assets/425ca3d6-4840-4b1f-90b1-2e139f03151a)

## 4. Configuration du Server Domain Controller

Une fois l'installation de Windows accomplie sur la VM WINDOWS-SERVER, nous pouvons passer à la configuration du Server Domain Controller. Au lancement de la machine nous pouvons choisir le Server Manager. Il y'a plusieurs sections à notre disposition tels que Dashboard, Local Server, All Servers et File and Storage Services.

La première chose à faire est de changer le nom et le fuseau horaire de notre serveur. En allant dans la section Local Server nous observons que le nom par défaut de l'ordinateur est WIN-4RIRT7A9GLV et son fuseau horaire est réglé sur le (UTC-8:00)Pacific Time (US & Canada). (Le processus pour changer de nom et de fuseau horaire est le même pour WIN-CLIENT et WIN-SERVER, nous allons utiliser les photos de la démarche de WIN-CLIENT pour illustrer nos propos.) 

![name](https://github.com/user-attachments/assets/cd1af0b2-5cd0-4a3a-8115-0b972e58f2a9)

![nom](https://github.com/user-attachments/assets/955c2de0-ef32-484f-b9fd-3a0699863ae8)

![timeZone](https://github.com/user-attachments/assets/830d6618-d6de-4d4d-bfaf-0fec23cb2f3c)

![ethernet](https://github.com/user-attachments/assets/40864256-3460-4caf-90da-0beb98eff26e)

![ipv4](https://github.com/user-attachments/assets/e0c00af2-2b1f-4d13-b9f0-2ca4f6fa74d0)

![ip](https://github.com/user-attachments/assets/b868a28e-5757-4a7a-a93f-50c9171b6676)

![statusOK](https://github.com/user-attachments/assets/1229a1a2-0663-4d36-a1ec-9391359c62e6)

![restart](https://github.com/user-attachments/assets/576e52fe-5420-4a88-9bf4-73593132361b)

![authorization](https://github.com/user-attachments/assets/ff665e5e-8650-42bf-b26c-176ddc8ac04c)

![network](https://github.com/user-attachments/assets/c4aea832-1b5c-4d5d-bee7-b6b58ef0fac4)

Pour configurer les rôles de notre serveur nous pouvons aller dans la section Manage puis "Add Role and Features". Un wizard d'installation va se lancer afin d'installer cette fonctionnalité. On choisit l'option "Role-based or feature-based installation" puis le serveur sur lequel lancer l'installation.
 
![roleswizard](https://github.com/user-attachments/assets/e8a526c4-e3f5-45d1-b04f-937699b4e872)

![rbased](https://github.com/user-attachments/assets/fc83ee8b-58ac-464e-b4f0-4bfc4bce8542)

![location](https://github.com/user-attachments/assets/1011e7b0-9ad2-4b1d-8956-dea4480409f7)


Par la suite, nous pouvons choisir les rôles que l'on souhaite ajouté dans notre cas nous avons choisi "File and Storage Services","Active Directory Domain Services", "DHCP Server", et "DNS Server" . 

![roles](https://github.com/user-attachments/assets/b0e6b44b-1309-484f-9de2-8284e0163fd8)

Normalement si il y'a des dépendances, le wizard vous demandera si vous voulez les installer en même temps. 

![depedn](https://github.com/user-attachments/assets/475b7900-fdb7-46ae-bf0e-9c9d9a8f228e)

Dans la section Features nous avons ajouter "Group Policy Management".
![Features](https://github.com/user-attachments/assets/6570c1e6-d7ed-4ec4-8aed-38b9d81f9f7e)

Passons directement les sections DHCP et DNS avant de clôturer l'installation.


![DHCP](https://github.com/user-attachments/assets/455ef4bf-505a-4750-bb06-1951d3b0ee7c)

![DNS](https://github.com/user-attachments/assets/efbf7cf5-d27f-4500-97d5-65c9746ea65f)

![confirmation](https://github.com/user-attachments/assets/6a6b4a65-4b8f-447a-a452-8e7e80941598)

Lors de la configuration du Domain Controller le nom de domaine que nous avons choisi pour notre serveur est "stu24.lab".
![DomainController](https://github.com/user-attachments/assets/efad4b4c-bc51-474b-9505-ff00919f9a4d)

Dans la section suivante nous avons cocher l'option serveur DNS et choisi le mot de passe du Recovery Mode (DSRM).

![DomainController](https://github.com/user-attachments/assets/0fa80290-8d60-4135-8f23-8200e0f3865e)

![delegation](https://github.com/user-attachments/assets/03f90e1d-b7b2-4b5f-9980-d2b9cf0d7682)

Dans les options additionnels nous avons choisi comme nom de domaine NetBIOS "STU24".

![netbios](https://github.com/user-attachments/assets/2939d373-a15d-4c27-99b0-cc353f3fdc6e)

Dans l'étape suivante nous avons choisi l'emplacement de la base de données AD DS, les fichiers logs et SYSVOL.

![paths](https://github.com/user-attachments/assets/aa277809-c312-4e31-bca5-565d11bfdf55)

Nous pouvons clôturer la configuration du contrôleur de domaine avec les sections reviews et check de prérequis.

![review](https://github.com/user-attachments/assets/6dcf30ef-2ff0-4f0e-8185-d41ab7ac4071)

![prérequis](https://github.com/user-attachments/assets/36490e8d-5958-4028-8350-99bdbd6887a8)


## 5. Gestion de l'Active Directory (AD)



Pour gérer les différents rôles de notre active directory, 

## 6. Gestion du Domaine

## 7. Questions

> 1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.
> 2. Qu’est-ce qu’une GPO? A quoi ça sert?
> 3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?