# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |

# Description US
## Arthur - US 4 - Disponibilité de rendez-vous. 
Cette US permettra au professeur de donner ces disponibilités d'horaire aux élèves. Pour ce faire, je devrai implémenter une page uniquement disponible au professeur sur laquelle celui-ci retrouvera un calendrier sur lequel il pourra sélectionner ces disponibilités. <br>
Le point de l'API utilisé dans cette US sera la gestion et l'utilisation de la base de données, en effet les disponibilités du professeur seront envoyées à celle-ci après qu'il les ait validé dans un formulaire. Cette base de données est nécessaire pour une prochaine US qui permettre aux élèves de sélectionner parmi les disponibilités du professeur celle(s) qui l'arrange(nt) le mieux.

## Baptiste - US 5 - Prise de rendez-vous
Cette US permet aux utilisateurs connectés avec un rôle "élève" de choisir une plage horaire parmi celles mises à disposition par le professeur. Pour cette US, il est nécessaire que l'US 4 concernant la disponibilité de rendez-vous soit terminée et fonctionnelle. Cette fonctionnalité ne sera disponible que pour les élèves à partir de leur page de calendrier. Dans cette nouvelle page, les élèves auront accès à un menu déroulant avec les différentes plages horaires données par le professeur qui seront récupérées de la base de donnée via symfony. Une fois une ou plusieurs plages horaires choisie(s), avec un nombre de plages horaires maximum prédéfini, et quand l'élève aura confirmer son choix, si c'est possible, ces plages horaires ne seront plus disponibles pour les autres élèves. Elles doivent être ajoutées aux calendrier du professeur et de l'élève avec les informations concernant le rendez-vous à savoir l'horaire et les informations de l'élève tel que son nom, son adresse et la matière du cours. Il est donc nécessaire que les informations de l'élève soit à jour et que lors du choix de l'horaire, l'élève puisse aussi choisir la matière du cours d'après les matières de son profil. Après avoir sélectionné la ou les plages horaires et la matière des rendez-vous, en confirmant, l'élève est redirigé vers l'accueil avec un message lui indiquant si la prise de rendez-vous a bien été prise en compte ou pas.

## Nicolas - US 7 - Création profil élève
Cette US mets en place une page qui prend toutes les données relatives à un élève (utilisateur) du site et les affiches. Ces informations seront visibles d'une certaine manière en fonction du publique qui la regardera.<br>
Dans le cadre de cette US, l'API ira demander les informations au serveur afin qu'il renvoie les données à afficher lors du chargement du profil correspondant.

## Louis - US 10 - Modification Profil
Avec cette US, chaque étudiant inscrit et ayant donc un compte enregistré dans la base de données aura la possibilité de modifier certaines informations présentes sur sa "fiche élève" visible par le professeur, afin de conserver ses données personnelles à jour. (Les informations de base présentes sur la fiche étant ajoutées dans la db lors de l'inscription de l'élève).<br><br>
Cette User Story nécessite donc une interaction avec la base de données afin d'envoyer les bonnes instructions sql à effectuer afin de supprimer et de remplacer les données que l'élève désire modifier.<br> De cette manière lorsque le professeur consultera le profil d'un élève ayant modifié ses données, la requête retournera les informations "à jour" de l'élève.