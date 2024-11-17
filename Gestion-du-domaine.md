# Gestion du domaine
Dans le cadre du laboratoire, nous allons créer un GPO appelé "Etudiants Policy" en faisant un clic droit puis New. Nous avons accès au GPO en allant dans tools "Group Policy Management"

![tools](https://github.com/user-attachments/assets/98103140-39f6-4f56-af34-9bf34cccc395)

![newGPO](https://github.com/user-attachments/assets/2f7eb0d8-1782-4362-b3cf-338ef8228d93)

![gpoEtudiant](https://github.com/user-attachments/assets/95a98ddf-8a17-4a20-92bc-31e9e7805f6e)

Une fois que nous l'avons crée, nous pouvons l'éditer pour y ajouter un client NTP. 


![edit](https://github.com/user-attachments/assets/f68f3228-dd94-4a31-b0d8-b835aafc6c71)

Il y'a 3 fichiers NTP qui sont présent. Nous allons commencer par lancer le fichier "Configure Windows NTP client". 

![ntp](https://github.com/user-attachments/assets/5c8209ad-b564-4ad8-abd5-413fe8846121)

![gpo](https://github.com/user-attachments/assets/52c8efe3-6dad-4a2a-9f49-1e1bb928d615)

Une fois NTP configuré, nous pouvons observer qu'il est marqué activé à côté du fichier de configuration.
![configure](https://github.com/user-attachments/assets/b03637fa-e4da-4d40-8a87-a892ee6e98ed)

Dans la section "Account Policies" et Password Policy, on peut retrouver le fichier pour configurer la politique de complexité de mots de passe. Il suffit d'ouvrir le document pour éditer les règles et de l'activer.

![fichierMDP](https://github.com/user-attachments/assets/e0753f6c-d81c-4fbd-891e-45dde1c2e649)

![Capture_decran_2024-11-14_235557](https://github.com/user-attachments/assets/25bc9921-cc5e-44c2-9af0-51803a547274)

Ensuite pour autoriser la connexion RDP pour tous les membres du groupe "etudiants" nous allons devoir éditer le fichier "Allow users to connect remotely by using Remote Desktop Services" qui se trouve dans Group Policy Management Editor dans le dossier Remote Desktop Sessions puis Connections. 

![rdp](https://github.com/user-attachments/assets/5a3fa78d-8e2e-4fde-86a2-6eb1e26d3b4b)

![menuconfRDP](https://github.com/user-attachments/assets/648b52ae-fc58-473d-b938-475f168e9389)



