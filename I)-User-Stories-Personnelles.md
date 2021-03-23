# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |

# Description US
## Arthur - US 4 - Disponibilité de rendez-vous. 
Cette US permettra au professeur de donner ces disponibilités d'horaire aux élèves. Pour ce faire, je devrai implémenter une page uniquement disponible au professeur sur laquelle celui-ci retrouvera un calendrier sur lequel il pourra sélectionner ces disponibilités. <br>
Le point de l'API utilisé dans cette US sera la gestion et l'utilisation de la base de données, en effet les disponibilités du professeur seront envoyées à celle-ci après qu'il les ait validé dans un formulaire. Cette base de données est nécessaire pour une prochaine US qui permettre aux élèves de sélectionner parmi les disponibilités du professeur celle(s) qui l'arrange(nt) le mieux.

## Nicolas - US 7 - Création profil élève
Cette US mets en place une page qui prend toutes les données relatives à un élève (utilisateur) du site et les affiches. Ces informations seront visibles d'une certaine manière en fonction du publique qui la regardera.<br>
Dans le cadre de cette US, l'API ira demander les informations au serveur afin qu'il renvoie les données à afficher lors du chargement du profil correspondant.

## Louis - US 10 - Modification Profil
Avec cette US, chaque étudiant inscrit et ayant donc un compte enregistré dans la base de données aura la possibilité de modifier certaines informations présentes sur sa "fiche élève" visible par le professeur, afin de conserver ses données personnelles à jour. (Les informations de base présentes sur la fiche étant ajoutées dans la db lors de l'inscription de l'élève).<br><br>
Cette User Story nécessite donc une interaction avec la base de données afin d'envoyer les bonnes instructions sql à effectuer afin de supprimer et de remplacer les données que l'élève désire modifier.<br> De cette manière lorsque le professeur consultera le profil d'un élève ayant modifié ses données, la requête retournera les informations de l'élève "à jour".