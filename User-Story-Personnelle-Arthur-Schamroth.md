# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |


# Arthur - US 4 - En tant que professeur, je souhaite pouvoir donner mes disponibilités du mois afin de permettre la prise de rendez-vous pour les élèves.


## Explication US
Cette US permettra au professeur de donner ces disponibilités d'horaire aux élèves. Pour ce faire, il faudra implémenter une page uniquement disponible au professeur sur laquelle celui-ci retrouvera un calendrier via lequel il pourra sélectionner ces disponibilités. <br>
Le point de l'API utilisé dans cette US sera la gestion et l'utilisation de la base de données, en effet les disponibilités du professeur seront envoyées à celle-ci après qu'il les ait validé dans un formulaire. Cette base de données est nécessaire pour une prochaine US qui permettre aux élèves de sélectionner parmi les disponibilités du professeur celle(s) qui l'arrange(nt) le mieux.<br>
Egalement, nous retrouverons sur cette page deux boutons permettant la visualisation des dates déjà enregistrées par le professeur mais également un second permettant l'enregistrement de nouvelles. Ces deux boutons sont nécessaires et permettent une meilleure autonomie de la page.

## Scénarios
En tant que professeur, je souhaite pouvoir visualiser et donner mes disponibilités du mois afin de permettre la prise de rendez-vous pour les élèves.

### Scénario 1 : Pas de date enregistrée
Etant donné qu'aucune date n'est enregistrée par le professeur, le bouton permettant la visualisation de ces dates préenregistrées affiche un message indiquant qu'aucune n'est enregistrée.

### Scénario 2 : Dates Enregistrées
Etant donné que des dates sont déjà enregistrées, le bouton de visualisation affiche, soit dans le calendrier, soit dans un tableau, les dates déjà proposée par le professeur.<br>
Ces dates viendront s'afficher en placeholder du calendrier lorsque le professeur voudra en encoder de nouvelles.

### Scénario 3 : Pas de nouvelles date
Etant donné que le professeur a cliqué sur le bouton d'enregistrement de nouvelles dates et qu'aucune n'a été saisie, un message s'affiche demandant au professeur s'il est sûr de vouloir quitter la page sans avoir introduit de nouvelles dates.

### Scénario 4 : Envoi correcte
Etant donné que le professeur a correctement remplir son formulaire, les dates sont correctement envoyées à la base de données et ces nouvelles disponibilités sont ajoutées aux étudiants.

## Critères d'acceptation
* Le professeur a accès à un formulaire inaccessible aux étudiants.
* Le professeur y retrouve un calendrier dans lequel il peut sélectionner les plages horaires qui lui sont disponibles.
* Le professeur peut enregistrer ses disponibilités.
* Les disponibilités sont bien envoyées sur la base de données.
* Les disponibilités peuvent être récupérées et réaffichées dans cette section.
* Un bouton permet la visualisation des dates déjà enregistrées par le professeur.
* Un second bouton permettant l'enregistrements de nouvelles dates dans le calendrier.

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
Pour permettre la liaison entre le formulaire de dates et la base de données, il faudra utiliser les mêmes liens et la même API que pour les enregistrements et connexion, c'est-à-dire les liaisons créées via Symfony. En effet ce framework permet une connectivité fiable et facilitée directement sans avoir à utiliser d'autres composants. _La méthode d'API dispos est nécessitée dans cette US_.

## En cas de réussite
Un message apparait à l'écran indiquant que l'opération s'est bien passée. Ce message n'apparait évidemment que lors des enregistrements de date, le listing des dates sélectionnées étant déjà un facteur indiquant la réussite de l'opération.<br>
Les données sont alors envoyées correctement à la base de données et pas de redirection n'est prévue pour le moment suite à cette action.

## En cas d'échec
Un message apparait indiquant qu'une erreur s'est produite et invitant le professeur à recommencer.<br>
Ces erreurs peuvent être dues à des nombreuses raisons différentes, il peut s'agir d'un problème de connectivité entre le site et la base de donnée, un problème entre le site et le serveur, si celui-ci n'a pas fini de démarrer lors de l'envoie de nouvelles données, des problèmes de réseaux directement liés à l'utilisateur, ...

## Technologies utilisées 
Pour la réalisation de cette US, nous avons décidé d'utiliser le bundle "FullCalendarBundle" qui permet l'affichage simple d'un calendrier mais également l'ajout et l'enregistrements de nouveaux évènements pour certains jours.<br>
Son utilisation semble parfaitement correspondre aux besoins attendus de cette US et nous permettra ainsi de nous simplifier la vie dans la mise en pratique de celle-ci.
