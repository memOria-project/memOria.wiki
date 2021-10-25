# 15/10/21 - Sprint 3 
La journée est dédiée à la présentation. Notre objectif est de faire participer nos professeurs et helpers, en leur faisant réaliser/parcourir un paquet de carte. Une branche en local est créé pour  mieux controler le parcours des paquets sur cette partie de la présentation. 
Nous avons parcourus la présentation 3 fois ensemble afin d'améliorer notre flow et nous assurer le respect du temps imparti. 

Un bug d'affichage de dernière minute force à une légère modification de la base de donnée afin de supprimer les cartes mises en cause.
Autrement, pas de changement nécessaire.
L'équipe se met d'accord pour se retrouver le 3 novembre pour continuer ensemble le travail sur l'application. 

# 14/10/21 - Sprint 3
De très nombreux ajustements et correction de bug sont mis en place sur l'ensemble du site. Le délais des cartes correctement devinées a été mis en place (en remplacement de la sauvegarde des cartes manquées). L'interface utilisateur a aussi été améliorée, avec l'ajout d'un compteur pour les cartes devinées correctement, ainsi qu'un retour utilisateur plus claire quand une carte est créé (un message de confirmation/erreur disparait/réapparait à chaque soumission).

## Resultats atteints
* les cartes correctement devinées par l'utilisateurs sont reportées (en lieu et place de la sauvegarde des cartes manquées)
* Redesign de l'éditeur de carte, afin qu'il soit flexible
* Ajout d'un compteur de cartes correctement devinées, amélioration des messages de confirmation/erreur etc.

# 13/10/21 - Sprint 3 
La journée était dédiée à l'ajout des dernières pages nécessaires pour la présentaiton, notamment la page de présentation d'équipe (mis sous forme de cartes) et de la page 404. De nombreux bugs ont aussi été corrigé en front. 

## Resultats atteints
* Ajout de la page "Equipe"
* redesign de la 404
* remplacement/amélioration/harmonisation de la majorité des boutons 
* les menu d'inscription et de connexion sont maintenant flexibles

# 12/10/21 - Sprint 3 
La journée a été prise en partie par la démo blanche. Celle ci s'est bien déroulé et a permis de montrer l'ensemble du travail réalisée sur le CSS depuis vendredi. Le format de la présentation, avec deux présentateurs qui dialoguent tout le long des 8 minutes, a été apprécié.
Le reste de la journée a permis l'ajout de styles génériques pour les boutons et l'amélioration des modales, qui étaient trop sombres en contraste avec le design lumineux du site.

## Resultats atteints
* dévelopement de designs génériques pour les boutons
* redesign des modales
* présentation blanche

# 11/10/21 - Sprint 3 
L'objectif de la journée est d'avoir le meilleur résultat possible pour la démo blanche du lendemain. Après s'être mis d'accord sur le parcours suivi lors de la présentation, nous nous concentrons sur les pages qui seront visitées afin de donner une impression optimale.

## Resultats atteints
* amélioration et implantation des nouvelles "cards" sur tout le site, notamment sur l'éditeur de Decks, en utilisant la fonction "mixin" de sass
* amélioration de la page d'accueil 
* redesign du formulaire d'inscription
* harmonisation et correction de bugs d'affichage qui aurait pu géner la présentation 


# 10/10/21 - Sprint 3 
Lors de cette journée, nous nous sommes entendus sur une charte graphique. Nous avons opté pour un style graphique minimaliste et épuré, qui correspond à l'objectif éducatif de l'app ainsi qu'au temps restant. Nous avons auss fait un peu de peer programming pour s'assurer que nous avions la même compréhension des conventions, puis avons travaillé sur le css chacun de notre coté. Les progrès notables se trouvent du coté du menu et de la div 'card", qui sont maintenant flexibles et visuellement plus attractifs.

## Resultats atteints
* consensus autour de la charte graphique et des conventions à suivre (par ex BEM)
* redesign du menu, en tant que visiteur ou utilisateur connecté
* redesign de la div "card", incluant une animation de retournement

