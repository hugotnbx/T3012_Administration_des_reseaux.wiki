#  Synthèse sur SNMP

## Qu'est-ce que le SNMP et à quoi sert-il ?

SNMP (Simple Network Management Protocol) est un protocole de la famille TCP/IP (et plus précisément de la couche application) qui permet la transmission et la récupération de données de gestion entre les dispositifs réseau. 

Pour le reformuler plus simplement on utilise principalement ce protocole lorsqu'on doit faire du monitoring de plusieurs dispositifs au sein de notre réseau.

Le principe de base d'SNMP dit que les systèmes de gestion de réseau sont basés sur ces éléments principaux:
* Un superviseur (manager)
* Des noeuds (nodes)
* Des agents SNMP
* MIB 
* OID SNMP

### Base de données d'informatique de gestion

Une MIB décrit la manière dont les informations sont échangés dans le système SNMP. Chaque agent SNMP possède sa propre base de données qui contient les informations concernant l'appareil qui est monitoré. Elle sert de base de données partagées entre l'agent et le gestionnaire SNMP (manager).


### OID SNMP

L'OID SNMP veut dire Object ID, son rôle est de fournir une adresse à des composants afin qu'ils soient identifiable par le système. On dit que les objets définis par une et une seule instance sont qualifiés de scalaires contrairement à ceux qui sont définis par plusieurs instances qui sont regroupés dans des tables MIB. On les appelle les tableaux.

### Community strings

Les community strings en SNMP agissent comme une forme d'authentification pour les appareils utilisant SNMPv1 et SNMPv2 entre les agents et le manager. 

On peut le voir comme une paire d'utilisateur/mot de passe qui nous permet de nous connecter à un agent SNMP.

Cependant cette méthode a été abandonnée depuis l'arrivée d'SNMPv3


***

## SNMPv3

La version 3 d'SNMP est fournie avec une méthode d'authentification par user et des protocoles de chiffrage. On dit qu'elle est plus sécurisée, selon IBM la version 3 d'SNMP permet aussi de : 
* Vérifier l'intégrité des données (pour vérifier qu'elles ne soient modifiées pendant un MIM par exemple)
* Vérifier l'origine des données pour s'assurer que la demande ou la réponse provient bien de la source attendue (Authentification)
* Vérifier l'actualité des messages/la confidentialité des données pour protéger contre les MIM.


### User-Based Security Model (USM)

Depuis l'arrivée d'SNMP 3 on n'utilise plus les commmunity strings mais une méthode d'authentification par utilisateur. Dorénavant on vérifie l'agent/manager SNMP qui envoie une requête. Les managers et agents se partagent les utilisateurs et pour chaque utilisateur on a une clé définie.

Lorsque un appareil utilisant SNMP3 envoie une message, cette clé créer un hash à partir du message envoyé et cet hash sera ajouté à la fin du message pour vérifier si le destinataire est bien l'appareil attendue. Si le destinataire arrive a recrée le même hash, alors le message est qualifié de valide venant d'une source(utilisateur) authentifiée.


***

## SNMP Trap

### Qu'est-ce que le SNMP Trap ?

C'est une protocole data unit (PDU) qui permet à un agent de faire une requête pour notifier le manager d'un événement important.

De manière générale les traps sont caractérisée par : 
* Un élément déclencheur
* Une configuration côté périphérique
* Requêtes asynchrone



Il existe 2 types de SNMP Traps:
* Standard/generic trap : 
Elles sont définies ppar le RFC 1215, il y en a 6 : coldStart, warmStart, linkDown, linkUp, authenticationFailure, and egpNeighborLoss


* Enterprise-specific trap : 

Ce sont des traps personnalisables pour différents tâches.




## Bibliographie

[Fortinet](https://www.fortinet.com/fr/resources/cyberglossary/simple-network-management-protocol#:~:text=SNMP%20permet%20aux%20administrateurs%20de,plus%20efficacement%20dans%20le%20r%C3%A9seau.)
[Wikipedia](https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol)
[IBM](https://www.ibm.com/docs/fr/aix/7.3?topic=management-snmpv3)
[solarwinds](https://www.solarwinds.com/assets/solarwinds/swresources/tech-tip/a_guide_to_understanding_snmp.pdf)
[PAESSLER](https://www.paessler.com/it-explained/what-is-an-snmp-community-string)


***
