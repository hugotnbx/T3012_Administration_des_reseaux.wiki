# Contributeurs

* NEUT Hugo (hneut202216)
* TROONBEECKX Hugo (hugotnbx)
* ZHENG Weili (0ropo)

# Contexte 

Ce rapport explique en détails la procédure à suivre pour réaliser le Labo 2 du cours T3012 - Administration des réseaux (Pratique).

# Procédure

## 0. Prérequis

_Les configurations suivantes sont réalisées dans la continuité du [Labo 1](https://github.com/hugotnbx/T3012_Administration_des_reseaux/wiki/Rapport-%E2%80%90-Labo-1#proc%C3%A9dure)._

Pour le moment, nous avons un hyperviseur nommé "hyp-stu-241" qui héberge trois machines virtuelles. Pour ce labo, nous avons créer un deuxième hyperviseur "hyp-stu-242" auquel nous avons attribué l’IP suivante : 172.16.0.224.

Lors de l’installation du système d’exploitation Proxmox sur un hyperviseur, le système est configuré par défaut pour utiliser le dépôt payant (qui permet de recevoir les mises à jour de sécurité). Toutefois, il est possible de ne pas payer tout en conservant ces mises à jour. Pour ce faire, nous nous connectons au CLI de chacun de nos hyperviseurs, et nous supprimons le contenu du dossier `/etc/apt/sources.list.d`

<img src="https://github.com/user-attachments/assets/4446b644-5961-4d15-bf0e-e7aeb035a1a8" width="80%">

Pour supprimer tout le contenu du dossier, nous utilisons la commande suivante : `rm /etc/apt/sources.list.d/*`

<img src="https://github.com/user-attachments/assets/a7bc02cb-74d2-483e-b9b4-e1ca6f5813bd" width="80%">

Ensuite, nous devons remplacer le contenu du fichier `/etc/apt/sources.list` par le contenu ci-dessous : 

```
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
# Proxmox VE pve-no-subscription repository provided by proxmox.com,
# NOT recommended for production use
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
# security updates
deb http://security.debian.org/debian-security bookworm-security main contrib
```
## 1. Tableau d'informations sur les interfaces réseaux

### Hyperviseur "hyp-stu-241"

| Interface réseau | MAC adresse | Bridge Linux associé |
| ------- | -------------- | -------------- |
| enp6s18 | bc:24:11:5e:la:6a | vmbr0 |
| enp6s19 | bc:24:11:52:25:3c | migration |
| enp6s20 | bc:24:11:bf:77:a6 | san |
| enp6s21 | bc:24:11:5e:la:6a | lan |

### Hyperviseur "hyp-stu-242"

| Interface réseau | MAC adresse | Bridge Linux associé |
| ------- | -------------- | -------------- |
| enp6s18 | bc:24:11:e4:8e:b9 | vmbr0 |
| enp6s19 | bc:24:11:63:e5:5c | migration |
| enp6s20 | bc:24:11:70:0a:61 | san |
| enp6s21 | bc:24:11:cd:35:24 | lan |

## 2. Création de bridges Linux

Comme nous avons maintenant deux hyperviseurs, nous avons répété les étapes ci-dessous sur chacun des hyperviseurs.

Pour créer un bridge Linux, nous avons sélectionner le menu correspondant dans l'onglet "Network". Lorsque le menu contextuel est apparu, nous avons rempli les différents champs permettant de créer le bridge (name, ipv4/CIDR, Gateway ipv4, autostart, VLAN aware, bridge ports, ipv6/CIDR, comment, Gateway ipv6).

### 2.1 Création du bridge "san"

Ce bridge est utilisé pour la gestion du stockage entre les hyperviseurs. Nous lui donnons pour nom "san". Nous attribuons l'adresse IP 10.250.2.24 à celui de l'hyperviseur "hyp-stu-241" et l'adresse IP 10.250.2.224 à celui de l'hyperviseur "hyp-stu-242". Pour le "Bridge ports", nous le lions avec l'interface physique qui est connecté au réseau "san". Nous devons ensuite cocher la case "Advanced" afin de pouvoir changer le MTU à 9000.

Nous changeons le MTU à 9000 afin de faire en sorte que chaque paquet transporte plus de données. Cela permet d'améliorer les performances car les composants réseau (par exemple les switchs) ont moins de paquets à traiter. Cela sert donc à transporter de grandes trames, ce qui réduit le temps de traitement car il y a tout simplement moins de trames à traiter. Le CPU voit également sa charge diminuer.

<img src="https://github.com/user-attachments/assets/b125f822-a18b-4ce0-93d1-d5cff0c33390" width="80%">

_Si une erreur apparait pour le MTU, il faut aller changer le MTU de l'interface physique à 9000 également._

<img src="https://github.com/user-attachments/assets/f2bef4ca-aeeb-4e43-b7fa-e9104c397d62" width="80%">

### 2.2 Création du bridge "migration"

Ce bridge est utilisé pour la migration des machines virtuelles entre les hyperviseurs. Nous lui donnons pour nom "migration". Nous attribuons l'adresse IP 10.250.24.24 à celui de l'hyperviseur "hyp-stu-241" et l'adresse IP 10.250.24.224 à celui de l'hyperviseur "hyp-stu-242". Pour le "Bridge ports", nous le lions avec l'interface physique qui est connecté au réseau "mig".

<img src="https://github.com/user-attachments/assets/d3e7e927-fb44-4673-aff6-dbcdd03b21aa" width="80%">

### 2.3 Création du bridge "lan"

Ce bridge est utilisé pour la communication entre les machines virtuelles des hyperviseurs. Nous lui donnons pour nom "lan". Pour ce bridge, nous n'attribuons pas d'adresses IP et nous cochons la case "VLAN aware" afin d'activer les VLANs. Pour le "Bridge ports", nous le lions avec l'interface physique qui est connecté au réseau "lan".

<img src="https://github.com/user-attachments/assets/628e5c43-01f8-4583-97f1-b9f4f826f811" width="80%">

## 3. Création du cluster 

### 3.1 Créer un cluster

Pour créer un cluster, il faut aller dans le menu principal. En choisissant le Datacenter puis choisir le premier hyperviseur, Proxmox nous propose une section "Cluster". Dans cette section il y aura un bouton créer un cluster.

Un menu contextuel va apparaître et nous demander de choisir le nom du Cluster ainsi que son réseau (nous choisissons le bridge "migration"). Nouss appuyons ensuite sur le bouton "Create Cluster" pour clôturer la création du cluster.

<img src="https://github.com/user-attachments/assets/e6984694-0279-4f6d-a751-2aedb695e9b1" width="80%">

Après avoir créé le cluster, nous pouvons copier les informations de celui-ci afin de pouvoir les utiliser sur l'autre hyperviseur pour qu'il puisse également le rejoindre.

<img src="https://github.com/user-attachments/assets/f0f97ab3-d001-4527-a3bd-c92109ba7f30" width="80%">

### 3.2 Rejoindre un cluster

Pour rejoindre un cluster, nous sélectionnons le deuxième hyperviseur "hyp-stu-242" qui sera le deuxième noeud du cluster.

Dans la l'onglet "Cluster", nous pouvons appuyer sur le bouton "Rejoindre un cluster", un menu contextuel va apparaître et nous demander d'entrer les informations du cluster. Nous collons les informations que nous avons copier à l'étape précédente et nous appuyons ensuite sur le bouton "Join" afin de rejoindre le cluster. 

<img src="https://github.com/user-attachments/assets/f0f6a1de-ac99-42a6-a015-11c6e4edf0f7" width="80%">

## 4. Configuration du SAN

Pour la configuration du SAN, nous allons dans le Datacenter et nous choisissons l'onglet "Storage". En cliquant dessus, un menu déroulant "add" apparait et nous propose plusieurs choix, nous choisissons l'option "iSCSI".

Lorsque on ajoute un nouveau iSCSI un menu contextuel apparaît en nous demandant de remplir différent champs : ID, Portal, Target, Nodes, Enable, Use LUNs. 

Le portail du iSCSI est le 10.250.2.1 comme nous sommes dans l'hyperviseur n°2. Nous devons aussi nous assurer que l'option "Nodes" soit bien mise sur "All (No restrictions)". La target doit correspondre à celui de notre groupe qui est le "Iqn.2005-10.org.freenas.ctf:group24".

<img src="https://github.com/user-attachments/assets/425c2516-17c1-45c1-908f-e444af871e8a" width="80%">

Ensuite, nous allons créer un LVM qui nous permettra de stocker les disques virtuels. Pour ce faire,  nous allons dans le Datacenter et nous choisissons l'onglet "Storage". En cliquant dessus, un menu déroulant "add" apparait et nous propose plusieurs choix, nous choisissons l'option "iSCSI". 

Un menu contextuel apparait avec les champs suivants : ID, Base storage, Base volume, Volume group, Content, Nodes, Enable, Shared, Wipe Removed Volumes.

Pour le "Base Storage", nous sélectionnons l'iSCSI que nous venons de créer. Pour le "Base volume", nous choisissons celui correspondant au numéro de notre groupe (24). Nous cochons l'option "Shared" et nous vérifions que l'option "Nodes" soit bien mise sur "All (No restrictions)".

<img src="https://github.com/user-attachments/assets/ab036cf6-7bc8-4850-a60f-086246be947c" width="80%">

## 5. Migration d'une machine virtuelle

### 5.1 Migration

Nous allons maintenant migrer une de nos machines virtuelles qui est actuellement hébergée sur l'hyperviseur "hyp-stu-241" sur l'hyperviseur "hyp-stu-242" afin de faire de la répartition de charges. Nous allons ici migrer VM2.

Pour ce faire, nous allons faire un clique droit sur VM2 et cliquer sur le bouton "Migrate".

<img src="https://github.com/user-attachments/assets/16607149-a851-41f8-bddc-4f0e7866e212" width="80%">

Ensuite, dans l'option "Target node" qui représente le noeud du cluster vers lequel nous voulons migrer VM2, nous choisissons l'hyperviseur "hyp-stu-242". 

<img src="https://github.com/user-attachments/assets/3526dfd9-48ef-495a-bd87-b9e4572c8ac5" width="80%">

Nous pouvons constater que le bouton "Migrate" n'est pas cliquable car la VM ne peut pas être migrée avec le "local CD/DVD". Pour résoudre ce problème, nous devons nous rendre dans l'onglet "Hardware" de la machine virtuelle VM2 et modifier le "CD/DVD Drive". Nous choisissons l'option "Do not use any media" afin de résoudre le problème. 

<img src="https://github.com/user-attachments/assets/9cf8bc68-108b-4e3a-8222-9570e78c9f3c" width="100%">

Après avoir réalisé cette manipulation, nous pouvons cliquer sur le bouton "Migrate" afin de migrer VM2 sur l'hyperviseur "hyp-stu-242".

<img src="https://github.com/user-attachments/assets/0bb5cf43-0e57-4e5f-8648-9dc36976a75e" width="100%">

Une fois que la page affiche "TASK OK", VM2 a correctement été migrée vers l'hyperviseur "hyp-stu-242" est est toujours bien actif.

<img src="https://github.com/user-attachments/assets/84a1b456-146a-4340-85f9-43cc9aabf5fc" width="100%">

### 5.2 Vérification

Après avoir réaliser les étapes de migration de la machine virtuelle VM2, nous pouvons observer que VM1 se trouve toujours sur notre premier hyperviseur "hyp-stu-241", tandis que VM2 se trouve sur notre deuxième hyperviseur "hyp-stu-242".

<img src="https://github.com/user-attachments/assets/04bbb062-c55b-4ec0-98bf-8b9b87da1bf3" width="80%">
<img src="https://github.com/user-attachments/assets/0bdad660-2e11-46fc-92dc-a8efdb5d26a1" width="80%">

## 6. Validation

Une fois l'une des machines virtuelles migrée sur le deuxième hyperviseur, nous vérifions que les machines virtuelles savent encore réaliser de la communication IP entre elles et avec internet.

<img src="https://github.com/user-attachments/assets/29d961c1-010f-4b39-b43f-6bedf50385c1" width="80%">

_Screenshot d'un ping de VM1 vers VM2._

<img src="https://github.com/user-attachments/assets/07c29a37-b92c-443f-975a-bbaca56d13b8" width="80%">

_Screenshot d'un ping de VM1 vers internet._

<img src="https://github.com/user-attachments/assets/99e826f9-9622-4ccc-88da-6d05942decd8" width="80%">

_Screenshot d'un ping de VM2 vers VM1._

<img src="https://github.com/user-attachments/assets/8da679ec-4368-4c5d-a9de-37aec13222b1" width="80%">

_Screenshot d'un ping de VM2 vers internet._

# Schéma réseau final

Voici un schéma représentant le réseau que nous obtenons après avoir réalisé le Labo 2 :

![Sans-titre-2024-05-15-1101](https://github.com/user-attachments/assets/71867fcc-ca41-4fb6-a692-574910cc888a)