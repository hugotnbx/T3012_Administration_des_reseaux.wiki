# Contexte 

Ce document explique en détails la procédure à suivre pour installer Windows Server 2022 sur une machine virtuelle.

# Procédure 

## 1. Configuration du langage et du clavier

Une fois la machine virtuelle démarrée, la première chose à faire est de choisir la langue, la zone et le clavier à installer.

<img src="https://github.com/user-attachments/assets/e2f70d44-ea86-4ccd-aa96-4c8fc69e6875" width="80%">

## 2. Choix du système d'exploitation à installer

Nous cliquons sur le bouton "Install" pour démarrer le processus d'installation de Windows Server 2022.

<img src="https://github.com/user-attachments/assets/9d985eab-b78c-45e0-ad9a-b4c31122a8b4" width="80%">

Nous pouvons ici choisir la version de Windows Server à installer. Nous allons installer la deuxième option qui correspond à la version avec interface graphique standard de Windows Server 2022.  

<img src="https://github.com/user-attachments/assets/2fc0a345-a2cf-49c6-8307-7c4b73004b94" width="80%">

Pour continuer l'installation, nous acceptons les termes du contrat et nous cliquons sur le bouton "Next".

<img src="https://github.com/user-attachments/assets/d422a6ef-ccf1-49ec-9d27-42afc4b5d189" width="80%">

Pour le choix du type d'installation, nous choisissons l'option "Custom" afin de seulement installer le système d'exploitation.

<img src="https://github.com/user-attachments/assets/225b8882-34d8-41ff-91e8-5eee155696ca" width="80%">

## 3. Installation du driver VirtIO

Nous devons ensuite charger le driver où le système d'exploitation sera installé. Pour ce faire, nous cliquions sur l'option "Load driver". 

<img src="https://github.com/user-attachments/assets/d2524990-4c8b-4cad-ae8a-e877c4bc2036" width="80%">

Nous fermons ce pop-up et cliquons sur le bouton "Browse".

<img src="https://github.com/user-attachments/assets/a440effb-0adc-4121-a2c6-034f82b3bef8" width="80%">

Dans le disque D, nous nous déplaçons dans le dossier "amd64" et sélectionnons le dossier "2k22" pour la version 2022 de Windows Server.

<img src="https://github.com/user-attachments/assets/52e2ac7b-7eaa-4910-b2a2-90bba2d91c09" width="80%">

Nous pouvons ensuite choisir le driver VirtiO de Red Hat et l'installer.

<img src="https://github.com/user-attachments/assets/e3df1b83-660f-450c-8a0e-6f4e4d724536" width="80%">

Nous pouvons maintenant installer le système d'exploitation sur le drive disponible.

<img src="https://github.com/user-attachments/assets/3e2e606c-dfcc-4abe-af21-9a70b2dd82a0" width="80%">

_L'installation va ensuite prendre un peu de temps et le système d'exploitation redémarre à la fin de celle-ci._

## 4. Choix du mot de passe de l'administrateur

À la fin de l'installation de Windows Server 2022,  nous choisissons le mot de passe pour le compte administrateur.

<img src="https://github.com/user-attachments/assets/e3067ed3-fa11-4760-987e-8c05b330a777" width="80%">

La machine redémarre et l'installation est terminée. L'utilisateur "Administrator" peut se connecter à son compte. 

<img src="https://github.com/user-attachments/assets/b97522d5-71b6-497f-bff6-d6c18839d931" width="80%">