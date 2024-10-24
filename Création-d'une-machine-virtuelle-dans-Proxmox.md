# Contexte 

Ce document explique en détails la procédure à suivre pour créer une machine virtuelle dans Proxmox.

# Procédure 

## General

Pour commencer la création d'une machine virtuelle, nous nous rendons dans l'onglet "Virtual Machine" et nous appuyons sur le bouton "Create VM". 

Ensuite, nous choisissons le node dans lequel nous allons créer la machine virtuelle, son ID et son nom : 
* Node : hyp-stu-241
* VM ID : 101
* Name : VM1

![Capture d'écran 2024-10-24 084354](https://github.com/user-attachments/assets/ba040628-c98e-4be3-84e0-a2615f5ac472)

## OS

Dans la partie "OS", nous choisissons l'image ISO que nous souhaitons utiliser pour créer la machine virtuelle.

![Capture d'écran 2024-10-24 084411](https://github.com/user-attachments/assets/a3ba6d66-a49e-4480-a817-457a038ed22e)

## System

Dans la partie "System", nous gardons les paramètres par défaut.

![Capture d'écran 2024-10-24 084436](https://github.com/user-attachments/assets/414d8cbe-5d94-49ff-888b-7662bb30464e)

## Disks

Dans la partie "Disks", nous changeons la taille du disque à 4 GiB maximum. Pour les autres paramètres, nous gardons les valeurs par défaut.

![Capture d'écran 2024-10-24 084454](https://github.com/user-attachments/assets/dd69404f-592c-472e-927d-abde71d63270)

## CPU

Dans la partie "CPU", nous gardons les paramètres par défaut.

![Capture d'écran 2024-10-24 084504](https://github.com/user-attachments/assets/386c0879-b07a-4eab-a8c7-5c23a97fecdb)

## Memory

Dans la partie "Memory", nous gardons les paramètres par défaut.

![Capture d'écran 2024-10-24 084518](https://github.com/user-attachments/assets/7011784a-5997-4615-8f83-5d725bec3a42)

## Network

Dans la partie "Network", nous choisissons le Bridge auxquel nous voulons que la machine virtuelle soit connecté.

![Capture d'écran 2024-10-24 084540](https://github.com/user-attachments/assets/bfde00f0-2ee0-45f6-a053-5d443689eca7)

Ensuite, nous pouvons vérifier les paramètres de la machine virtuelle via le tableau présenté. Si les informations sont correctes, nous appuyons sur le bouton "Finish" pour créer la machine virtuelle.

![Capture d'écran 2024-10-24 084552](https://github.com/user-attachments/assets/82232e8f-667e-4ad4-a02f-cbcd852081f0)