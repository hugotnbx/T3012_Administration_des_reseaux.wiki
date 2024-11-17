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

![Capture d'écran 2024-11-06 144004](https://github.com/user-attachments/assets/5498fcd3-c1e1-4595-b3c4-f8f67aa2b37d)

Un pop-up de confirmation s'affiche et il nous suffit d'entrer le nom du volume ZFS et de cliquer sur le bouton "Remove" afin de confirmer la suppression.

![image](https://github.com/user-attachments/assets/b59a26ed-88bb-45e9-91e7-627fbe871438)

Nous allons ensuite également le supprimer dans l'onglet "Storage" de notre cluster "Datacenter".

![Capture_decran_2024-11-06_144115](https://github.com/user-attachments/assets/70e22e6b-bcb9-41a6-bbed-7be9b800d65b)

### Création d'un nouvel espace de stockage de type Directory

Nous allons donc créer 2 espaces de stockage de type Directory afin de remplacer le ZFS.

Nous créons le premier sur notre hyperviseur "hyp-stu-241". Pour ce faire, nous allons dans l'onglet "Disks", puis dans l'onglet "Directory". 
Nous cliquons ensuite sur le bouton "Create: Directory" et choisissons le premier disque disponible sur lequel le stocker. 

![image](https://github.com/user-attachments/assets/9d8d4dcb-9b9d-4143-8e65-cc502eee627c)

Nous allons créer le deuxième sur le cluster. Dans l'onglet "Storage", nous cliquons sur le bouton "Add" et choisissons l'option "Directory".

![image](https://github.com/user-attachments/assets/8b022519-6e3a-4099-a0b2-bcb2be000c3c)

Nou choisissons les deux hyperviseur dans "Node" afin que les deux puissent accéder à cet espace de stockage et nous choisissons ISO image pour le "Content" car cet espace servira à stocker les images ISO des machines virtuelles.

![image](https://github.com/user-attachments/assets/4c54b5d9-79ba-4ca8-a644-3b15050e4fd4)

## 1. Création des machines virtuelles Windows Server 2022

### 1.1. Téléchargements des images ISO

Nous allons ensuite ensuite télécharger une image Linux pour créer nos machines virtuelles. Pour ce faire, nous nous rendons dans le dossier "Storage" qui se trouve en dessous de notre hyperviseur, puis dans "local (hyp-stu-241)". Nous allons ensuite dans l'onglet "ISO Images" et nous cliquons sur le bouton "Download from URL".

Afin de pouvoir créer les machines virtuelles Windows Server 2022, nous allons devoir télécharger deux ISO : 
- L'image de la machine virtuelle Windows Server 2022 : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US
- L'image d'un matériel virtuel de type "virtio" qui nous permettra d'ajouter des drivers dans Windows : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

Pour télécharger ces images, nous nous rendons dans le dossier "Storage" qui se trouve en dessous de notre hyperviseur, puis dans l'espace de stockage Directory que nous avons précédemment créé. Nous allons ensuite dans l'onglet "ISO Images" et nous cliquons sur le bouton "Download from URL".

![Capture d'écran 2024-11-06 154010](https://github.com/user-attachments/assets/c261f519-2a5b-4a21-984b-38d2948bab21)

![Capture d'écran 2024-11-06 155425](https://github.com/user-attachments/assets/f9d87c9c-73aa-49a4-b80c-1df518facecc)

### 1.2. Création des machines virtuelles

Dans le cadre de l'Active Directory, nous allons créer 2 machines virtuelles Windows Server 2022. Une des deux jouera le rôle de serveur et donc de contrôleur de domaine, et l'autre sera un simple client du domaine.

Nous avons créer les 2 machines virtuelles Windows Server 2022 en appliquant la procédure se trouvant à [ce lien](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Création-d'une-machine-virtuelle-Windows-Server-2022).

## 2. Installation du système d'exploitation Windows Server 2O22 sur les machines virtuelles

Une fois qu'on a crées et lancés les VMs un menu contextuel apparaît et nous demande de choisir la langue, la time zone ainsi que le clavier à installer.

![langueWindows](https://github.com/user-attachments/assets/e2f70d44-ea86-4ccd-aa96-4c8fc69e6875)

Par la suite, le menu nous propose un bouton permettant d'installer windows. En cliquant dessus 
![installer](https://github.com/user-attachments/assets/9d985eab-b78c-45e0-ad9a-b4c31122a8b4)

Nous enchaînons avec le menu des drivers à installer. Nous avons choisi le driver VirtiO de Red Hat que nous avons installé préalablement.


![diver](https://github.com/user-attachments/assets/e3df1b83-660f-450c-8a0e-6f4e4d724536)

Après avoir choisi le driver d'installation, une clause concernant l'installation de Windows apparaît.

![accepter](https://github.com/user-attachments/assets/d422a6ef-ccf1-49ec-9d27-42afc4b5d189)

Une fois que nous avons lu et choisi d'accepter la clause d'installation, nous pouvons choisir la version de Windows à installer. Dans notre cas nous avons choisi le Windows Server 2022 Standard Evaluation (Desktop Experience) afin d'avoir accès à un GUI.  


![Capture_decran_2024-11-06_161641](https://github.com/user-attachments/assets/2fc0a345-a2cf-49c6-8307-7c4b73004b94)


Pour le choix du type d'installation que nous devons faire, nous avons choisi la méthode Custom.

![option](https://github.com/user-attachments/assets/225b8882-34d8-41ff-91e8-5eee155696ca)

Après avoir choisi la méthode custom il faut définir le driver qu'on va utiliser pour l'installation. Nous pouvons choisir un local driver en cliquant sur le bouton associé. Par la suite nous allons dans VirtiO, puis le dossier amd64. Nous cherchons le dossier 2K22 qui va nous servir à installer Windows Server 2022.

![localDriver](https://github.com/user-attachments/assets/d2524990-4c8b-4cad-ae8a-e877c4bc2036)
![Capture_decran_2024-11-06_161833](https://github.com/user-attachments/assets/a440effb-0adc-4121-a2c6-034f82b3bef8)
![2k22](https://github.com/user-attachments/assets/52e2ac7b-7eaa-4910-b2a2-90bba2d91c09)

On choisit le drive sur lequel installer le système d'exploitation.
![drive0](https://github.com/user-attachments/assets/3e2e606c-dfcc-4abe-af21-9a70b2dd82a0)

À la fin de l'installation de Windows, on doit choisir le mot de passe de l'administrateur.La machine redémarre et lance la page de connexion pour un utilisateur. 

![admin](https://github.com/user-attachments/assets/e3067ed3-fa11-4760-987e-8c05b330a777)

![login](https://github.com/user-attachments/assets/b97522d5-71b6-497f-bff6-d6c18839d931)



## 3. Configuration du Server Domain Controller

Une fois l'installation de Windows accomplie sur la VM WINDOWS-SERVER, nous pouvons passer à la configuration du Server Domain Controller. Au lancement de la machine nous pouvons choisir le Server Manager. Il y'a plusieurs sections à notre disposition tels que Dashboard, Local Server, All Servers et File and Storage Services.

La première chose à faire est de changer le nom et le fuseau horaire de notre serveur. En allant dans la section Local Server nous observons que le nom par défaut de l'ordinateur est WIN-4RIRT7A9GLV et son fuseau horaire est réglé sur le (UTC-8:00)Pacific Time (US & Canada). (Le processus pour changer de nom et de fuseau horaire est le même pour WIN-CLIENT et WIN-SERVER, nous allons utiliser les photos de la démarche de WIN-CLIENT pour illustrer nos propos.) 

![server_manager](https://github.com/user-attachments/assets/3f1c71e6-c9eb-49f0-ba63-8ada271cf9db)

![name](https://github.com/user-attachments/assets/cd1af0b2-5cd0-4a3a-8115-0b972e58f2a9)

![nom](https://github.com/user-attachments/assets/955c2de0-ef32-484f-b9fd-3a0699863ae8)

![timeZone](https://github.com/user-attachments/assets/830d6618-d6de-4d4d-bfaf-0fec23cb2f3c)


La deuxième étape à effectuer est de donner une adresse IP statique à notre serveur. Pour cela, nous devons d'abord installer une carte réseau (NIC) sur notre VM. Pour installer une NIC sur notre VM, nous devons retourner sur le driver VirtiO et utiliser le wizard "virtio-win-gt-x64".

![wizardLocation](https://github.com/user-attachments/assets/b32e3f82-268b-452e-b575-bc493eae8795)

![startWiz](https://github.com/user-attachments/assets/fdc7e3da-1869-4ca6-b3fb-9a35244ebcb7)

![Terms](https://github.com/user-attachments/assets/3ef0cb66-ca9f-4800-8145-6d83a83ded36)

Après avoir accepté les termes d'installation, nous avons une liste de fonctionnalités qui apparaît. Nous allons installer celui qui s'intitule Network. Nous pouvons ensuite appuyer sur le bouton installer.

![network](https://github.com/user-attachments/assets/761f14d7-790c-46df-b216-7261f600f3f4)

![installer](https://github.com/user-attachments/assets/12dd4bb3-3196-482f-af84-4772ee30c1fa)

Une fois l'installation terminé, nous pouvons voir que dans le section Network and Internet qui se trouve dans les paramètres Windows qu'il y'a un périphérique "Ethernet" qui est apparu. En choisissant le bouton propriété nous pouvons accéder a une liste avec plusieurs fonctionnalités. Il faut choisir Internet Protocol Version 4 (TCP/IPv4) puis le bouton propriété afin de pouvoir éditer son adresse ipv4. À la fin de ce processus il faut redémarrer notre VM et nous pourrons nous connecter à un internet.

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


## 4. Gestion de l'Active Directory (AD)



Pour gérer les différents rôles de notre active directory, 

## 5. Gestion du Domaine

## 6. Questions

> 1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.
> 2. Qu’est-ce qu’une GPO? A quoi ça sert?
> 3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?