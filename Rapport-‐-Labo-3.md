# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte

Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 3 du cours T3012 - Administration des réseaux (Pratique).

# Procédure


## 0. Prérequis 
_Les configurations suivantes sont réalisées dans la continuité du [Labo 2](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Rapport-%E2%80%90-Labo-2)._


Pour configurer l'infrastructure de ce Labo 3, il est nécessaire de procéder à quelques modifications sur le Labo 2. Ces mises à jour incluent :

### La suppression de l'espace de stockage précédemment créé sur les disques locaux des hyperviseurs.

### La suppression de l'espace de stockage ZFS.

Pour réaliser cette opération, il est nécessaire de suivre deux étapes de suppression.

La première consiste à accéder à l'un des deux hyperviseurs nommés hyp-stu-24X en se rendant dans l'onglet ZFS où il faudra cliquer sur l'option More située en haut à droite puis sur Destroy Une fenêtre de confirmation s'affichera et il faudra valider l'action en cliquant sur le bouton correspondant. Cette procédure doit être répétée sur le second hyperviseur.

![image](https://github.com/user-attachments/assets/b59a26ed-88bb-45e9-91e7-627fbe871438)



La deuxième étape se déroule dans Datacenter Il faut accéder à l'onglet Storage et supprimer le stockage de type ZFS qui avait été nommé VMs.

![Capture_decran_2024-11-06_144115](https://github.com/user-attachments/assets/70e22e6b-bcb9-41a6-bbed-7be9b800d65b)

### La création d'un nouvel espace de stockage de type Directory.

Cette opération s'effectue en deux étapes principales

Dans un premier temps, il faut créer un Directory sur chacun des hyperviseurs hyp-stu-24X Pour cela, accédez au menu Disks et sélectionnez l'onglet Directory Ensuite, créez un nouveau Directory en lui attribuant un nom qui fait référence à l'hyperviseur sur lequel il est situé. Répétez cette procédure pour le second hyperviseur.


![image](https://github.com/user-attachments/assets/9d8d4dcb-9b9d-4143-8e65-cc502eee627c)

La deuxième étape consiste à créer un Directory au niveau du Datacenter Pour ce faire, allez dans l'onglet Storage du Datacenter, cliquez sur Add, puis sélectionnez Directory Vous pourrez ensuite associer ce Directory aux deux hyperviseurs en lui attribuant le nom iso et en spécifiant qu'il sera utilisé pour stocker des images ISO.

![image](https://github.com/user-attachments/assets/8b022519-6e3a-4099-a0b2-bcb2be000c3c)

![image](https://github.com/user-attachments/assets/4c54b5d9-79ba-4ca8-a644-3b15050e4fd4)


## 1. Installation de Windows Server 2022

[Installer VM avec comme os Windows Server 2022](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Création-d'une-machine-virtuelle-Windows-Server-2022)

Dans le cadre de ce laboratoire, nous devons effectuer la démarche 2 fois. Une première fois pour créer la VM qui nous servira de serveur, et la seconde fois pour créer la VM qui nous servira de client.

### Création des VM Windows
Pour commencer nous allons dans le menu créer une nouvelle VM. Un menu contextuel va apparaître avec les différents champs à remplir.

Voici les différents options que nous avons rentrés pour les différents sections de la création d'une VM Windows:

* Général:
Dans cette section, nous avons choisi d'utiliser l'hyperviseur hyp-stu-241 comme node pour la VM. On lui a donné l'ID 103 et le nom de WIN-SERVER.
![general](https://github.com/user-attachments/assets/a1211b4c-5ce1-44d1-8ed5-f0c4bb7d8692)

* OS :
Dans la partie OS il faut préciser que le stockage se fait sur DIR-241. On choisit l'ISO Windows sur laquelle on construit notre VM serveur en précisant qu'il est du type Windows. Il ne faut pas oublier de cocher la case "add additional drive for VirtiO drivers" afin de rajouter notre fichier virtio-win.iso. 
![OS](https://github.com/user-attachments/assets/0dc385a9-ad48-43b6-bbb7-d57537947963)

* System :
Pour les informations systèmes, nous avons choisi d'utiliser SPICE en carte graphique, q35 pour machine, VirtiO SCSI single en SCSI Controller, OVMF(UEFI) pour le BIOS. Nous avons cocher les options add EFI Disk, Qemu Agent, Add TPM, ainsi que Pre-Enroll keys. Pour les options EFI Storage et le TPM Storage nous avons choisi d'utiliser le DIR-241. Pour le format nous l'avons laissé en QEMU image format(qcow2) et la version en 2.0.
![system](https://github.com/user-attachments/assets/df4aafed-51c6-48b1-9731-b086bd79d07e)

* Disks : 
Sur la section Disks nous avons laissé les options de bases pour la plupart es options. Cependant il faut s'assurer qu'on ne donne pas plus de 50 GB de stockage à notre disque virtuel et que le stockage se fasse sur DIR-241.
![windowsServer](https://github.com/user-attachments/assets/6bbec567-ee75-45d5-aef9-5a6633c6a525)

* CPU : 
Pour les options de la section CPU, nous avons laissé les options au minimum en fonction du matériel disponible.
![CPU les 2 VM](https://github.com/user-attachments/assets/08eb2e4a-6edc-4073-a1c7-9f3a6a54581b)

* Memory : 
Pour la mémoire nous l'avons mise à 2GB de ram car nous n'avons que 8GB de ram disponible.
![Capture_decran_2024-11-06_160925](https://github.com/user-attachments/assets/135e45b7-8389-4f8a-ba38-053cbcbad2cf)

* Network : 
C'est dans cette section que nous configurons les vlans pour chaque VM. 
![vlanVM1](https://github.com/user-attachments/assets/8499a912-6230-469d-ae04-fc5038deba44)

* Confirm : 
Dans cette section nous avons un récapitulatif des options que nous avons complétés.
![confirmVM1](https://github.com/user-attachments/assets/021705f0-97f7-45d4-a213-051e855e1926)

### Installation du système d'exploitation Windows sur les VMs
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


## 2. Configuration du Server Domain Controller

## 3. Gestion de l'Active Directory (AD)

## 4. Gestion du Domaine

## 5. Question

> 1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.
> 2. Qu’est-ce qu’une GPO? A quoi ça sert?
> 3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?