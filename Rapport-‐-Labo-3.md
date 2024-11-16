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

## 2. Configuration du Server Domain Controller

## 3. Gestion de l'Active Directory (AD)

## 4. Gestion du Domaine

## 5. Question

> 1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.
> 2. Qu’est-ce qu’une GPO? A quoi ça sert?
> 3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?