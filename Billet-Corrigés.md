# Nom : Api Non trouvable
* Description : L’Api n’Est pas trouvable quand on essaie d’y accéder
* Comment le reproduire : Essayer de communiquer avec l’API
* Qui l’a trouvé : Tout le groupe Maintenance
* Date : 2023-09-05(création du document)
* Est-il réglé : oui

# Nom : Serveur ISS non fonctionnel
* Description : La connexion au serveur IIS nous pose problème, plusieurs codes d’Erreur : 404/401/. 
* Comment le reproduire : Quand on publie l’application sur le serveur IIS, on n’arrivait pas à accéder à la page register (et toute les autres)
* Qui l’a trouvé : Yohan
* Date : 2023-09-05(création du document)
* Est-il réglé : oui

# Nom : Bd Brisé a cause de la fusion des deux BD
* Description : Quand Olivier a fusionné les deux Bd, les tables d’une BD ne possède pas les bons noms de Schéma. On voulait le nom DBO mais les tables avaient CEGEPJONQUIERE\2131947. 
* Comment le reproduire : fusionnée les deux BD
* Qui l’a trouvé : Olivier/ Nathanaël
* Date : 2023-09-05(création du document)
* Est-il réglé : oui
* Comment a-t-il été résolu : Il fallait faire ca (ALTER SCHEMA dbo TRANSFER [CEGEPJONQUIERE\2130947].code) et non ca (ALTER SCHEMA dbo TRANSFER [CEGEPJONQUIERE\2130947.code])

# Nom :  administrateur local sur le serveur de bd
* Description : faire en sorte que quand les futurs 3 -ème années récupère les droits administrateur serveur 
* Date : 2023-09-05(création du document)
* Est-il réglé : oui

# Nom : Données de DBO dans les tables de la BD
* Description : Quand on ajoute un utilisateur, les données qui doivent aller dans les tables étudiant/prof/admin n’y allait pas, il a donc fallu créer une fonction qui ajoute dans la BD pour que les utilisateurs qui étaient crées dans DBO vont aussi dans la BD.
* Comment le reproduire : ////////
* Qui l’a trouvé : Louis 
* Date : 2023/09/08
* Est-il réglé : oui