# 08/10/21 - Sprint 2 -Sprint 3
Une journée de présentation avec la rétrospective le matin, et de réorganisation suite au départ de Yann. La rétrospective confirme que nous avons remplis nos objectifs en terme de fonctionnalités, mais que nous sommes en retard en ce qui concerne le design, l'attractivité et l'intuitivité de l'interface utilisateur. 
Considérant cela ainsi que le départ de Yann, il est décidé que le back aidera le front. Un plan est mis en place et les roles sont distribués. La priorité sera de s'entendre sur une charte de graphique, de composer ensemble plusieurs éléments communs tels que le menu de navigation, puis de se distribuer les pages. 
Le samedi sera pris libre, mais le dimanche sera utilisé pour s'assurer d'atteindre les objectifs fixés. 

## Resultats atteints
* l'utilisateur peut maintenant créer ses propres paquets
* l'équipe a mis en place un plan pour compenser la nouvelle composition d'équipe


# 07/10/21 - Sprint 2 (officiellement, jour de repos) 
Lors de cette journée, le lien a été fait entre front et back vis  à vis du report de carte. Les deux équipes ont aussi travaillé sur la mise à jour des données utilisateurs, et le back a créé les routes pour la création et modification de paquets.
Nous nous sommes rendus compte que le back et le front n'avait pas la même compréhension du report de carte: le front avait prévu que les cartes fausses seraient marquées (afin qu'elles soient sauvegardées pour 24h), tandis que le back s'attendaient à renvoyer les cartes répondues correctement (qui seraient alors exclus du paquet pour 24h). Il a été décidé que sur le court terme, les deux systèmes étaient semblables pour l'utilisateur, et que le système mis en place par le front (sauvegarde des cartes fausses pour 24h) serait conservé pour le moment. 
Yann nous a informé qu'il devait quitter le projet pour des raisons personnelles - nous espérons encore qu'il pourra revenir terminer avec nous, mais nous réfléchiossions à des ajustements pour le lendemain ainsi que pour le reste du projet. 


## Resultats atteints

* report des cartes pour 24H mis en place
* L'utilisateur peut maintenant mettre à jour ses données personnelles
* création de la route POST /deck pour créer et mettre à jour des paquets

# 06/10/21 - Sprint 2 (officiellement, jour de repos) 
La priorité est maintenant pour tous le report des cartes en fonction des réponses utilisateur. Coté front, l'utilisateur a maintenant le choix de son "mode de jeu" via une nouvelle modale, et le système a été modifié pour être capable de fonctionner en boucle (quand l'utilisateur a réussi toutes ses cartes, il a l'option de recommencer depuis le début). En back, les routes ont été construites pour introduire un délais de 24h sur certaines cartes.
## Resultats atteints
* en front: création d'une boucle dans le système de report de carte, afin que l'utilisateur ait toujours l'option de continuer à parcourir le paquet d'une façon ou d'une autre
* en back: création des routes POST /card/delay, et mise à jour de la route GET user/infos pour y ajouter les cartes reportées


# 05/10/21 - Sprint 2 (officiellement, jour de repos) 
La journée a été plus fructueuse que la précédente, et a vu la mise en place de la première version du report de cartes, gérés complètement en front. Coté back, c'est la complétion des CRUDS des cartes, la suppression étant maintenant gérée. Des améliorations de la documentation et des scripts ont également été notés en back, ainsi que des améliorations de "qualité de vie" coté front

## Resultats atteints
* première version du report des cartes (en front uniquement)
* implantation de la route DELETE /card
* amélioration du retour utilisateur: implantation de redictions de page après login/registration, réalisation d'un spinner en css  pour indiquer les processus de chargement

# 04/10/21 - Sprint 2
La journée a été difficile avec beaucoup de difficultés techniques et peu de progrès visibles. Les bases sont posées cependant pour travailler sur la dernière feature clé du MVP: le report des cartes en fonction des réponses. L'équipe décide de travailler lors des trois journées "de repos" - à l'exception de Yann qui ne peut le faire pour des raisons personnelles. 

## Resultats atteints
* intégration de la lecture du MD dans le Deck Editor
* solution (buggé) de retrait de cartes avec un 'onclick' sur le bouton carte suivante
* finalisation des routes cartes perso
* optimisation des routes utilisateurs

# 01/10/21 - Sprint 2

