# Contexte 

Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 2 du cours T3012 - Administration des réseaux (Pratique).

# Procédure

## 1. Tableau d'informations sur les interfaces réseaux

## 2. Création de bridges Linux

Pour créer un bridge Linux nous avons sélectionner le menu correspondant dans l'onglet Network. Lorsque le menu contextuel est apparu, nous avons du remplir les différents champs contenant les différents champs permettant de créer le bridge(name, ipv4/CIDR, Gateway ipv4, autostart, VLAN aware, bridge ports, ipv6/CIDR, comment, Gateway ipv6).

Comme nous avons 2 hyperviseurs différents, il faut créer un bridge pour chaque 

### 2.1 Création du bridge "san"

Le bridges que nous avons crées pour les 2 hyperviseurs ont pour nom "san". Il faut que celui de l'hyperviseur "hyp-stu-241" ait l'adresse ipv4 10.250.2.24.

### 2.2 Création du bridge "migration"

### 2.3 Création du bridge "lan"

## 3. Création du cluster 

## 4. Configuration du SAN

## 5. Validation

## Migration d'une machine virtuelle

Après avoir réaliser les étapes de migration de la machine virtuelle VM2, nous pouvons observer que VM1 se trouve toujours sur notre premier hyperviseur "hyp-stu-241", tandis que VM2 se trouve sur notre deuxième hyperviseur "hyp-stu-242".

<img src="https://github.com/user-attachments/assets/9b366fd1-644e-4322-884d-72fd27be5b57" width="49%" height="150px"/>
<img src="https://github.com/user-attachments/assets/310bc792-df6a-4aa0-915e-d69e25d89f28" width="49%" height="150px"/>




