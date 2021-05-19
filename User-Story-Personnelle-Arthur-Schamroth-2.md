# Arthur - US 21 - En tant qu'utilisateur non connecté, je souhaite pouvoir accéder à une section de commentaires me permettant de me faire un avis sur les cours du professeur.

## Nom US Complet
En tant qu'utilisateur non connecté, je souhaite pouvoir accéder à une section de commentaires me permettant de me faire un avis sur les cours du professeur.<br>
En tant qu'utilisateur connecté, je souhaite pouvoir ajouter de nouveaux commentaires dans cette section. <br>
En tant que professeur, je souhaite pouvoir supprimer un commentaire qui ne respecte pas les règles d'utilisation.<br>

## Explication US
Cette US aura pour but d'informer les utilisateurs non inscrits sur le site de s'informer sur les cours de M.Vanzeveren afin de se forger une idée concrète quant à la tenue de ses cours particuliers. L'accès à cette page commentaire doit autorisé pour tous, aussi bien utilisateur non connecté que connecté, la différence se fera par le fait que les utilisateurs connectés pourront y déposer de nouveaux commentaires.<br>
Le point de l'API utilisé dans cette US sera la gestion et l'utilisation de la base de données, en effet tous les commentaires ainsi que leur auteur y seront enregistrés. Mais ce point sera également réutilisé lors de la connexion, en effet l'ajout de commentaire n'est possible qu'après inscription et connexion de l'utilisateur.<br>
Ainsi, nous retrouverons sur cette page, une partie présentant l'intérêt de celle-ci, tout en rappelant certaines règles d'utilisation, nous retrouverons également dans cette section un bouton permettant la connexion, accompagné d'un texte expliquant la nécessité de se connecter pour ajouter de nouveaux commentaires. Une fois l'utilisateur connecté, ce bouton disparait pour laisser place à un formulaire permettant l'envoi de nouveaux commentaires. Le champ auteur du formulaire ne pourra pas être modifié, ainsi les utilisateurs désirant déposer un avis ne pourront pas le faire sous une fausse identité.<br>
Il faudra également retrouver la possibilité au professeur de supprimer certains commentaires, cela pourra se faire via un bouton suppression.<br>
Nous retrouverons enfin la section commentaire dans laquelle tous les commentaires seront bien évidemment listés.

## Scénario

En tant qu'utilisateur non connecté, je souhaite pouvoir accéder à une section de commentaires me permettant de me faire un avis sur les cours du professeur.<br>
En tant qu'utilisateur connecté, je souhaite pouvoir ajouter de nouveaux commentaires dans cette section. <br>
En tant que professeur, je souhaite pouvoir supprimer un commentaire qui ne respecte pas les règles d'utilisation.<br>

### Scénario 1 : Utilisateur non connecté
En tant qu'utilisateur non connecté, je peux avoir accès à cette section commentaire sans pouvoir y en envoyer de nouveaux. J'aimerais également avoir un bouton de redirection vers la connexion afin de faciliter celle-ci.

### Scénario 2 : Utilisateur connecté
En tant qu'utilisateur connecté, je peux avoir accès à cette section commentaire tout en pouvant y en envoyer de nouveaux. Mon nom d'auteur ne peut néanmoins pas être modifié.

### Scénario 3 : Administrateur
En tant qu'administrateur, je souhaite pouvoir supprimer certains commentaires si ceux-ci ne respectent pas les règles d'utilisation.

### Scénario 4 : Champ mal rempli 
Etant donné qu'un champ du formulaire n'a pas été correctement rempli, un message d'erreur apparait stipulant que le champ doit être rempli correctement.

### Scénario 5 : Formulaire correctement rempli
Etant donné que le formulaire a été correctement rempli, le commentaire est envoyé à la base de données avec le contenu de celui-ci et le nom et prénom de l'auteur connecté, le commentaire se rajoute ainsi dans la section commentaire.

## Critères d'acceptation
* Les utilisateurs non connectés ont accès à la page commentaire sans pouvoir y déposer d'avis.
* Les utilisateurs connectés ont accès à la page commentaire et peuvent y déposer des avis.
* Les administrateurs (ici le professeur) a accès à la page et peut soit y a ajouter des commentaires, soit en supprimer.
* Le formulaire est composé d'un champ auteur et d'un champ contenu.
* Le champ auteur du formulaire est automatiquement rempli par le nom et prénom de l'utilisateur connecté et ne peut pas être modifié par celui-ci.
* Les commentaires sont envoyés correctement à la base de données grâce à un bouton d'envoi.

## Prérequis
Pour la réalisation de cette US, certains points sont nécessaires :
* Le compte du professeur doit être créé en mode admin et non pas en mode user (étudiant).
* La liaison avec la base de données doit être crée et fonctionnelle.
* La redirection vers cette nouvelle page doit être créée.
* Une différence entre les utilisateurs non connectés et connecté doit être bien présente dans le projet en général.

## Emplacement
Cette section doit être accessible par tous types d'utilisateurs et doit se situer dans la barre de navigation du site.

## Maquettes 
### Visuel d'accès
![Maquette1](https://user-images.githubusercontent.com/49406566/118863537-4fbdf900-b8df-11eb-986e-9fcde490241f.PNG)
### Visuel utilisateur non connecté
![Maquette2](https://user-images.githubusercontent.com/49406566/118866102-f6a39480-b8e1-11eb-999e-c819a2e57142.PNG)
### Visuel utilisateur connecté
![Maquette3](https://user-images.githubusercontent.com/49406566/118866657-821d2580-b8e2-11eb-8890-994d808edc1a.PNG)
### Visuel administrateur
![Maquette4](https://user-images.githubusercontent.com/49406566/118866940-d45e4680-b8e2-11eb-923a-9dd77fdcd156.PNG)

## Champs utilisés 
Les champs utilisés seront ici le champ auteur du formulaire qui aura pour valeur le nom et prénom de l'utilisateur connecté et qui ne pourra pas être modifié ainsi que le contenu du commentaire que celui veut envoyer. <br>
L'administrateur aura un bouton supplémentaire permettant la suppression de commentaire.

## API et Lien utilisés
Pour permettre la liaison entre le formulaire de commentaires et la base de données, il faudra utiliser les mêmes liens et la même API que pour les enregistrements et connexion car ceux-ci permettront de vérifier que l'utilisateur est bien connecté et a ainsi le droit d'ajouter un nouveau commentaire mais également la liaison vers une nouvelle table créée qui est la table des commentaires. 

## En cas de réussite 
En cas de réussite, le commentaire est bien envoyé et enregistré dans la base de données avec l'auteur de celui-ci. Le commentaire est automatiquement ajouté à la liste des commentaires et l'utilisateur est automatiquement ré-envoyé vers la page de commentaires et voit ainsi son commentaire être rajouté en "direct". 

## En cas d'échec
En cas d'échec, si par exemple le formulaire n'est pas correctement rempli, un message d'erreur apparait et invite l'utilisateur a complété correctement le champ du formulaire posant problème.

## Technologies utilisées
Les technologies utilisées ici sont les liaisons créées par Symfony avec la base de données, mais également le Twig qui permet de récupérer tous les commentaires de la table via son controller.