La journée a permis un nouveau retour de Aleks & Baptiste (voir plus bas). En front, le focus a été sur l'éditeur de carte, qui permet maintenant d'ajouter des images, des gifs, ainsi que d'inclure facilement du MD Javascript/HTML/CSS via des boutons dédiés. En back, l'équipe a continué son travail sur les fonctionalités utilisateurs, avec notamment les routes user/cards qui renvoient les decks/cartes personnels.
 
## Autres
Discussion avec Aleks & Baptiste: 
* ils valident notre approche de la gestion des paquets quand un utilisateur supprime son compte: par défaut, on supprime les paquets. A l'avenir, on offrira l'opportunité à l'utilisateur "d'offrir" ses decks à la communauté
* il n'est pas nécessaire de tout mettre dans le store de REDUX, uniquement les variables qui sont utilisées dans plusieurs composants
* quand on veut comprendre une librairie, il vaut mieux forker son github pour observer le code. 
* on est dans les temps, notre projet est solide, on a bien fait de laisser le css pour la fin


# 30/09/21 - Sprint 2
Gros progrès en front comme en back, avec la publication de la page d'édition des decks et du formulaire d'inscription, ainsi que des routes post de cartes en back et des progrès réalisés dans les routes /post des utilisateurs. 

 
## Resultats atteints
* Première version de la page d'édition des decks
* Première version de la page d'inscription
* routes POST de /card déployés
* routes POST de /user préparés en local
* l'utilisateur peut désormais accéder à un paquet et y ajouter des cartes


# 29/09/21 - Sprint 2
La journée a permis la mise en place de l'éditeur de carte et l'implantation en back d'une route renvoyant toutes cartes (nécessaires pour l'affichage du deck)

 
## Resultats atteints
* Première version de l'éditeur de carte
* routes des cartes en back 

## Autres
Nous avons fait une revue de code tous ensemble sur le processus d'authentification, du front au back. Nous avons pu en retirer une vue d'ensemble utile. 


# 28/09/21 - Sprint 1/2
Journée de rétrospective. La présentation a reçu des retours positifs sur nos progrès. La journée a permis de finaliser la connection entre l'API et le front et de préparer le travail sur les cartes/decks de l'utilisateur. 

 
## Resultats atteints
* librairie identifiée pour la coloration syntaxique et lecture/écriture du Markdown
* La page de visualisation d'un deck tire les cartes de la base de données, et plus de données statiques
* cartes de l'utilisateur sont mis en place en back

## Resultats atteints
Nous avons parlé de: 
- choix d'un framework css (est-ce nécessaire)
- besoin d'un cookie "http only" pour storer le token

# 27/09/21 - Sprint 1
La journée a permis la finalisation de l'authentification, tant front-end que back-end et le premier draft de la page de lecture de cartes. 
 
## Resultats atteints
* Authentification finalisée tant en front qu'en back. Il est désormais possible de se connecter depuis des profils présents dans la DB via un système JWT et de consulter sa page de profil 
* back: travail sur les les routes users pour renvoyer des decks personalisés, et sur les routes cards pour envoyer les cartes des paquets. Ces changements doivent encore être déployés
* Intégration de ESLint standard en front  



# 24/09/21 - Sprint 1
La journée a été dédiée au debuggage de la connection front/back (notamment les erreurs CORS) et l'authentification, qui n'a pas pu être achevée, mais qui est en bonne voie. 
 
## Resultats atteints
* connection front/back réalisés en local et en ligne
* back: travail sur les routes login et user. Mise en place de la structure pour JWT
* front: reducer et middleware pour les utilisateurs et l'identification mise en place. 

## Tâches OPTIONELS pour le week-end
* back: finaliser les routes login et user
* front: mettre en place les champs controlés pour l'authentification (a priori Jean), mettre en place le design de la page d'accueil (a priori Yann), peut être aussi commencer le boulot sur la page vu de paquet individuel. 


# 23/09/21 - Sprint 1
Cette journée a commencé avec une réunion d'update auprès des Helpers. Ils nous ont guidé sur les options disponibles pour l'authentification et ont également donné des conseils sur la structure de l'app, du css, et des breaking points. Les retours sur nos progrès ont été positifs, même si nous avons encore des doutes sur notre capacité à tout faire dans les temps (notamment sur le sprint 1!) 

