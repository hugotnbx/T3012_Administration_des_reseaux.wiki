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

Dans la partie "OS", nous sélectionnons l'image ISO SERVER située sur le stockage DIR-241 et ajoutons un driver Virtio en choisissant l'image ISO correspondante.
![image](https://github.com/user-attachments/assets/fa9926b3-c65d-4676-b747-c7f16a4b03a2)

## System

Dans la section System, nous sélectionnons Spice comme carte graphique et choisissons DIR-241 pour le stockage EFI et TPM

![image](https://github.com/user-attachments/assets/116f51e5-9db3-44f0-acef-e671066a56d0)

## Disks

Dans la partie "Disks", nous changeons la taille du disque à 50 GiB maximum. Pour les autres paramètres, nous gardons les valeurs par défaut.

![image](https://github.com/user-attachments/assets/8c1e617c-1718-4669-8bad-163470c5aa94)

## CPU

Dans la partie "CPU", nous gardons les paramètres par défaut.

![image](https://github.com/user-attachments/assets/c6c179f7-6182-4d4b-8401-15f835dac6b2)

## Memory

Dans la partie "Memory", nous lui donnons 4 GiB.

![image](https://github.com/user-attachments/assets/b20fa1fa-3893-43cc-8e3b-9c8b6fac8567)

## Network

Dans la partie "Network", nous choisissons le Bridge Lan et le Vlan 243.

![image](https://github.com/user-attachments/assets/6096aa66-51b5-4c0a-a8ce-cbad0c7d377f)

Ensuite, nous pouvons vérifier les paramètres de la machine virtuelle via le tableau présenté. Si les informations sont correctes, nous appuyons sur le bouton "Finish" pour créer la machine virtuelle.

![image](https://github.com/user-attachments/assets/e82dbc54-bd53-4602-b612-c06fa4f57a06)