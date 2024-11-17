3. Gestion de l'Active Directory 

Dans le Server Manager de la machine virtuelle WIN-SERVER, accédez au menu "Tools" et ouvrez la console "Active Directory Users and Computers". Cette console vous permettra de gérer l'Active Directory, ainsi que les utilisateurs, les groupes et les machines.

![image](https://github.com/user-attachments/assets/98bfa62d-0224-4036-b6de-4b9787344f82)

(a quoi sert la photo suivante ???)
![image](https://github.com/user-attachments/assets/6945b388-8947-4b59-8904-e5d000f7186f)

Commencez par créer des “Organizational Units” (OU), qui servent de répertoires organisés de manière hiérarchique. Dans ce contexte, créez les trois OUs suivants :

* utilisateurs
* groupes
* ordinateurs

![image](https://github.com/user-attachments/assets/e61f3e0c-2a50-451c-b576-07759dcc83b3)
![image](https://github.com/user-attachments/assets/87e4f471-b4de-4c4d-873e-bf8f2bb1fe33)

Pour créer un utilisateur, faites un clic droit sur l'OU utilisateurs, puis sélectionnez New > User. Cette action définit cette OU comme le répertoire dédié aux utilisateurs dans l'Active Directory.

![image](https://github.com/user-attachments/assets/dcb0cd20-6973-4110-a656-8d7feefbf73e)

Renseignez les informations nécessaires pour l'utilisateur, notamment :

* Nom : le nom complet de l'utilisateur.
* Prénom : le prénom de l'utilisateur.
* Nom de login : généralement utilisé pour accéder au système.
* Assurez-vous que le nom de login est bien associé au nom de domaine qui vous est attribué.
* Enfin, définissez un mot de passe pour cet utilisateur.

![image](https://github.com/user-attachments/assets/b6bd9051-5917-481e-9d5e-59d731ad51d3)
![image](https://github.com/user-attachments/assets/59f3a37d-bf3f-4a6c-9e05-b7d463b471a6)

Il vous suffit maintenant de cliquer sur Finish pour finaliser la création de l'utilisateur.

![image](https://github.com/user-attachments/assets/ce88b57d-f452-4032-95b1-982839346d2e)

Pour créer un groupe pour les utilisateurs, faites un clic droit sur l'OU groupes, puis sélectionnez New > Group. Cela permettra à l’Active Directory de définir ce groupe dans l'OU appropriée. Donnez un nom au groupe.

![image](https://github.com/user-attachments/assets/25b596b9-5e21-4d54-b94c-4d0c199b4e0b)


![image](https://github.com/user-attachments/assets/cbdb6579-b7da-418d-b0e5-fe1e14cc281a)

Pour poursuivre, sélectionnez l’utilisateur créé dans l’OU utilisateurs, faites un clic droit, puis choisissez Add to Group. Sélectionnez le groupe que vous avez créé et cliquez sur OK.

![image](https://github.com/user-attachments/assets/da413e64-3896-45f3-bf7f-8d7152dee302)


Vous devez modifier la configuration réseau de votre poste client pour utiliser le WIN-SERVER comme serveur DNS. Pour ce faire, il suffit de mettre à jour les paramètres DNS dans les propriétés de votre connexion réseau, en entrant l'adresse IP du WIN-SERVER comme serveur DNS principal.

![image](https://github.com/user-attachments/assets/a91aa4b8-3a75-45fd-9709-3331f4736ce8)

Vous pouvez maintenant tenter de vous connecter avec votre nom d'utilisateur. Si vous avez suivi les étapes correctement, vous devriez pouvoir accéder à votre compte.

![image](https://github.com/user-attachments/assets/8966dd98-a232-4f97-8ac3-997c9b0eb92d)
![image](https://github.com/user-attachments/assets/5bb67739-5f19-4d00-92b6-33e0751e3088)

Dans le Server Manager de la VM WIN-SERVER, déplacez l'ordinateur WIN-CLIENT de l'OU Computers vers l'OU ordinateurs que vous avez créée précédemment. Vous pourrez également consulter les informations détaillées concernant l'ordinateur.

![Capture_decran_2024-11-11_192203](https://github.com/user-attachments/assets/c456bd4b-6f4d-4a04-bcbc-64607e65fa4e)

![Capture_decran_2024-11-11_170940](https://github.com/user-attachments/assets/414574c7-a432-4ca4-807e-f025031cfbd6)

![Capture_decran_2024-11-11_172427](https://github.com/user-attachments/assets/c4d5493d-8557-4a32-9ec1-62e0d6cfb049)