## Resultats atteints
* back: deploiement et constructions des routes de decks
* front: preparation des middlewares etc. pour la connection avec le back

## Tâches pour le lendemain
* finaliser la connection front/back
* mettre en place l'authentification 

## Autres
* Discussion sur les commit GIT, la difficulté de s'accorder sur ce qu'est un scope etc. et le fait qu'il faudra du temps pour qu'on soit cohérent entre nous

# 22/09/21 - Sprint 1

Cette journée a permis au back et au front de mettre en place la structure de leur app. Le front a pu déployé sur AWS et Netlify. 

## Resultats atteints
* Coté front: 
- Create React app, react router dom, redux ont été set up 
- page d'accueil avec design basique
- deploiement netlify/AWS

* coté back 
- création du serveur express
- création de la base de données, de plusieurs routes, travail sur l'entité "delay"
- intégration des premières données

## Tâches pour le lendemain
* coté back: déploiement et harmonisation 
* coté front: connexion avec le back, amélioration de la page d'accueil, mise en anglais de la terminologie 

## Autres
* discussion sur l'importance de demander de l'aide, de ne pas hésiter à juste aller se reposer si on est claqué.

# 21/09/21 - Cloture Sprint 0/ Début Sprint 1
L'objectif du jour est de présenter notre projet, de s'accorder sur les conventions à suivre, et sur la structure générale de l'app, afin de pouvoir commencer à CODER :) 


## Resultats atteints

