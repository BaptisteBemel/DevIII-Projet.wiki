# Nicolas - US 12 - En tant que professeur, je souhaite pouvoir déposer des ressources en ligne afin de faciliter l'apprentissage de chaque élève.
## Explication de la "user story"
Cette partie du projet permettra au professeur d'accéder à une page réservé à l'attribution de ressources (document PDF, excel, image,..) à un élève demandé. En d'autres mots, il pourra déposer un fichier en tous genres à envoyer à un élève qu'il aura choisi.

## Scénarios
En tant que professeur, je souhaite pouvoir envoyer un fichier spécifique à un élève spécifique afin qu'il puisse recevoir des informations utiles à ses travaux.

### Scénario 1 : Pas d'adresse mail enregistrée
Si aucune adresse n'est donnée à ce dépôt de document, un message apparaîtra sur la page pour avertir de ce manque.

### Scénario 2 : Pas de titre enregistré
Si aucun titre n'est donné à ce dépôt de document, un message apparaîtra sur la page pour avertir de ce manque.

### Scénario 3 : Pas de fichier enregistré
Si aucun fichier n'est attribué à ce dépôt, un message apparaîtra sur la page pour avertir de ce manque.

### Scénario 4 : Description trop longue
La description à beau être optionnelle, elle possède tout de même un caractéristique : elle est limitée en caractères (max 255). Dans le cas ou elle serait trop longue, un message apparaîtrait sur la page afin d'indiquer cette condition non remplie.

### Scénario 5 : Pas de description enregistrée
Si aucune description n'est inscrite à ce dépôt, un message apparaîtra sur la page pour avertir de ce manque.

### Scénario 6 : Données entrées suffisantes
Si toutes les champs sont remplis, alors la page web affiche un message de confirmation. Dans tous les cas, un message demandant confirmation (en "pop-up") apparaît lorsque le professeur appuie sur le bouton de validation du dépôt.

## Critères d'acceptation
- La page du dépôt n'est accessible uniquement par le professeur
- Le professeur peut entrer tous les champs.
- Le bouton permet l'enregistrement de l'entièreté des informations entrées dans la base de données.
- Seul le chemin d'accès au dossier où se situe le fichier sur le serveur est indiqué dans la base de données et non pas le fichier lui-même.

## Prérequis
Pour la réalisation de cette US, certains points sont nécessaires :
- Le compte du professeur doit être créé en mode admin et non pas en mode user (étudiant).
- La liaison avec la base de données doit être crée et fonctionnelle.

## Emplacement
Le lien d'accès à la page du dépôt de fichier se situe dans la barre de navigation uniquement pour le professeur.

## Maquettes
![image](https://user-images.githubusercontent.com/78424029/130980180-6c81ff0a-817b-4c95-b18c-108d6ce61752.png)

## Champs utilisés
Il y aura plusieurs champs utilisés lors de cette "user story" : L'adresse mail, le titre, la description et le fichier.
- L'adresse mail permettra d'indiquer à la base de données à qui (quel élève) est destiné ce fichier.
- Le titre permettra d'indiquer un "objet" de dépôt du fichier afin que l'élève sache directement pourquoi il reçoit ce fichier.
- La description permettra d'indiquer précisément l'intérêt d'avoir envoyer le fichier. Elle est limitée à 255 caractères.
- Le fichier permettra d'entrer le fichier souhaité par le professeur à envoyer.

## En cas d'échec
- En cas d'échec de conditions au préalable non-remplies, un message apparaît sur la page afin d'indiquer quelle condition n'as pas été remplie correctement.
- En cas d'échec d'envoie des informations à la base de données, un message d'erreur serveur apparaît sur la page afin de l'indiquer.

## En cas de réussite
En cas de réussite un message de notification s'affiche sur la page afin d'annoncer le bon fonctionnement de la requête. Ensuite, la page ne se redirige pas car cela laisse la possibilité au professeur d'envoyer d'autres documents.

## API
Cette partie du projet utilise une api. Cette api utilise la méthode "POST" et est appelée via "/api/depot". Elle permet la récupération de la requête qui est un objet contenant toutes les informations envoyées (adresse du destinataire, titre du dépôt, description, nom du fichier et le fichier). Par la suite, les informations vont être envoyées sur la base de données sauf le fichier. Seul le chemin d'accès au fichier sur le serveur et son nom vont être indiqués dans la DB tandis que le fichier lui-même va être déplacé à l'emplacement de stockage choisi du serveur (ici, nous avons choisi '/public/ressources/').