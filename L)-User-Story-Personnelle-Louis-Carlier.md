# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |

# Louis - US 10 - Modification Profil

## Critères d'acceptation
* L'étudiant peut modifier ses informations personnelle à l'aide d'un formulaire.
* Les modifications faites par l'étudiant sont bien envoyées / appliquées à la base de données.
* Après modification des infos, la fiche de l'étudiant est à jour sur le site.

## Explication US
Avec cette US, chaque étudiant inscrit et ayant donc un compte enregistré dans la base de données aura la possibilité de modifier certaines informations présentes sur sa "fiche élève" visible par le professeur, afin de conserver ses données personnelles à jour. (Les informations de base présentes sur la fiche étant ajoutées dans la db lors de l'inscription de l'élève).<br><br>
Cette User Story nécessite donc une interaction avec la base de données afin d'envoyer les bonnes instructions sql à effectuer afin de supprimer et de remplacer les données que l'élève désire modifier.<br> De cette manière lorsque le professeur consultera le profil d'un élève ayant modifié ses données, la requête retournera les informations "à jour" de l'élève.

## Prérequis

## Emplacement

## Maquettes

## Champs utilisés

## API et Lien utilisés

## En cas de réussite

## En cas d'échec
