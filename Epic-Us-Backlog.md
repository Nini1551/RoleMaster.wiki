# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

* Utilisateur : Toute personne qui veut accéder à la plateforme. Pour devenir utilisateur, il doit se créer un compte sur la plateforme.

* Maître du jeu : Un utilisateur qui crée une campagne est considéré comme le maître du jeu de cette campagne.

* Joueur : Un utilisateur qui crée un personnage est considéré comme le joueur de ce personnage.

# 2. EPICs

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)_

## EPIC01 - Système de création et gestion de compte

L’utilisateur doit pouvoir s’inscrire, se connecter et se déconnecter de la plateforme. Il doit pouvoir modifier ses données personnelles. Pour ce faire, il faut qu’il ait accès à une barre de navigation rendant accessible ces différentes options.
* [US01-01 : Accès à une barre de navigation](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog#us01-01--acc%C3%A8s-%C3%A0-une-barre-de-navigation)
* [US01-02 : Inscription sur la plateforme](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog#us01-02--inscription-sur-la-plateforme)
* [US01-03 : Connexion et déconnexion de la plateforme](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog#us01-03--connexion-et-d%C3%A9connexion-de-la-plateforme)
* [US01-04 : Accès à une page de gestion de profil](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog#us01-04--acc%C3%A8s-%C3%A0-une-page-de-gestion-de-profil)  

## EPIC01 - Système de création de personnages

L'utilisateur doit pouvoir créer et supprimer des personnages. Pour chacun de ces personnages, il doit pouvoir créer des notes, nommer ces notes et les supprimer.
* [US02-01 : Création de personnage](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog/_edit#us02-01--cr%C3%A9ation-de-personnage)
* [US02-02 : Création de note de personnage](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog#us01-01--acc%C3%A8s-%C3%A0-une-barre-de-navigation)

# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté

Les tâches techniques sont disponible via [le GitHub Project](https://github.com/users/Nini1551/projects/5/views/1).

## US01-01 : Accès à une barre de navigation

### Description
En tant qu’utilisateur, je souhaite avoir accès à une barre de navigation afin d’accéder facilement à chaque page de la plateforme. La barre de navigation doit être intuitive, visible en tête de toutes les pages et permettre une navigation fluide entre les différentes sections de la plateforme. Elle doit inclure des liens vers plusieurs pages clés : la page d’accueil via un logo, la page d’inscription à la plateforme et la page de connexion à la plateforme.

### Critère d’acceptance
* La barre de navigation doit être visible et fonctionnelle en tête de chaque page de la plateforme.
* A gauche, la barre de navigation doit arborer un logo qui, lorsqu’il est cliqué,redirige vers la page 
d’accueil de la plateforme
* A droite, la barre de navigation contient un bouton “S’inscrire” qui redirige vers la page d’inscription de la plateforme.
* A droite, la barre de navigation contient un bouton “Se connecter” qui redirige vers la page de connexion de la plateforme.

### Prérequis
/

## US01-02 : Inscription sur la plateforme

### Description
En tant qu’utilisateur, je souhaite m’inscrire sur la plateforme afin de m’y créer un compte et de profiter des services de la plateforme. Le processus d'inscription doit être simple, rapide et sécurisé, permettant aux utilisateurs de s'enregistrer en fournissant les informations nécessaires telles que leur pseudonyme, leur adresse e-mail et mot de passe. Une confirmation du mot de passe est aussi demandée.

### Critère d’acceptance
* Sur une page dédiée, un formulaire permet aux utilisateurs de saisir leurs informations personnelles et de créer un compte lorsque les valeurs sont valides.
* Un pseudonyme est considéré comme valide s’il contient au moins 3 caractères, ne contient pas d’espace vide et est unique.
* Une adresse e-mail est considéré comme valide quand elle est unique et suit ce format : 
  * Au minimum 3 caractères non-spéciaux et non-espace qui n’est pas un point au début ou à la fin.
  * Un arobase
  * Au minimum 3 caractères non-spéciaux et non-espace qui n’est pas un point au début ou à la fin.
  * Un point
  * Au minimum 2 lettres qui n’est pas un point au début ou à la fin.
* Un mot de passe est considéré comme valide quand il contient au minimum 8 caractères, une lettre minuscule, une lettre majuscule, un chiffre et caractère spécial.
* Le mot de passe est stocké crypté dans la base de données via la fonction de hachage SHA-256 
* Une fois inscrit, le pseudonyme, l’adresse email et le mot de passe de l’utilisateur doivent être présents dans la base de données dans la table liée aux utilisateurs.
* Après son inscription, l’utilisateur doit être redirigé vers la page de connexion.

### Prérequis
/

## US01-03 : Connexion et déconnexion de la plateforme

### Description
En tant qu’utilisateur, je souhaite pouvoir me connecter et me déconnecter de la plateforme avec mon compte afin de profiter des services de la plateforme quand je le souhaite. Le processus de connexion doit être rapide et sécurisé, permettant aux utilisateurs d'accéder à leurs comptes en saisissant leurs identifiants (adresse e-mail et mot de passe). La déconnexion doit être facile à réaliser, assurant que les utilisateurs peuvent sécuriser leur compte lorsqu'ils ont terminé leur session.

### Critère d’acceptance
* Sur une page dédiée, les utilisateurs peuvent saisir leur adresse e-mail et mot de passe pour se connecter à leur compte dans le cas où les données correspondent à une entrée de la base de données.
* Afin d’être vérifier, le mot de passe est préalablement haché via la fonction SHA-256
* Une fois connecté, l’utilisateur doit pouvoir se déconnecter via un bouton arborant un logo adéquat qui a remplacé les boutons “S’inscrire” et “Se connecter” dans la barre de navigation.

### Prérequis
* [US01-01 : Accès à une barre de navigation](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog/_edit#us01-01--acc%C3%A8s-%C3%A0-une-barre-de-navigation)
* [US01-02 : Inscription sur la plateforme](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog/_edit#us01-02--inscription-sur-la-plateforme)

## US01-04 : Accès à une page de gestion de profil

### Description
En tant qu’utilisateur, je souhaite avoir accès à une page de gestion de profil afin de modifier mes données d’utilisateur. Cette page doit permettre aux utilisateurs de visualiser et de mettre à jour leurs informations personnelles telles que leur mot de passe et leur photo de profil. Elle doit être sécurisée et facile à utiliser pour garantir que les utilisateurs peuvent gérer leurs informations de manière autonome.

### Critère d’acceptance
* Via une page dédiée, les utilisateurs doivent pouvoir modifier leur données personnelles tels que leur mot de passe. Celui-ci doit être valide. Pour être valide, un mot de passe doit contenir au moins 8 caractères dont une lettre minuscule, une lettre majuscule, un nombre et un caractère spécial. Pour confirmer son nouveau mot de passe, l’utilisateur devra le confirmer en l’écrivant une seconde fois. L’utilisateur sera ensuite déconnecté et redirigé vers la page de connexion.
* L’utilisateur doit pouvoir accéder à son profil via sa photo de profil qui est arboré à gauche du symbole de déconnexion dans la barre de navigation. Si l’utilisateur n’a pas de photo de profil, celle-ci est remplacée par une image par défaut.
* L’utilisateur peut modifier son mot de passe en appuyant sur un bouton avec une icône adéquate située à gauche de son mot de passe.
* L’utilisateur doit pouvoir uploader une image qui sera utilisée comme sa photo de profil.
* L’utilisateur doit pouvoir changer sa photo de profil en cliquant dessus.

### Prérequis
* [US01-03 : Connexion et déconnexion de la plateforme](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog/_edit#us01-03--connexion-et-d%C3%A9connexion-de-la-plateforme)

## US02-01 : Création de personnage

### Description
En tant qu’utilisateur, je souhaite pouvoir créer des personnages. Les personnages seront créés via un nom. Une fois créés, les personnages s'afficheront en dessous du formulaire de création et pourront être supprimé via un bouton. Cliquer sur le nom d'un personnage amène vers une page propre à ce personnage.

### Critère d’acceptance
* Via un formulaire dédié, l'utilisateur doit pouvoir créé un personnage via un nom. Celui-ci est obligatoire et ne peut contenir d'espaces. Deux personnages d'un même utilisateur ne peuvent pas avoir le même nom.
* Une fois créé, le personnage doit s'afficher en dessous du formulaire de création, l'un dessous de l'autre. Chaque personnage affichera son nom et un bouton pour le supprimer.
* Supprimer un personnage le fait disparaitre de la liste.
* Cliquer sur le nom d'un personnage doit amener à une page propre à ce personnage qui affiche au minimum le nom de celui-ci.

### Prérequis
/

## US02-02 : Création de note de personnage

### Description
En tant qu’utilisateur, je souhaite pouvoir créer des notes de personnages. Les personnages seront créés via un nom et une description de note. Une fois créés, les notes s'afficheront en dessous du formulaire de création et pourront être supprimé via un bouton.

### Critère d’acceptance
* Via un formulaire dédié, l'utilisateur doit pouvoir créé une note via un nom et une description de note. Le nom est obligatoire et ne peut contenir d'espaces. Deux notes d'un même personnage ne peuvent avoir le même nom
* Une fois créé, la note doit s'afficher en dessous du formulaire de création, l'un dessous de l'autre. Chaque note affichera son nom et un bouton pour le supprimer.
* Supprimer une note la fait disparaitre de la liste.

### Prérequis
* [US02-01 : Création de personnage](https://github.com/Nini1551/RoleMaster/wiki/Epic-Us-Backlog/_edit#us02-01--cr%C3%A9ation-de-personnage)
