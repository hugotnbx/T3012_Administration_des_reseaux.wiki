# Contexte 

Ce document explique en détails la procédure à suivre pour créer une machine virtuelle Windows Server 2022.

# Procédure 

## General

Pour commencer la création d'une machine virtuelle, nous nous rendons dans l'onglet "Virtual Machine" et nous appuyons sur le bouton "Create VM". 

Ensuite, nous choisissons le node dans lequel nous allons créer la machine virtuelle, son ID et son nom : 
* Node : hyp-stu-241
* VM ID : 103
* Name : WIN-SERVER

![Capture_decran_2024-11-06_160833](https://github.com/user-attachments/assets/21921105-a832-4ac0-a492-87747a6e87d4)

## OS

Dans la partie "OS", nous sélectionnons l'espace de stockage DIR-241 pour le "Storage" et nous choisissons l'image ISO "SERVER" qui est l'image de Windows Server 2022 qui est stockée sur ce disque. Nous pouvons ensuite ajouter un driver Virtio en cochant la case "Add additional drive for VirtIO drivers" et en choisissant l'ISO correspondante qui est également stockée sur DIR-241.

![image](https://github.com/user-attachments/assets/fa9926b3-c65d-4676-b747-c7f16a4b03a2)

## System

Dans la partie "System", nous sélectionnons SPICE comme carte graphique et choisissons l'espace de stockage DIR-241 pour le stockage EFI et TPM.

![image](https://github.com/user-attachments/assets/116f51e5-9db3-44f0-acef-e671066a56d0)

## Disks

Dans la partie "Disks", nous changeons la taille du disque à 50 GiB maximum. Pour les autres paramètres, nous gardons les valeurs par défaut.

![Capture d'écran 2024-11-17 195406](https://github.com/user-attachments/assets/f337128f-cd52-43a3-9a22-74e41f8a21de)

## CPU

Dans la partie "CPU", nous gardons les paramètres par défaut.

![image](https://github.com/user-attachments/assets/c6c179f7-6182-4d4b-8401-15f835dac6b2)

## Memory

Dans la partie "Memory", nous lui allouons 2 GiB de RAM.

![Capture d'écran 2024-11-17 195826](https://github.com/user-attachments/assets/03c62b27-f417-42f4-bcce-69973bd999b9)

## Network

Dans la partie "Network", nous choisissons le Bridge Lan et le Vlan 243.

![image](https://github.com/user-attachments/assets/6096aa66-51b5-4c0a-a8ce-cbad0c7d377f)

Ensuite, nous pouvons vérifier les paramètres de la machine virtuelle via le tableau présenté. Si les informations sont correctes, nous appuyons sur le bouton "Finish" pour créer la machine virtuelle.

![Capture d'écran 2024-11-17 200104](https://github.com/user-attachments/assets/cc68bc0a-4f6c-4b9d-832d-1198f890519f)