* Projet présenté lors des rétrospectives, et bien reçu par les autres groupes/helper
* Consensus autour de la nomenclature des commits, avec utilisation de Commitizen (présentation de l'extension/npm package par Jean)
* Consensus atour de l'utilisation du monorepo (présentation de Vincent)
* création de la structure générale de l'app et premier commit

## Taches pour demain
* **Vincent:** 
  - faire un draft de config pour ESLint
  - initialiser la DB

* **Souleymane:** 
  - faire un diagramme/schema pour l'attribution des pull-requests?
  - initialiser le Router de l'API et créer 1 ou 2 routes basiques (sans appel à la BDD pour le moment)

* **Yann:**
  - créer un premier draft de design pour la page d'accueil

* **Jean:** 
  - finaliser le fichier config pour Commitizen
  - créer la structure de l'app front



# 20/09/21 - Sprint 0
L'objectif du jour est de finaliser tous les documents préparatoires pour être prêt pour la rétrospective (et SPRINT 1!) 


## Resultats atteints

* Wireframes terminés en groupe 
* CdC, MCD et dico de données révisés et finalisés en groupe, pour que ces docs soient alignés avec les Wireframes
* discussion ouverte sur GIT et les méthodes pour éviter les conflits et bugs

## Taches pour le lendemain
* **Vincent:** 
  - en coordination avec Yann, préparation de la présentation suivante: 
    1min = Presentation générale (Vincent)
    3min = wireframe (Yann)
    2min = SPRINT 1 (Vincent)
    1min = questions ouvertes (Vincent)

  - (optionel): relire doc sur GIT FLOW

* **Souleymane:** 
  - Relire GIT FLOW et autres documentations pouvant faciliter le travail sur GIT
  - tester Ocam

* **Yann:**
  - en coordination avec Vincent, préparation de la présentation suivante: 
    1min = Presentation générale (Vincent)
    3min = wireframe (Yann)
    2min = SPRINT 1 (Vincent)
    1min = questions ouvertes (Vincent)

  - (optionel): relire doc sur GIT FLOW"

* **Jean:** 
  - Tester l'extension  Commitzen support pour en faire la présentation demain https://github.com/O-clock-Uther/projet-22-memoria/projects/1#card-68742127
  - tester Ocam 





# 17/09/21 - Sprint 0
L'objectif du jour est d'adapter nos docs conceptuels en fonction des retours des Helpers, et de continuer le travail sur les wireframes et les docs de la BDD 


## Resultats atteints

* Meeting avec les Helpers: Plusieurs arbitrages sont définis et opérés. Voir le Minutes: 
https://docs.google.com/document/d/1mZB1ZcwKHuML7hQC1cUPFvC7xBxL26YwfBcPNaJHFdw/edit#


## Taches pour lundi
* **Vincent:** 
  - en coordination avec Souleymane, mettre à jour le MCD et le dico des données
  - Ajouter des annotations sur ses wireframes
  - Ajouter l'arborescence au CdC

* **Souleymane:** 
  - en coordination avec Vincent, mettre à jour le MCD et le dico des données
  - Ajouter des annotations sur ses wireframes

* **Yann:**
  - Ajouter des annotations sur ses wireframes
  - Ajouter les bonus dans les "User Stories"

* **Jean:** 
  - Ajouter des annotations sur ses wireframes
  - Mettre à jour le CdC en fonction des décisions prises dans le meeting




# 16/09/21 - Sprint 0
L'objectif du jour est de terminer le draft du CdC et de planifier le travail sur les wireframes et la MCD


## Resultats atteints

* CdC: sections présentation, besoins, fonctionalités, technos et routes validés niveau contenu. La section "user stories" est couverte pour le MVP, mais les bonus doivent encore être faits
https://docs.google.com/document/d/1-YeDn0GSpnM5cA6a-T1oEZROdSgzSIQmrbiTvSuOpFQ/edit#

* Wireframes: Validation du template et répartition des pages auprès de chaque membre de l'équipe 
https://whimsical.com/wireframes-memoria-AHCjwVyKsKqjDYBYjGxRfa 

* MCD: Premier draft terminé
https://docs.google.com/document/d/1XjEl73Q0RE69FRzpXzUwOGsUpfDGGwxwBGsRgD8M_zI/edit#


## Taches pour demain
* **Vincent:** 
  - en coordination avec Souleymane, explorer la création d'un "Dictionnaire de données"
  - Réaliser les 2 pages avec ses initiales dans whimsical
  - Préparer une présentation pour les parties "présentations/fonctionalités" du CdC

* **Souleymane:** 
  - Réaliser les 2 pages avec ses initiales dans whimsical
  - Préparer une présentation pour le MDC
  - soutient Vincent vis à vis du dico des données 

* **Yann:**
  - Réaliser les 2 pages avec ses initiales dans whimsical
  - Ajouter les bonus dans les "User Stories"
  - Préparer une présentation pour les wireframes

* **Jean:** 
  - Réaliser les 2 pages avec ses initiales dans whimsical
  - Relire de A à Z le CdC et assurer sa cohérence
  - Préparer une présentation pour les parties techniques du CdC


# 15/09/21 - Sprint 0

L'objectif du jour est de progresser le plus loin possible vers un premier draft de CdC, à partager avec nos helpers! 

## Resultats atteints:

* Consensus atteint sur les éléments devant figurer dans la partie "présentation" et "fonctionalités"
* Brainstorming sur les technologies 

## Taches pour demain: 
* **Vincent:** finaliser les parties présentation/besoins/fonctionalités"
* **Souleymane:** en coordination avec Vincent, finaliser les routes et technos backs 
* **Jean:** en coordination avec Yann, mettre à jour routes et technos front 
* **Yann:** préparer un espace whimsical et une première wireframe exemple, afin de faciliter les échanges du lendemain
* **Tous**, en fonction des dispos: mettre à jour les autres parties du cDc, notamment les users stories


# 14/09/21 - Sprint 0
L'objectif du jour est de poser les bases de la conception du projet

## Resultats atteints:

* Attribution des rôles
* Clarification du planning (voir page "Absence/indisponibilité")
* Réalisation d'un Brainstorming sur les apps existantes et les directions pouvant être prises
https://docs.google.com/spreadsheets/d/19cbFVc51cmRXRnJ1U62EWdpsoK9FzzbCAsR-5HuvoWI/edit
* Réalisation d'un template pour le cahier des charges https://docs.google.com/document/d/1-YeDn0GSpnM5cA6a-T1oEZROdSgzSIQmrbiTvSuOpFQ/edit#

## Taches pour demain: 

* Réfléchir sur le cahier de charge, et optionnelement, faire un draft à partager avec le groupe
https://docs.google.com/document/d/1-YeDn0GSpnM5cA6a-T1oEZROdSgzSIQmrbiTvSuOpFQ/edit#




