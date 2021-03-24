# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |

# Nicolas - US 7 - Création profil élève

## Critères d'acceptation
- Le profil d'un élève est accessible uniquement par lui-même et le professeur.

- Le professeur n'a accès qu'à certaines informations lui étant utiles (adresse, numéro de téléphone, nom, prénom,...)
 
## Explication US
Cette US mets en place une page qui prend toutes les données relatives à un élève (utilisateur) du site et les affiches. Ces informations seront visibles d'une certaine manière en fonction du publique qui la regardera.<br>
Dans le cadre de cette US, l'API ira demander les informations au serveur afin qu'il renvoie les données à afficher lors du chargement du profil correspondant. Un bouton présent près de l'adresse permet la redirection vers l'application Google Maps en fonction du support (smartphone, ordinateur).

## Prérequis
- La base de données doit être accessible pour récupérer les informations de l'utilisateur

- La page doit pouvoir accepter des données entrantes

- Les comptes utilisateurs et administrateur doivent être créés

## Emplacement
Cette page est accessible via un bouton, nommé "profil", se situant dans la barre de navigation du site.

## Maquettes
![](file:///C:/Users/Nicolas/OneDrive%20-%20EPHEC%20asbl/2T%20-%20Q2/Dev%20III/Projet/Vue_user_profile.png)
![2emeMaquette]()
## En cas de réussite
Toutes les informations présentes sur la personne concernée dans la base de données sont visibles sur la page (les informations plus sensibles sont en partie cachées, par exemple le mot de passe ou encore l'adresse mail). Seul l'utilisateur concerné ou l'administrateur (professeur) ont accès aux informations.

## En cas d'échec