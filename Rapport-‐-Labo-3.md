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

### 3.5. Vérification

Après que la machine ai été redémarrée, nous acceptons que la machine soit visible par les autres machines sur le réseau.

![authorization](https://github.com/user-attachments/assets/ff665e5e-8650-42bf-b26c-176ddc8ac04c)

Et nous pouvons ensuite constater que nous sommes correctement connecté au réseau et que la machine a accès à internet.

![network](https://github.com/user-attachments/assets/c4aea832-1b5c-4d5d-bee7-b6b58ef0fac4)

![statusOK](https://github.com/user-attachments/assets/1229a1a2-0663-4d36-a1ec-9391359c62e6)

## 4. Configuration du Domain Controller

Ces différentes opérations sont effectuées sur la machine virtuelle qui sert de serveur.

### 4.1. Ajout des rôles et des fonctionnalités 

Pour ajouter des rôles et des fonctionnalités à notre serveur, nous allons dans la section "Manage" puis dans l'option "Add Role and Features". 

![Capture d'écran 2024-11-10 152735](https://github.com/user-attachments/assets/74e61e4a-ca8d-47d3-8df2-8b306d1ea910)

Un wizard d'installation est lancé et nous cliquons sur l'option "Next".

![roleswizard](https://github.com/user-attachments/assets/e8a526c4-e3f5-45d1-b04f-937699b4e872)

Nous choisissons ensuite l'option "Role-based or feature-based installation".

![rbased](https://github.com/user-attachments/assets/fc83ee8b-58ac-464e-b4f0-4bfc4bce8542)

Nous choisissons également le serveur sur lequel nous voulons installer les rôles et les fonctionnalités. 

![location](https://github.com/user-attachments/assets/1011e7b0-9ad2-4b1d-8956-dea4480409f7)

Nous pouvons maintenant choisir les rôles que le serveur va tenir et que nous voulons ajouter. Nous sélectionnons donc les options suivantes : 
- File and Storage Services
- Active Directory Domain Services
- DHCP Server
- DNS Server 

![roles](https://github.com/user-attachments/assets/b0e6b44b-1309-484f-9de2-8284e0163fd8)

A chaque fois qu'on coche un nouveau rôle, il faut cliquer sur l'option "Add features" du pop-up qui est apparu.

![Capture d'écran 2024-11-10 153028](https://github.com/user-attachments/assets/9f6982a9-4133-447c-8ce0-b9044025db61)

Nous ajoutons seulement la fonctionnalité "Group Policy Management" et cliquons sur l'option "Next".

![Features](https://github.com/user-attachments/assets/6570c1e6-d7ed-4ec4-8aed-38b9d81f9f7e)

Nous cliquons sur l'option "Next".

![DHCP](https://github.com/user-attachments/assets/455ef4bf-505a-4750-bb06-1951d3b0ee7c)

Nous cliquons sur l'option "Next".

![DNS](https://github.com/user-attachments/assets/efbf7cf5-d27f-4500-97d5-65c9746ea65f)

Nous cliquons sur l'option "Installer" afin de clôturer l'ajout des rôles et des fonctionnalités du serveur.

![confirmation](https://github.com/user-attachments/assets/6a6b4a65-4b8f-447a-a452-8e7e80941598)

### 4.2. Configuration du Domain Controller

Après avoir ajouté les rôles au serveur, une option est maintenant disponible dans les notifications. Nous pouvons cliquer sur la notification "Promote this server to a domain controller" afin de faire de notre serveur la machine qui contrôle le domaine que nous allons créer.

![Capture d'écran 2024-11-11 115826](https://github.com/user-attachments/assets/0345eaaf-57e1-4db9-912c-0d4a21b0aed3)

Comme nous n'avons pas de domaine parent, nous choisissons l'option "Add a new forest" et entrons "stu24.lab" comme nouveau nom de domaine.

![DomainController](https://github.com/user-attachments/assets/efad4b4c-bc51-474b-9505-ff00919f9a4d)

Nous avons cocher l'option serveur DNS et choisi le mot de passe du Recovery Mode (DSRM).

![DomainController](https://github.com/user-attachments/assets/0fa80290-8d60-4135-8f23-8200e0f3865e)

Nous ne pouvons pas créé de délégation DNS donc nous cliquons simplement sur l'option "Next".

![delegation](https://github.com/user-attachments/assets/03f90e1d-b7b2-4b5f-9980-d2b9cf0d7682)

Nous laissons le nom de domaine NetBIOS de base qui est "STU24".

![netbios](https://github.com/user-attachments/assets/2939d373-a15d-4c27-99b0-cc353f3fdc6e)

Nous laissons les emplacements qui sont proposés de base.

![paths](https://github.com/user-attachments/assets/aa277809-c312-4e31-bca5-565d11bfdf55)

Nous pouvons regarder les paramètres choisis et cliquer sur l'option "Next" si ceux-ci sont bons.

![review](https://github.com/user-attachments/assets/6dcf30ef-2ff0-4f0e-8185-d41ab7ac4071)

Nous cliquons sur l'option "Install" afin de terminer la configuration du Domain Controller.

![prérequis](https://github.com/user-attachments/assets/36490e8d-5958-4028-8350-99bdbd6887a8)

Une fois ces étapes finies, la machine va redémarrer car l'Active Directory a été installé dessus.

![Capture d'écran 2024-11-11 121401](https://github.com/user-attachments/assets/331f608b-e19f-48c4-bcc4-deaafd10b8d6)

### 4.3. Vérification

Nous pouvons maintenant constater que le compte de l'administrateur se trouve dans le domaine STU24.

![Capture d'écran 2024-11-11 121739](https://github.com/user-attachments/assets/b3019231-5546-4693-be57-46e80c04375d)

Nous effectuons la commande "dcdiag" afin de vérifier que les connexions et le DNS sont correctement configurés.

![Capture d'écran 2024-11-11 122024](https://github.com/user-attachments/assets/0c939bdf-d4e9-4a79-bc99-8f3d93169e56)

## 5. Gestion des Organizational Units

Nous allons créer de nouveaux "Organizational Units" afin de créer une structure propre pour notre Active Directory. Voici les "Organizational Units" que nous allons créer : 
- utilisateurs
- groupes
- ordinateurs

### 5.1. Création d'un Organizational Unit

Pour créer un "Organizational Unit", nous allons dans la section "Tools", et nous choisissons l'option "Active Directory Users and Computers". 

![Capture d'écran 2024-11-11 164842](https://github.com/user-attachments/assets/5fd31f53-378d-4518-bd32-3e7705f570d2)

Nous faisons ensuite un clic droit sur le nom de domain stu24.lab. Nous choisissons l'option "New", puis l'option "Organizational Unit".

![Capture d'écran 2024-11-11 165312](https://github.com/user-attachments/assets/1ee62d47-c0da-416e-b255-a5347e528245)

Nous entrons son nom et appuyons sur OK pour le créer.

![Capture d'écran 2024-11-11 165422](https://github.com/user-attachments/assets/ea08515e-2d3e-44a7-99bf-1fbbdfcde568)

### 5.2. Création d'un utilisateur

Pour créer un nouvel utilisateur, nous faisons un clic droit sur l'Organizational Unit "utilisateurs". Nous choisissons l'option "New", puis l'option "User".

![Capture d'écran 2024-11-11 165649](https://github.com/user-attachments/assets/a219bc96-9864-40ea-98c8-b4e9ec1a43a8)

Nous pouvons ensuite compléter les informations du nouvel utilisateur tel que son prénom, nom et nom d'utilisateur dans le domaine.

![Capture d'écran 2024-11-11 165933](https://github.com/user-attachments/assets/7bc07545-0a95-404a-b553-88ff2afe783e)

Nous choisissons ensuite un mot de passe que l'utilisateur pourra changer plus tard.

![Capture d'écran 2024-11-11 170116](https://github.com/user-attachments/assets/e0f5cb8e-ebbd-4581-ba53-e5e3a71c7242)

Nous appuyons ensuite sur l'option "Finish" afin de compléter la création du nouvel utilisateur.

![Capture d'écran 2024-11-11 170134](https://github.com/user-attachments/assets/c49c6bd6-605f-4a8d-aab4-5f4c6a99757d)

### 5.3. Création d'un groupe

Pour créer un nouveau groupe, nous faisons un clic droit sur l'Organizational Unit "groupes". Nous choisissons l'option "New", puis l'option "Group".

![Capture d'écran 2024-11-11 170436](https://github.com/user-attachments/assets/05bbe0cf-198c-496b-aa37-166567d17040)

Nous pouvons ensuite choisir le nom du groupe, son type, et sa portée. Nous gardons les options par défaut pour le type et la portée du groupe.

![Capture d'écran 2024-11-11 170623](https://github.com/user-attachments/assets/f7b3bc9e-0a3b-47f0-9c61-d474192815f7)

### 5.4. Ajout d'un utilisateur dans un groupe

Pour ajouter un utilisateur dans un groupe, nous nous rendons dans l'Organizational Unit "utilisateurs" et nous faisons un clic droit sur notre utilisateur. Nous cliquons sur l'option "Add to a group".

![Capture d'écran 2024-11-11 170652](https://github.com/user-attachments/assets/24fbdd2e-3456-48b1-b3e9-a3e3de721281)

Nous entrons le nom du groupe et appuyons sur l'option "Check Names" pour que le système trouve le groupe.

![Capture d'écran 2024-11-11 170940](https://github.com/user-attachments/assets/7e857a6d-7064-4c51-b66d-d7b3efbc4161)

Nous pouvons ensuite vérifier que l'utilisateur a bien été ajouté en regardant dans l'onglet "Member Of" des propriétés de l'utilisateur.

![Capture d'écran 2024-11-11 171040](https://github.com/user-attachments/assets/35357606-4962-459d-8822-b7e729bb80e8)

## 6. Ajout d'un ordinateur dans le domaine

Nous allons maintenant ajouter notre deuxième machine virtuelle qui joue le rôle de client dans notre domaine stu24.lab.

### 6.1. Changement du serveur DNS utilisé par la machine client

Nous devons d'abord modifier la configuration réseau de notre machine client afin qu'elle utilise la machine WIN-SERVER (qui est le Domain Controller) comme serveur DNS principal. Pour ce faire, il suffit de mettre à jour les paramètres DNS dans les propriétés de notre réseau, en entrant l'adresse IP du WIN-SERVER comme serveur DNS principal.

![Capture d'écran 2024-11-11 172259](https://github.com/user-attachments/assets/a6cd8594-1fc2-40be-81d6-247e85e13af9)

### 6.2. Ajout de l'ordinateur dans le domaine

Pour ajouter l'ordinateur dans le domaine stu24.lab, nous cliquons sur le texte bleu à droite du paramètre "Computer Name" dans l'interface Server Manager de la machine client. Dans la section "Member Of", nous cochons l'option "Domain" et entrons le domaine stu24.lab.

![Capture d'écran 2024-11-11 172427](https://github.com/user-attachments/assets/1356e160-62f5-41d3-91f6-244ab5ddc112)

Nous devons ensuite nous connecter au compte d'un utilisateur qui a les permissions pour rejoindre le domaine. Nous utilisons donc l'utilisateur que nous avons préalablement créer. 

![Capture d'écran 2024-11-11 191948](https://github.com/user-attachments/assets/e5a6f268-ebec-4398-ac98-64b8fa64e02c)

Nous pouvons ensuite constater que l'ordinateur a bien été ajouté au domaine stu24.lab.

![Capture d'écran 2024-11-11 192002](https://github.com/user-attachments/assets/c3d63824-3801-4331-9b58-b83f8d56f50a)

### 6.3. Déplacement de l'ordinateur dans l'Organizational Unit

Si nous nous rendons dans la section "Tools", puis dans l'option "Active Directory Users and Computers" sur le Domain Controller (WIN-SERVER), nous pouvons constater que l'ordinateur qui fait office de machine client a correctement été ajouté dans le domaine. Nous pouvons ensuite le déplacer dans l'Organizational Unit "ordinateurs" que nous avions précédemment créé.

![Capture d'écran 2024-11-11 192203](https://github.com/user-attachments/assets/9f359d4b-f28e-4f1f-b9ae-d4788d403082)

## 7. Gestion du domaine

### 7.1. Création d'un GPO

Nous allons maintenant créer un GPO appelé "Etudiants Policy" afin de donner certains droits aux utilisateurs du groupe "etudiants" que nous avons créé. Pour ce faire, nous allons dans l'onglet "Tools" puis dans l'option "Group Policy Management".

![tools](https://github.com/user-attachments/assets/98103140-39f6-4f56-af34-9bf34cccc395)µ

Dans le domaine stu24.lab, nous retrouvons un dossier nommé "Group Policy Objects", nous faisons un clic droit sur celui-ci et choisissons l'option "New".

![newGPO](https://github.com/user-attachments/assets/2f7eb0d8-1782-4362-b3cf-338ef8228d93)

Nous donnons le nom souhaité au GPO et nous cliquons sur l'option "OK".

![gpoEtudiant](https://github.com/user-attachments/assets/95a98ddf-8a17-4a20-92bc-31e9e7805f6e)

Une fois créé, nous pouvons éditer notre GPO pour changer les droits que les utilisateurs du groupe aurons. Pour ce faire, nous faisons un clic droit sur le GPO et nous appuyons sur l'option "Edit".

![edit](https://github.com/user-attachments/assets/f68f3228-dd94-4a31-b0d8-b835aafc6c71)

Nous allons ensuite dans l'onglet "Settings" et faisons à nouveau un clic droit puis choisir l'option "Edit".

![Capture d'écran 2024-11-14 234816](https://github.com/user-attachments/assets/794e97b3-76f1-4028-a807-8f8c35e1f032)

### 7.2. Modification des paramètres NTP

Dans le dossier "Time Providers", nous retrouvons les paramètres NTP.

![ntp](https://github.com/user-attachments/assets/5c8209ad-b564-4ad8-abd5-413fe8846121)

Nous allons activer les 2 paramètres liés au Windows NTP Client en faisant un double clic sur chaque paramètre, puis en cochant l'option "Enabled" sur le pop-up.

![gpo](https://github.com/user-attachments/assets/52c8efe3-6dad-4a2a-9f49-1e1bb928d615)

Une fois NTP configuré, nous pouvons observer que les deux fichiers de configuration de Windows NTP Client sont activés.

![configure](https://github.com/user-attachments/assets/b03637fa-e4da-4d40-8a87-a892ee6e98ed)

### 7.3. Ajout d'une politique de complexité des mots de passe.

Dans la section "Account Policies", puis dans "Password Policy", nous pouvons retrouver les différentes politiques de complexité de mots de passe. 

![fichierMDP](https://github.com/user-attachments/assets/e0753f6c-d81c-4fbd-891e-45dde1c2e649)

Nous allons activer le paramètre "Password must meet complexity requirements" en faisant un double clic sur le paramètre puis en cochant l'option "Enabled".

![Capture_decran_2024-11-14_235557](https://github.com/user-attachments/assets/25bc9921-cc5e-44c2-9af0-51803a547274)

Nous pouvons ensuite constaté que le paramètre a correctement été activé.

![Capture d'écran 2024-11-14 235607](https://github.com/user-attachments/assets/268a21ca-2c6a-47da-96f4-b1bea5d8907d)

### 7.4. Activation du RDP pour les utilisateurs

Afin d'autoriser la connexion RDP pour tous les membres du groupe "etudiants", nous allons éditer le paramètre "Allow users to connect remotely by using Remote Desktop Services" qui se trouve dans le dossier "Connections" qui se trouve lui-même dans le dossier "Remote Desktop Sessions". 

![rdp](https://github.com/user-attachments/assets/5a3fa78d-8e2e-4fde-86a2-6eb1e26d3b4b)

Nous cochons l'option "Enabled" afin de l'activer.

![menuconfRDP](https://github.com/user-attachments/assets/648b52ae-fc58-473d-b938-475f168e9389)

Nous pouvons ensuite constaté que le paramètre a correctement été activé.

![Capture d'écran 2024-11-15 000232](https://github.com/user-attachments/assets/e5a9b58f-3a55-4b5b-9f2f-8316cd6af1b6)

### 7.5. Liaison d'un GPO avec un groupe

Maintenant que nous avons modifier les différents paramètres de notre GPO, nous allons pouvoir le lié à notre groupe étudiants afin que les politiques que nous avons configurés dans le GPO puissent s'appliquer à tous les utilisateurs de ce groupe.

Pour ce faire, nous faisons un clic droit sur l'Organizational Unit "groupes" et choisissons l'option "Link an Existing GPO".

![Capture d'écran 2024-11-15 000402](https://github.com/user-attachments/assets/7a571d4e-3c7c-45ba-99ca-1a8d3bfa9274)

Nous choisissons notre domaine "stu24.lab" et notre GPO "Etudiants Policy" 

![Capture d'écran 2024-11-15 000415](https://github.com/user-attachments/assets/a8b7c269-6a53-4a3d-9a75-f88b361aea21)

Nous retournons dans notre "Etudiants Policy" et dans la partie "Security Filtering", nous pouvons gérer les groupes d'utilisateurs qui peuvent utiliser ce GPO. Nous allons ajouter le groupe "etudiants" en appuyant sur l'option "Add".

![Capture d'écran 2024-11-18 092936](https://github.com/user-attachments/assets/5209a956-7728-4160-ab88-0df0fe37913b)

Nous allons également retirer les "Authenticated Users" pour que seuls les utilisateurs connectés qui font parties du group "etudiants" puissent utiliser ce GPO.

![Capture d'écran 2024-11-18 093002](https://github.com/user-attachments/assets/711c3d71-4c4d-417c-b00d-42be1e74acfb)

Nous pouvons maintenant observer que seul le groupe "etudiants" et donc ses utilisateurs ont accès au GPO "Etudiants Policy".

![Capture d'écran 2024-11-18 093038](https://github.com/user-attachments/assets/7759d130-544d-426e-84b1-f32b0073c13a)

## 8. Questions

### 8.1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? 

Le "Flexible Single Master Operation" est un modèle d'Active Directory qui permet de créer des rôles permettant de garantir que le domaine puisse assurer sa fonction première (l'authentification et les autorisations accordés aux utilisateurs) sans interruption. 

Différents rôles peuvent être configurés : 
- RID Master
- PDC Emulator
- Domain Naming Master
- Infrastructure Master

### 8.2. Qu’est-ce qu’une GPO ? A quoi ça sert ?

Une "Group Policy Objects" correspond à un ensemble de paramètres qui sont communs pour un groupe d'utilisateurs auquel le GPO a été attribué. 

Une GPO permet d'attribuer certains rôles (NTP, connexion RDP) ou de configurer certaines règles obligatoires comme une obligation de matcher une certaine complexité pour le mot de passe de l'utilisateur. 

### 8.3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group ? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope ?

- Security Group : permet de donner des permissions d'accès aux ressources partagées pour les utilisateurs du groupe

- Distribution Group : permet de créer une liste de distribution de mail

Il existe 3 scopes pour un Security Group : 
- Domain local : groupe utilisable seulement dans le domaine dans lequel il a été créé
- Global : groupe utilisable seulement dans l'Active Directory dans lequel il a été créé
- Universal : groupe utilisable dans tout le forest de l'Active Directory