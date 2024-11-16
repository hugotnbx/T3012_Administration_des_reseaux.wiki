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

* La suppression de l'espace de stockage précédemment créé sur les disques locaux des hyperviseurs.

* La suppression de l'espace de stockage ZFS.

Pour effectuer cette opération, accédez à l'un des deux hyperviseurs nommés hyp-stu-24X. Rendez-vous dans l'onglet ZFS, sélectionnez l'option More(en haut a droite), puis cliquez sur Destroy. Une fenêtre de confirmation s’affichera, où il faudra valider l’action en cliquant sur le bouton correspondant.

![image](https://github.com/user-attachments/assets/b59a26ed-88bb-45e9-91e7-627fbe871438)

![Capture_decran_2024-11-06_144115](https://github.com/user-attachments/assets/70e22e6b-bcb9-41a6-bbed-7be9b800d65b)

* La création d'un nouvel espace de stockage de type Directory.


![image](https://github.com/user-attachments/assets/9d8d4dcb-9b9d-4143-8e65-cc502eee627c)

![image](https://github.com/user-attachments/assets/8b022519-6e3a-4099-a0b2-bcb2be000c3c)

![image](https://github.com/user-attachments/assets/4c54b5d9-79ba-4ca8-a644-3b15050e4fd4)


## 1. Installations des VMs sous "Windows Server 2022"

## 2. Configuration du Server Domain Controller

## 3. Gestion de l'Active Directory (AD)

## 4. Gestion du Domaine

## 5. Question

> 1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.
> 2. Qu’est-ce qu’une GPO? A quoi ça sert?
> 3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?