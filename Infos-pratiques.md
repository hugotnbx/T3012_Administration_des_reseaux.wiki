# Cheatsheet adresses IPs

| Machine (interface) | VLAN      | Adresse IP     | Gateway        |
|----------------|----------------|----------------|----------------|
| hyp-stu-241 (vmbr0) | / | 172.16.0.24 | 172.16.0.1 |
| hyp-stu-241 (san) | / | 10.250.2.24 | / |
| hyp-stu-241 (migration) | / | 10.250.24.24 | / |
| hyp-stu-242 (vmbr0) | / | 172.16.0.224 | 172.16.0.1 |
| hyp-stu-242 (san) | / | 10.250.2.224 | / |
| hyp-stu-242 (migration) | / | 10.250.24.224 | / |
| fwn-stu-243 (vtnet0) | / | 172.31.90.224 | 172.31.90.254 |
| fwn-stu-243 (vtnet1.241) | 241 | 10.24.1.254 | / |
| fwn-stu-243 (vtnet1.242) | 242 | 10.24.2.254 | / |
| fwn-stu-243 (vtnet1.243) | 243 | 10.24.3.254 | / |
| fwn-stu-243 (vtnet1.244) | 244 | 10.24.4.254 | / |
| fwn-stu-243 (vtnet2) | / | 172.31.90.124 | / |
| VM1 (lan) | 241 | 10.24.1.1 | 10.24.1.254 |
| VM2 (lan) | 241 | 10.24.1.2 | 10.24.1.254 |
| WIN-SERVER (lan) | 242 | 10.24.2.1 | 10.24.2.254 |
| WIN-CLIENT (lan) | 243 | 10.24.3.1 | 10.24.3.254 |
| MONITORING (lan) | 244 | 10.24.4.1 | 10.24.4.254 |

# Hyperviseurs professeurs

Url : [https://hyp-02.lssystem.be/](https://hyp-02.lssystem.be/)

Informations de connexion : 

![Capture d'écran 2025-01-16 181153](https://github.com/user-attachments/assets/2e47c776-da63-49b5-a975-f37b6013b27b)

Permet d'accéder à : 
- Hyperviseur "hyp-stu-241"
- Hyperviseur "hyp-stu-242"
- Firewall "fwn-stu-243"

# Hyperviseurs "hyp-stu-241" / "hyp-stu-242"

Url : [https://172.16.0.24:8006](https://172.16.0.24:8006) / [https://172.16.0.224:8006](https://172.16.0.224:8006)

Informations de connexion : 

![Capture d'écran 2025-01-16 182018](https://github.com/user-attachments/assets/e96cc5b8-78c8-4838-a0cb-6d505012abb5)

# Firewall "fwn-stu-243"

Url : [https://172.16.0.124](https://172.16.0.124)

Informations de connexion : 

![Capture d'écran 2025-01-16 182324](https://github.com/user-attachments/assets/3f2bb4f2-e454-4b61-8a75-4ef226ca3860)

# Connexion RDP

Connexion RDP sur 193.190.65.82:33892 : 

![Capture d'écran 2024-10-21 090502](https://github.com/user-attachments/assets/725d8c0f-48bc-4feb-8d77-adc1d2a72cb3)

Informations de connexion : 
- Identifiant : stu24
- Mot de passe : Test1234

![Capture d'écran 2024-10-21 104127](https://github.com/user-attachments/assets/a63634e8-ff46-4e1b-af9b-5ce315f55b84)





# Espace ISCSI

Datacenter > Storage > Add > ISCSI

Portal  > all 10.250.hypid.1
Nodes > all
Target > num groupe

LVM et ZFS par bloc mieux pour VM
Directory par fichier mieux pour les données

# Maitre RID (relative ID)
Alloue un identificateur relatif à l’intérieur d’un domaine (pour un utilisateur, un groupe ou tout autre objet géré par Active Directory).
L’association de ce RID avec l’identificateur du domaine forme le SID (l’identificateur de sécurité). Le maître RID gère aussi le déplacement d’un objet d’un domaine à un autre, à l’intérieur de la forêt.

Si il tombe, la gestion des objets déjà crée est possible mais ce n'est pas possible d'en créer de nouveaux.

# Maitre d’infrastructure
- Gère les références objets au sein d’un domaine
- Il est unique au sein d’un domaine

# Emulateur PDC (Primary Domain Controller)
- Modification des stratégies de groupe du domaine (éviter les conflits et les écrasements)
- Synchroniser les horloges sur tous les contrôleurs de domaine (heure et date)
- Gérer le verrouillage des comptes
- Changer les mots de passe
- Assure la compatibilité avec les contrôleurs de domaine Windows NT

Si il tombe, plus de synchronisation des horloges, impossible de modifier les GPO.

# Jumbo frames (MTU > 1500) :
Moins de paquets sont envoyés ce qui permet de réduire la charge des équipements réseau puisqu’ils ont moins de paquets à traiter. 
Les données sont traitées plus rapidement car il y a moins de paquets à traiter.

Permet également de réduire la charge du CPU car celui-ci est moins utilisé.
Tous les équipements réseau ne supportent pas les Jumbo frames.
Nécessite une configuration cohérente, tous les équipements réseau impliqués doivent avoir la même configuration pour les Jumbo frames.

# Migration d’une VM d’un hôte d’un cluster vers un autre hôte :
Contraintes :
Les processeurs des hôtes doivent être compatibles.
Les 2 hôtes doivent avoir accès au même espace de stockage partagée pour que la VM puisse retrouver ses disques virtuels.
Les réseaux virtuels doivent être configurés de manière identique sur les 2 hôtes pour que la VM puisse continuer à communiquer avec les autres ressources.
L’hôte cible doit disposer des ressources nécessaires pour accueillir la VM.

