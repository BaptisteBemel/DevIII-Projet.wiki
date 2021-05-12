## Le serveur
Nous utilisons HTTPS comme protocole de sécurité pour les échanges HTTP. Il est, par défaut, sur le port 443.

## Sécurité applicative
Symfony gère une grande partie des configurations et prend en charge aussi la sécurité. En intégrant "SecurityBundle" au projet nous avons des échanges de mot de passe cryptés avec la base de données. Tous ce que nous devons faire est de déterminer les noms de variables pour les tables de la DB et symfony se charge de mettre en relation et de sécuriser le tout.

## La base de données
Au niveau de la sécurité de notre DB, nous devons l'installer sur le même serveur que le projet pour limiter les accès vers l'extérieur. Actuellement elle est disponible en extérieur.

Pour sécuriser une base de données, il faut supprimer l'utilisateur "root" et le remplacer par un autre, l'utiliser en locale uniquement, avoir un minimum d'utilisateur, activer les logs et chiffrer les données(<a href="https://www.orange-business.com/fr/blogs/securite/bonnes-pratiques/10-conseils-pour-la-securite-de-votre-base-de-donnees">1</a>). 