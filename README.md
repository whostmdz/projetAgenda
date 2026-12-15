# projetAgenda

Partie 1 du TP de gestion des tâches : Java 21, Maven, JDBC et MySQL.

1. Exécuter `db_agenda.sql` dans MySQL.
2. Dans Eclipse : File > Import > Maven > Existing Maven Projects, puis sélectionner le dossier du projet.
3. Vérifier que MySQL est accessible à l'adresse indiquée dans `ConnexionBDD.java`.
4. Lancer les tests avec `mvn test` ou Run As > JUnit Test dans Eclipse.

Les tests du DAO ajoutent et suppriment leurs propres tâches. Ils nécessitent une base MySQL accessible. La connexion demandée ne transmet pas de nom d'utilisateur ni de mot de passe.
