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
