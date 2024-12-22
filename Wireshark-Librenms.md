## Trace Wireshark

L'objectif de cette trace est d'analyser et de comprendre les communications entre le serveur LibreNMS et les hyperviseurs, afin de vérifier la bonne collecte des données de monitoring via le protocole SNMP."

### Lancement de la trace

Afin de visualiser le trafic entre notre serveur de monitoring LibreNMS et nos 2 hyperviseurs "hyp-stu-241" et "hyp-stu-242", nous allons lancé la capture du trafic sur l'interface "ens18" de notre serveur LibreNMS qui est l'interface connectée à notre firewall pfSense.

<img src="https://github.com/user-attachments/assets/e8e7139b-c88d-45d7-8af3-4a7b3d615af0" width="80%">

### Contexte

Sur la trace Wireshark, nous allons avoir 3 adresses IPs qui vont principalement communiquer : 
- **10.24.4.1** : Serveur LibreNMS
- **172.16.0.24** : Hyperviseur "hyp-stu-241"
- **172.16.0.224** : Hyperviseur "hyp-stu-242"

### Connexion aux hyperviseurs

Le serveur LibreNMS va d'abord utiliser le protocole ICMP pour envoyer des pings aux hyperviseurs. L'utilisation d'ICMP permet de s'assurer que les hyperviseurs sont joignables avant de tenter toute communication SNMP. Une absence de réponse ICMP pourrait indiquer un problème réseau ou un hyperviseur hors ligne.

<img src="https://github.com/user-attachments/assets/794c2a09-e030-4de0-97de-8839c2c6d9f3" width="80%">

### Récupération des données de monitoring

Si la connexion est correctement établie, le serveur LibreNMS va commencer à envoyer des paquets via le protocole SNMP sur le port 161 afin de récupérer les informations de monitoring auprès des hyperviseurs. Le serveur LibreNMS va faire un certain nombre de requêtes afin de récupérer les différentes métriques de monitoring des hyperviseurs (utilisation du CPU, de la RAM, du stockage, etc).

Nous pouvons ici observer qu'il y a 3 types de requêtes/réponses : 
- **get-request** : Le serveur LibreNMS interroge l'hyperviseur pour un ou plusieurs OIDs en particulier (par exemple : l'utilisation du CPU ou de la RAM).
- **getBulkRequest** : Le serveur LibreNMS interroge l'hyperviseur pour plusieurs sous-OIDs faisant partie d'une même table ou d'une même séquence (par exemple : toutes les interfaces réseau).
- **get-response** : L'hyperviseur répond au serveur LibreNMS avec la valeur correspondant à l'OID demandé.

Le ou les numéros visibles tout à droite de chaque ligne correspondent chacun à un numéro d'OID.

<img src="https://github.com/user-attachments/assets/987c8029-5b14-4ddd-ba59-a2f0b252df21" width="80%">
<img src="https://github.com/user-attachments/assets/ffc88349-2112-41c2-add9-f7564dce09f5" width="80%">

### Exemple

Aux lignes 119 et 120, le serveur LibreNMS demande à l'hyperviseur "hyp-stu-241" les données pour l'OID de numéro "1.3.6.1.4.1.2021.11" (cet OID est spécifique aux statistiques sur l'utilisation du CPU). Le serveur LibreNMS effectue ici une **getBulkRequest** afin de récupérer les données pour tous les sous-OIDs de l'OID demandé. 

Voici les sous-OIDs de l'OID de numéro "1.3.6.1.4.1.2021.11" : 
- **1.3.6.1.4.1.2021.11.9** : temps utilisateur
- **1.3.6.1.4.1.2021.11.10** : temps système
- **1.3.6.1.4.1.2021.11.11** : temps inactif

L'hyperviseur répond ensuite au serveur LibreNMS en lui renvoyant les données correspondantes à l'OID demandé. 

<img src="https://github.com/user-attachments/assets/20e3f2fc-92c5-4d3f-9c24-c6cd3a6ea249" width="80%">
