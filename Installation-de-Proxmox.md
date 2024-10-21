# Contexte 

Ce document explique en détails la procédure à suivre pour installer Proxmox via le GUI.

# Procédure 

Pour pouvoir utiliser un hyperviseur Proxmox sur lequel nous pourrons ensuite créer nos propres machines virtuelles, il faut d'abord l'installer. Nous allons le faire via le GUI.

Voici les différentes étapes d'installation à suivre : 

1) Choisir l'installation avec GUI.

![Capture d'écran 2024-10-21 145332](https://github.com/user-attachments/assets/6466cf2e-66be-4e5b-820f-68a09bbe250e)

2) Accepter la licence.

![Capture d'écran 2024-10-21 145408](https://github.com/user-attachments/assets/b01bc422-f384-43d5-b250-151326d07a71)

3) Choisir le disque de 8 Go.

![Capture d'écran 2024-10-21 145450](https://github.com/user-attachments/assets/6af50590-6f99-4c9d-a6cb-8c00e467d035)

4) Choisir les informations de location : 
* Country : Belgium
* Time zone : Europe/Brussels
* Keyboard layout : Belgium-French 

![Capture d'écran 2024-10-21 145522](https://github.com/user-attachments/assets/ef3a2759-b031-4bfe-89aa-0028d6e033e7)

5) Choisir un mot de passe et préciser une adresse mail pour les éventuels alertes importantes.

![Capture d'écran 2024-10-21 145651](https://github.com/user-attachments/assets/47fd0bc4-6e50-4352-b304-2dee4fe554ee)

6) Réaliser la configuration IP : 
* Management Interface : enp6s18 
* Hostname (FQDN) : hyp-stu-241.ephec.lab
* IP Address: 172.16.0.24/24
* Gateway : 172.16.0.1
* DNS Server : 1.1.1.1

_Attention : il faut bien faire attention de choisir l'interface connecté au Bridge "mgmt". Il faut donc choisir le "enp6s" dont la MAC adresse correspond à celle du Bridge "mgmt". Les MAC adresses des Bridges sont visibles dans l'onglet "Hardware" de la machine virtuelle._

![Capture d'écran 2024-10-21 150326](https://github.com/user-attachments/assets/f5667d2f-2c1c-4357-b2aa-5977a6a6fafc)

7) Après avoir vérifier les informations de configuration via le tableau, appuyer sur le bouton "Install" pour finaliser l'installation de Proxmox.

![Capture d'écran 2024-10-21 150336](https://github.com/user-attachments/assets/b5c1242f-6e19-4ae2-9ba1-0e7841298b14)

8) Il est possible qu'un message d'avertissement concernant un faible espace de stockage apparaisse, il ne faut pas en tenir compte et appuyer sur OK.

![Capture d'écran 2024-10-21 150416](https://github.com/user-attachments/assets/a1e2ff1c-bbcf-4652-a60e-2b045d9db6f0)