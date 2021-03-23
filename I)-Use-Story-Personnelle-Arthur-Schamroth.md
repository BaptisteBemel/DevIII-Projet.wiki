# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |


# Arthur - US 4 - Disponibilité de rendez-vous. 

## Critères d'acceptation
* Le professeur a accès à un formulaire inaccessible aux étudiants.
* Le professeur y retrouve un calendrier dans lequel il peut sélectionner les plages horaires qui lui sont disponibles.
* Le professeur peut enregistrer ses disponibilités.
* Les disponibilités sont bien envoyées sur la base de données.
* Les disponibilités peuvent être récupérées et réaffichées dans cette section.

## Explication US
Cette US permettra au professeur de donner ces disponibilités d'horaire aux élèves. Pour ce faire, il faudra implémenter une page uniquement disponible au professeur sur laquelle celui-ci retrouvera un calendrier via lequel il pourra sélectionner ces disponibilités. <br>
Le point de l'API utilisé dans cette US sera la gestion et l'utilisation de la base de données, en effet les disponibilités du professeur seront envoyées à celle-ci après qu'il les ait validé dans un formulaire. Cette base de données est nécessaire pour une prochaine US qui permettre aux élèves de sélectionner parmi les disponibilités du professeur celle(s) qui l'arrange(nt) le mieux.

## Prérequis
Pour la réalisation de cette US, certains points sont nécessaires :
* Le compte du professeur doit être créé en mode admin et non pas en mode user (étudiant).
* La liaison avec la base de données doit être crée et fonctionnelle.
* La redirection vers cette nouvelle page doit être créée.

## Emplacement
Cette US sera accessible uniquement par les admin (ici le professeur) via un bouton situé dans le haut de la page index, qui est la page d'accueil du site. 

## Maquettes
![1ereMaquette](https://user-images.githubusercontent.com/49406566/112209947-5cdda500-8c1a-11eb-8944-58af3efd1866.PNG)
![2emeMaquette](https://user-images.githubusercontent.com/49406566/112209979-66670d00-8c1a-11eb-9218-23db893a64e3.PNG)

## Champs utilisés
Le champ utilisé dans cette US sera le calendrier dans lequel le professeur sélectionnera ses disponibilités. Ces dates seront envoyées à la base de données sous un format date, dans la table de ces dates, une colonne "Disponible" sera fixée à True de base et passera à False lorsqu'un élève choisira une des dates proposées par le professeur.<br>
Sur cette page, on retrouvera également deux boutons, ceux-ci permettront au professeur de soit afficher ses dates déjà enregistrées ou alors d'en sélectionner de nouvelles.<br> 
Nous retrouverons également une zone de texte expliquant au professeur comment se servir de cette page.

## API et Lien utilisés
Pour permettre la liaison entre le formulaire de dates et la base de données, il faudra utiliser les mêmes liens et la même API que pour les enregistrements et connexion, c'est-à-dire les liaisons créées via Symfony. En effet ce framework permet une connectivité fiable et facilitée directement sans avoir à utiliser d'autres composants.

## En cas de réussite
Un message apparait à l'écran indiquant que l'opération s'est bien passée. Ce message n'apparait évidemment que lors des enregistrements de date, le listing des dates sélectionnées étant déjà un facteur indiquant la réussite de l'opération.<br>
Les données sont alors envoyées correctement à la base de données et pas de redirection n'est prévue pour le moment suite à cette action.

## En cas d'échec
Un message apparait indiquant qu'une erreur s'est produite et invitant le professeur à recommencer.

## Baptiste - US 5 - Prise de rendez-vous
Cette US permet aux utilisateurs connectés avec un rôle "élève" de choisir une plage horaire parmi celles mises à disposition par le professeur. Pour cette US, il est nécessaire que l'US 4 concernant la disponibilité de rendez-vous soit terminée et fonctionnelle. Cette fonctionnalité ne sera disponible que pour les élèves à partir de leur page de calendrier. Dans cette nouvelle page, les élèves auront accès à un menu déroulant avec les différentes plages horaires données par le professeur qui seront récupérées de la base de donnée via symfony. Une fois une ou plusieurs plages horaires choisie(s), avec un nombre de plages horaires maximum prédéfini, et quand l'élève aura confirmer son choix, si c'est possible, ces plages horaires ne seront plus disponibles pour les autres élèves. Elles doivent être ajoutées aux calendrier du professeur et de l'élève avec les informations concernant le rendez-vous à savoir l'horaire et les informations de l'élève tel que son nom, son adresse et la matière du cours. Il est donc nécessaire que les informations de l'élève soit à jour et que lors du choix de l'horaire, l'élève puisse aussi choisir la matière du cours d'après les matières de son profil. Après avoir sélectionné la ou les plages horaires et la matière des rendez-vous, en confirmant, l'élève est redirigé vers l'accueil avec un message lui indiquant si la prise de rendez-vous a bien été prise en compte ou pas.

## Nicolas - US 7 - Création profil élève
Cette US mets en place une page qui prend toutes les données relatives à un élève (utilisateur) du site et les affiches. Ces informations seront visibles d'une certaine manière en fonction du publique qui la regardera.<br>
Dans le cadre de cette US, l'API ira demander les informations au serveur afin qu'il renvoie les données à afficher lors du chargement du profil correspondant.

## Louis - US 10 - Modification Profil
Avec cette US, chaque étudiant inscrit et ayant donc un compte enregistré dans la base de données aura la possibilité de modifier certaines informations présentes sur sa "fiche élève" visible par le professeur, afin de conserver ses données personnelles à jour. (Les informations de base présentes sur la fiche étant ajoutées dans la db lors de l'inscription de l'élève).<br><br>
Cette User Story nécessite donc une interaction avec la base de données afin d'envoyer les bonnes instructions sql à effectuer afin de supprimer et de remplacer les données que l'élève désire modifier.<br> De cette manière lorsque le professeur consultera le profil d'un élève ayant modifié ses données, la requête retournera les informations "à jour" de l'élève.