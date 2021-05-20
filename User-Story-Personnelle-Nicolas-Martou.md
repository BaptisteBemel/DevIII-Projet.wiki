# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |

# Nicolas - US 7 - En tant qu'élève inscrit je souhaite afficher mon profil afin de pouvoir avoir accès à mes informations
## Explication US
Cette US mets en place une page qui prend toutes les données relatives aux élèves (utilisateurs) du site et les affiches. Ces informations seront visibles d'une certaine manière en fonction du publique qui la regardera.<br>
Dans le cadre de cette US, l'API ira demander les informations au serveur afin qu'il renvoie les données à afficher lors du chargement du profil correspondant. Un bouton présent près de l'adresse permet la redirection vers l'application Google Maps en fonction du support (smartphone, ordinateur).

## Scénarios
<h3>Premier scénario</h3>
L'étudiant arrive sur la page et voit toutes ses données personnels (avec le mot de passe caché).

En tant qu'étudiant connecté, je possède un nom d'utilisateur de type "user"
Quand j'accède à la page de mon profil "/espace_eleve/profil_eleve"
Alors je peux apercevoir mes données enregistrés auparavant.

<h3>Second scénario</h3>
Le professeur voit la page avec les informations lui étant utile avec un bouton qui redirige vers l'application ou la page internet de Google Maps avec l'adresse déjà encodée.

En tant que professeur connecté, je possède un compte d'administrateur
Et quand j'accède à la page 

## Critères d'acceptation
- Le profil d'un élève est accessible uniquement par lui-même et le professeur.

- Le professeur n'a accès qu'à certaines informations lui étant utiles (adresse, numéro de téléphone, nom, prénom,...)

## Prérequis
- La base de données doit être accessible pour récupérer les informations de l'utilisateur

- La page doit pouvoir accepter des données entrantes

- Les comptes utilisateurs et administrateur doivent être créés

## Emplacement
Cette page est accessible via un bouton, nommé "Profil", se situant dans la barre de navigation du site.

## Maquettes

![1ereMaquette](https://media.discordapp.net/attachments/806146443361779777/824202909003546624/Vue_user_profile.png?width=805&height=440)
//![2emeMaquette](https://media.discordapp.net/attachments/806146443361779777/824202897822449684/vue_admin_profile.png?width=805&height=440)

## Champs disponibles
Différentes informations devront venir de la base de données. Elles sont : le pseudo, le nom, le prénom, l'adresse mail, le mot de passe (caché), l'adresse, année d'étude (et la matière), sexe, l'âge.
La barre de navigation sera disponible à tout moment.

## En cas de réussite
Toutes les informations présentes sur la personne concernée dans la base de données sont visibles sur la page (les informations plus sensibles sont en partie cachées, par exemple le mot de passe ou encore l'adresse mail). Seul l'utilisateur concerné ou l'administrateur (professeur) ont accès aux informations.

## En cas d'échec
En cas d'échec, soit la personne est redirigée vers une page d'erreur "404" dans le cas où le serveur ne serait plus disponible ou une erreur des développeurs a été mise en place lors de la dernière mise à jour du site. Soit, il reçoit un message d'alerte disant que la personne n'as pas le droit d'accès à la page car n'étant pas l'élève recherché.

## API et liens
Symfony gère l'API de recherche des informations liés à la personne.