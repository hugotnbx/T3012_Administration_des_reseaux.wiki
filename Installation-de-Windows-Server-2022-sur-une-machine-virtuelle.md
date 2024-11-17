# Contexte 

Ce document explique en détails la procédure à suivre pour installer Windows Server 2022 sur une machine virtuelle.

# Procédure 

Une fois la machine virtuelle démarrée, la première chose à faire est de choisir la langue, la zone et le clavier à installer.

<img src="https://github.com/user-attachments/assets/e2f70d44-ea86-4ccd-aa96-4c8fc69e6875" width="80%">

Ensuite, nous cliquons sur le bouton "Install" pour démarrer le processus d'installation de Windows Server 2022.

<img src="https://github.com/user-attachments/assets/9d985eab-b78c-45e0-ad9a-b4c31122a8b4" width="80%">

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
