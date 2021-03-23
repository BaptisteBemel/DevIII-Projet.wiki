# Listing US Personnelles 

| Prénom | N° d'US | Explication US       |
| ------ | ------- | -------------------- |
| Arthur |  4      | Disponibilité de rdv |
| Baptiste | 5     | Prise de rdv         |
| Nicolas|  7      | Création profil élève|
| Louis |  10      | Modification Profil |

## Baptiste - US 5 - Prise de rendez-vous
Cette US permet aux utilisateurs connectés avec un rôle "élève" de choisir une plage horaire parmi celles mises à disposition par le professeur. Pour cette US, il est nécessaire que l'US 4 concernant la disponibilité de rendez-vous soit terminée et fonctionnelle. Cette fonctionnalité ne sera disponible que pour les élèves à partir de leur page de calendrier. Dans cette nouvelle page, les élèves auront accès à un menu déroulant avec les différentes plages horaires données par le professeur qui seront récupérées de la base de donnée via symfony. Une fois une ou plusieurs plages horaires choisie(s), avec un nombre de plages horaires maximum prédéfini, et quand l'élève aura confirmer son choix, si c'est possible, ces plages horaires ne seront plus disponibles pour les autres élèves. Elles doivent être ajoutées aux calendrier du professeur et de l'élève avec les informations concernant le rendez-vous à savoir l'horaire et les informations de l'élève tel que son nom, son adresse et la matière du cours. Il est donc nécessaire que les informations de l'élève soit à jour et que lors du choix de l'horaire, l'élève puisse aussi choisir la matière du cours d'après les matières de son profil. Après avoir sélectionné la ou les plages horaires et la matière des rendez-vous, en confirmant, l'élève est redirigé vers l'accueil avec un message lui indiquant si la prise de rendez-vous a bien été prise en compte ou pas.