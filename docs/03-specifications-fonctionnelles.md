# Spécifications fonctionnelles

| Élément | Valeur |
|---------|--------|
| Projet | Fidel Portfolio |
| Document | Spécifications fonctionnelles |
| Version | 1.1 |
| Auteur | Fidel Nziengui Ateba |
| Statut | À valider |
| Dernière mise à jour | 12/12/2026 |

---

← [Cahier des charges](02-cahier-des-charges.md) | [Spécifications techniques →](04-specifications-techniques.md)

## Sommaire

1. [Introduction](#1-introduction)
2. [Acteurs](#2-acteurs)
3. [Vue d'ensemble fonctionnelle](#3-vue-densemble-fonctionnelle)
4. [Parcours utilisateurs](#4-parcours-utilisateurs)
5. [User Stories](#5-user-stories)
6. [Spécifications des fonctionnalités](#6-spécifications-des-fonctionnalités)
7. [Règles métier](#7-règles-métier)
8. [Cas particuliers et gestion des erreurs](#8-cas-particuliers-et-gestion-des-erreurs)
9. [Traçabilité](#9-traçabilité)
10. [Documents liés](#10-documents-liés)

---

## 1. Introduction

### 1.1 Objet du document

Ce document décrit les spécifications fonctionnelles du projet **Fidel Portfolio**.

Il traduit les besoins et les exigences fonctionnelles définis lors des phases de cadrage en comportements attendus de l'application.

Il précise notamment les fonctionnalités accessibles aux utilisateurs, les parcours de navigation, les règles de fonctionnement ainsi que les comportements attendus dans les différents cas d'utilisation.

### 1.2 Objectifs

Les spécifications fonctionnelles ont pour objectifs de :

- définir précisément le comportement attendu de l'application ;
- formaliser les interactions entre les utilisateurs et le portfolio ;
- servir de référence lors de la conception et du développement ;
- permettre la définition ultérieure des cas de test ;
- assurer la traçabilité entre les besoins, les exigences, les fonctionnalités et les tests.

### 1.3 Périmètre

Ce document couvre les fonctionnalités prévues pour la **version 1 (V1)** de Fidel Portfolio.

Il porte notamment sur :

- la consultation de la page d'accueil ;
- la consultation des projets ;
- la consultation détaillée d'un projet ;
- la recherche et le filtrage des projets ;
- l'accès aux liens externes ;
- la prise de contact ;
- la gestion du thème clair ou sombre ;
- les principaux comportements de navigation et d'interface ;
- l'authentification de l'administrateur ;
- l'accès à l'espace d'administration ;
- la consultation des projets depuis l'administration ;
- l'ajout de projets ;
- la modification de projets ;
- la publication et la dépublication des projets ;
- la suppression de projets ;
- la persistance des données relatives aux projets.

Les choix d'implémentation, de technologies, d'infrastructure et d'architecture ne sont pas définis dans ce document. Ils seront traités dans les documents techniques correspondants.

---

## 2. Acteurs

Cette section identifie les différents types d'utilisateurs susceptibles d'interagir avec l'application.

La V1 du portfolio ne prévoit pas de création de compte ni d'authentification pour les visiteurs.

Les fonctionnalités publiques sont accessibles sans authentification.

Un mécanisme d'authentification est toutefois prévu pour l'administrateur afin de protéger l'accès aux fonctionnalités de gestion des projets.

### 2.1 Visiteur

Le **visiteur** représente l'acteur principal de l'application.

Il peut notamment :

- consulter la page d'accueil ;
- découvrir le profil et le positionnement professionnel du développeur ;
- accéder à la liste des projets ;
- rechercher des projets à l'aide de mots-clés ;
- filtrer les projets par catégorie ;
- consulter la présentation détaillée d'un projet ;
- accéder à une démonstration lorsqu'elle est disponible ;
- accéder au dépôt d'un projet lorsque celui-ci est public ;
- accéder aux profils externes proposés, notamment GitHub et LinkedIn ;
- contacter le développeur par courrier électronique ;
- choisir entre le thème clair et le thème sombre.

### 2.2 Recruteur ou responsable technique

Le **recruteur ou responsable technique** constitue un profil particulier de visiteur dont l'objectif principal est d'évaluer le profil professionnel du développeur.

Il doit notamment pouvoir :

- identifier rapidement les domaines de compétences ;
- consulter les technologies utilisées ;
- examiner les projets présentés ;
- comprendre synthétiquement la nature des projets réalisés ;
- accéder aux démonstrations publiques lorsqu'elles sont disponibles ;
- accéder aux dépôts ou aux ressources externes associées aux projets lorsqu'ils sont disponibles.

### 2.3 Client potentiel

Le client potentiel consulte le portfolio afin d'évaluer les projets réalisés et les compétences mobilisées.

Il peut notamment :

- consulter les projets présentés ;
- identifier les domaines auxquels les projets sont associés ;
- consulter les technologies utilisées lorsqu'elles sont renseignées ;
- consulter les ressources visuelles associées aux projets ;
- accéder à la description d'un projet ;
- accéder à une démonstration publique lorsqu'elle est disponible ;
- accéder au dépôt ou à la documentation externe d'un projet lorsqu'ils sont disponibles ;
- utiliser les moyens de contact mis à disposition dans le portfolio.

Son objectif principal est de comprendre rapidement la nature des projets réalisés et d'accéder, lorsqu'il le souhaite, aux ressources externes permettant d'en examiner plus précisément la réalisation.

### 2.4 Administrateur

L'**administrateur** représente le propriétaire du portfolio disposant des autorisations nécessaires pour gérer les projets présentés dans l'application.

Contrairement aux visiteurs, l'administrateur doit s'authentifier avant d'accéder aux fonctionnalités de gestion.

Il peut notamment :

- accéder à l'espace d'administration ;
- consulter les projets administrables ;
- ajouter un projet ;
- modifier les informations d'un projet ;
- publier un projet ;
- dépublier un projet sans le supprimer ;
- supprimer un projet ;
- gérer les informations nécessaires à sa présentation publique ;
- se déconnecter de l'espace d'administration.

### 2.5 Synthèse des acteurs

| Acteur | Objectif principal | Authentification |
|--------|--------------------|------------------|
| Visiteur | Découvrir le profil, les compétences et les projets. | Non |
| Recruteur / Responsable technique | Évaluer les compétences, réalisations et méthodes de travail. | Non |
| Client potentiel | Évaluer les réalisations avant une éventuelle prise de contact. | Non |
| Administrateur | Gérer les projets et leur publication dans le portfolio. | Oui |

---

## 3. Vue d'ensemble fonctionnelle

La V1 de **Fidel Portfolio** permet à un visiteur de découvrir le profil professionnel du développeur, d'explorer ses réalisations et d'identifier les compétences et méthodes mobilisées dans ses différents projets.

L'application est organisée autour de plusieurs blocs fonctionnels complémentaires.

### 3.1 Accueil

La page d'accueil constitue le point d'entrée principal du portfolio.

Elle doit permettre au visiteur de :

- identifier rapidement le développeur ;
- comprendre son positionnement professionnel ;
- obtenir une première vision de ses domaines de compétences ;
- accéder à la présentation des projets grâce à un appel à l'action **« Découvrir mes projets »** ;
- accéder aux principaux moyens de contact et profils externes proposés.

La page d'accueil privilégie une présentation visuelle du profil. Les projets ne sont pas directement présentés sur cette page afin de conserver une séparation claire entre la présentation du développeur et la consultation de ses réalisations.

### 3.2 Consultation des projets

Une page dédiée permet au visiteur de consulter l'ensemble des projets publiés dans le portfolio.

Les projets sont affichés sous forme de cartes synthétiques.

Chaque carte présente au minimum :

- le titre du projet ;
- la ou les catégories associées ;
- un accès à la présentation détaillée du projet.

Elle peut également présenter, lorsqu'elles sont disponibles ou pertinentes :

- une description synthétique ;
- les principales technologies associées au projet.

Les projets peuvent notamment être associés aux catégories suivantes :

- Développement ;
- DevOps ;
- DevSecOps ;
- Cloud ;
- Autres.

Un même projet peut être associé à plusieurs catégories lorsque cela est pertinent.

### 3.3 Consultation détaillée d’un projet

Le visiteur doit pouvoir consulter une vue détaillée d’un projet sélectionné.

Cette vue doit permettre de présenter les informations disponibles pour le projet, notamment :

- son titre ;
- sa description lorsqu’elle est renseignée ;
- ses catégories ;
- les technologies associées lorsqu’elles sont renseignées ;
- ses ressources visuelles lorsqu’elles existent ;
- un lien vers une démonstration publique lorsqu’elle existe ;
- un lien vers le dépôt ou la documentation externe lorsqu’il existe.

Les informations techniques détaillées relatives à la conception, à la réalisation, aux tests ou au déploiement peuvent être consultées au travers des ressources externes associées au projet lorsqu’elles sont disponibles.

### 3.4 Recherche de projets

Le visiteur doit pouvoir rechercher un projet à partir de termes saisis dans une barre de recherche.

La recherche doit pouvoir porter notamment sur :

- le titre du projet ;
- sa description ;
- les catégories associées ;
- les technologies associées.

Les résultats doivent être mis à jour en fonction des termes recherchés.

Si aucun projet ne correspond à la recherche, un message explicite doit être affiché.

### 3.5 Filtrage des projets

Le visiteur peut filtrer les projets selon leur catégorie.

Les catégories prévues pour la V1 comprennent notamment :

- Développement ;
- DevOps ;
- DevSecOps ;
- Cloud ;
- Autres.

Le filtrage permet de réduire la liste des projets affichés sans modifier leur contenu.

Le visiteur doit pouvoir réinitialiser les filtres afin d'afficher de nouveau l'ensemble des projets publiés.

### 3.6 Liens externes et ressources

Le portfolio peut proposer des accès vers des ressources externes associées au développeur ou aux projets.

Ces ressources comprennent notamment :

- le profil GitHub ;
- le profil LinkedIn ;
- les dépôts publics associés aux projets ;
- les démonstrations publiques disponibles.

L'absence d'une ressource publique ne doit pas empêcher la consultation de la présentation détaillée du projet.

### 3.7 Contact

Le portfolio permet au visiteur de contacter le développeur sans nécessiter de compte utilisateur ni de formulaire de contact.

Une action **« Me contacter »** permet d'ouvrir le client de messagerie configuré sur l'appareil du visiteur.

Cette action peut préparer automatiquement :

- l'adresse électronique du destinataire ;
- l'objet du message ;
- éventuellement un contenu initial.

Le visiteur reste libre de modifier le contenu du courrier électronique avant son envoi.

### 3.8 Gestion du thème

L'application propose au minimum deux modes d'affichage :

- thème clair ;
- thème sombre.

Le visiteur peut basculer entre les deux modes.

Le choix effectué doit être mémorisé afin que le thème sélectionné puisse être restauré lors d'une visite ultérieure depuis le même environnement.

### 3.9 Adaptation aux différents écrans

Les fonctionnalités de la V1 doivent être utilisables aussi bien sur ordinateur que sur appareil mobile.

La présentation s'adapte à la taille de l'écran tout en conservant :

- l'accès aux principales fonctionnalités ;
- la lisibilité du contenu ;
- la navigation ;
- la recherche et les filtres ;
- la consultation des projets ;
- les actions de contact et les liens externes.

### 3.10 Animations et transitions

L'interface peut utiliser des animations afin d'améliorer la présentation et de valoriser l'expérience utilisateur.

Elles peuvent notamment concerner :

- les transitions entre certains états de l'interface ;
- l'apparition progressive de contenus ;
- les éléments apparaissant lors du défilement ;
- les interactions avec certains composants.

Les animations ne doivent pas empêcher ou ralentir l'accès aux informations et fonctionnalités principales.

### 3.11 Synthèse fonctionnelle

| ID | Bloc fonctionnel | Fonction principale |
|----|------------------|---------------------|
| BF-001 | Accueil | Présenter le profil et orienter le visiteur vers les projets. |
| BF-002 | Projets | Présenter l'ensemble des projets publiés. |
| BF-003 | Consulter le détail d'un projet | Afficher les informations détaillées d'un projet ainsi que ses technologies, catégories, ressources visuelles et liens disponibles. |
| BF-004 | Rechercher un projet | Permettre une recherche textuelle sur les projets à partir des informations pertinentes. |
| BF-005 | Filtrage | Filtrer les projets selon leur catégorie. |
| BF-006 | Ressources externes | Accéder aux profils, dépôts et démonstrations publics. |
| BF-007 | Contact | Permettre la prise de contact par courrier électronique. |
| BF-008 | Thème | Basculer entre les thèmes clair et sombre et conserver la préférence. |
| BF-009 | Responsive | Permettre l'utilisation du portfolio sur différentes tailles d'écran. |
| BF-010 | Animations | Enrichir l'expérience visuelle sans nuire à l'utilisation. |
| BF-011 | Administration | Authentifier l'administrateur et permettre la gestion des projets. |

### 3.12 Administration des projets

La V1 propose un espace d'administration réservé au propriétaire du portfolio.

Après authentification, l'administrateur peut gérer les projets présentés dans l'application.

Il doit pouvoir :

- consulter les projets existants ;
- ajouter un nouveau projet ;
- modifier un projet ;
- publier un projet ;
- dépublier un projet sans le supprimer ;
- supprimer un projet ;
- gérer les informations nécessaires à sa présentation.

Les opérations réalisées depuis l'espace d'administration doivent être persistantes afin que les modifications soient conservées et puissent être reflétées dans la partie publique du portfolio.

---

## 4. Parcours utilisateurs

Cette section décrit les principaux parcours permettant aux visiteurs d'atteindre leurs objectifs dans l'application.

Les parcours doivent rester simples et limiter le nombre d'actions nécessaires pour accéder aux informations essentielles.

### 4.1 Découverte du profil

**Objectif :** permettre à un visiteur de comprendre rapidement le positionnement professionnel du développeur.

**Parcours :**

1. Le visiteur accède à la page d'accueil.
2. Il découvre la présentation du développeur et son positionnement professionnel.
3. Il identifie les principaux domaines de compétences présentés.
4. Il peut accéder aux profils externes proposés, notamment GitHub et LinkedIn.
5. Il peut poursuivre sa visite en sélectionnant l'action **« Découvrir mes projets »**.

**Résultat attendu :** le visiteur dispose d'une première compréhension du profil et peut accéder facilement aux réalisations.



### 4.2 Découverte des projets

**Objectif :** permettre au visiteur de parcourir les réalisations du développeur.

**Parcours :**

1. Depuis la page d'accueil, le visiteur sélectionne **« Découvrir mes projets »**.
2. L'application affiche la page regroupant les projets.
3. Le visiteur consulte les différentes cartes présentées.
4. Chaque carte lui permet d'identifier le titre, le résumé, les technologies et les catégories associées au projet.
5. Le visiteur sélectionne **« Voir le détail »** sur le projet qui l'intéresse.
6. L'application affiche la page détaillée correspondante.

**Résultat attendu :** le visiteur peut passer rapidement d'une présentation générale des réalisations à l'étude détaillée d'un projet.

### 4.3 Consultation détaillée d’un projet

**Acteur principal :** Visiteur

**Précondition :** Le projet sélectionné doit exister et être publié.

**Scénario nominal :**

1. Le visiteur sélectionne un projet depuis la liste des projets.
2. Le système affiche les informations détaillées disponibles pour ce projet.
3. Le visiteur peut consulter notamment :
   - le titre du projet ;
   - sa description lorsqu'elle est renseignée ;
   - les catégories auxquelles il appartient ;
   - les technologies associées lorsqu'elles existent ;
   - les ressources visuelles associées lorsqu'elles existent.
4. Lorsqu'un lien vers une démonstration est disponible, le visiteur peut l'utiliser pour accéder à la version publique ou déployée du projet.
5. Lorsqu'un lien vers un dépôt est disponible, le visiteur peut l'utiliser pour accéder au dépôt ou à la documentation externe associée au projet.

**Scénarios alternatifs :**

- Si aucune technologie n'est associée au projet, aucune technologie n'est affichée.
- Si aucune ressource visuelle n'est associée au projet, le projet reste consultable sans illustration.
- Si aucun lien de démonstration n'est renseigné, l'action correspondante n'est pas proposée.
- Si aucun lien vers un dépôt n'est renseigné, l'action correspondante n'est pas proposée.

**Postcondition :** Le visiteur dispose des informations présentes dans le portfolio et peut, lorsque les ressources correspondantes existent, accéder aux ressources externes associées au projet.

### 4.4 Recherche d’un projet

Le visiteur peut rechercher un projet à partir d'un ou plusieurs termes de recherche.

La recherche peut porter notamment sur :

- le titre du projet ;
- sa description ;
- les catégories auxquelles il est associé ;
- les technologies qui lui sont associées.

Les résultats correspondant aux termes saisis sont affichés à l'utilisateur.

Si aucun projet ne correspond à la recherche, un état explicite indique qu'aucun résultat n'a été trouvé.

Le visiteur peut modifier ou supprimer les termes saisis afin d'effectuer une nouvelle recherche ou de revenir à l'ensemble des projets publiés.

### 4.5 Filtrage des projets

**Objectif :** permettre au visiteur de consulter les projets appartenant à un domaine particulier.

**Parcours :**

1. Le visiteur accède à la page des projets.
2. Il sélectionne une catégorie, par exemple :
   - Développement ;
   - DevOps ;
   - DevSecOps ;
   - Cloud ;
   - Autres.
3. L'application affiche les projets correspondant au filtre sélectionné.
4. Le visiteur peut consulter le détail d'un projet.
5. Il peut réinitialiser le filtre afin d'afficher de nouveau l'ensemble des projets publiés.

**Résultat attendu :** le visiteur peut cibler rapidement les réalisations correspondant au domaine qu'il souhaite évaluer.



### 4.6 Prise de contact

**Objectif :** permettre au visiteur de contacter facilement le développeur.

**Parcours :**

1. Le visiteur sélectionne l'action **« Me contacter »**.
2. L'application déclenche l'ouverture du client de messagerie configuré sur son appareil.
3. L'adresse électronique du développeur est automatiquement renseignée.
4. Un objet et éventuellement un contenu initial peuvent être proposés.
5. Le visiteur peut modifier le message avant de l'envoyer depuis son propre client de messagerie.

**Résultat attendu :** le visiteur peut initier une prise de contact sans création de compte ni saisie dans un formulaire du portfolio.



### 4.7 Changement de thème

**Objectif :** permettre au visiteur d'adapter l'affichage à sa préférence.

**Parcours :**

1. Le visiteur accède au portfolio.
2. Il sélectionne le contrôle permettant de basculer entre le thème clair et le thème sombre.
3. L'interface applique le thème sélectionné.
4. Le choix est mémorisé.
5. Lors d'une visite ultérieure depuis le même environnement, l'application restaure la préférence enregistrée.

**Résultat attendu :** le visiteur retrouve son mode d'affichage préféré entre deux visites.

### 4.8 Authentification de l'administrateur

**Objectif :** permettre à l'administrateur d'accéder aux fonctionnalités de gestion du portfolio.

**Parcours :**

1. L'administrateur accède à la page d'authentification.
2. Il renseigne ses informations d'authentification.
3. Il soumet sa demande d'authentification.
4. L'application vérifie les informations fournies.
5. Si elles sont valides, l'application autorise l'accès à l'espace d'administration.
6. Si elles sont invalides, l'accès est refusé et un message d'erreur est affiché.

**Résultat attendu :** seul un administrateur authentifié peut accéder aux fonctionnalités d'administration.



### 4.9 Ajout d'un projet

**Objectif :** permettre à l'administrateur d'ajouter une nouvelle réalisation au portfolio.

**Parcours :**

1. L'administrateur authentifié accède à l'espace d'administration.
2. Il sélectionne l'action permettant d'ajouter un projet.
3. L'application affiche l'interface de création.
4. L'administrateur renseigne les informations du projet.
5. Il valide la création.
6. L'application vérifie les données saisies.
7. Si les données sont valides, le projet est enregistré en brouillon.
8. L'application confirme la création du projet.

**Résultat attendu :** le nouveau projet est enregistré en brouillon et reste inaccessible aux visiteurs jusqu'à sa publication.



### 4.10 Modification d'un projet

**Objectif :** permettre à l'administrateur de mettre à jour une réalisation existante.

**Parcours :**

1. L'administrateur authentifié consulte les projets depuis l'espace d'administration.
2. Il sélectionne le projet à modifier.
3. Il sélectionne l'action de modification.
4. L'application affiche les informations actuelles du projet.
5. L'administrateur modifie les informations souhaitées.
6. Il valide les modifications.
7. L'application vérifie les données.
8. Si elles sont valides, les modifications sont enregistrées.
9. L'application confirme la mise à jour.

**Résultat attendu :** les nouvelles informations du projet sont enregistrées et remplacent les précédentes.



### 4.11 Suppression d'un projet

**Objectif :** permettre à l'administrateur de retirer un projet du portfolio.

**Parcours :**

1. L'administrateur authentifié consulte les projets depuis l'espace d'administration.
2. Il sélectionne le projet à supprimer.
3. Il déclenche l'action de suppression.
4. L'application demande une confirmation.
5. L'administrateur confirme la suppression.
6. L'application supprime le projet.
7. L'application confirme la suppression.

**Résultat attendu :** le projet supprimé n'est plus disponible dans le portfolio.



### 4.12 Consultation des projets dans l'administration

**Objectif :** permettre à l'administrateur d'identifier les projets qu'il peut gérer.

**Parcours :**

1. L'administrateur authentifié accède à l'espace d'administration.
2. L'application affiche la liste des projets et indique pour chacun s'il est en brouillon ou publié.
3. L'administrateur peut sélectionner un projet.
4. Les actions de modification, de suppression, de publication ou de dépublication sont accessibles selon l'état du projet.
5. Une action permettant d'ajouter un nouveau projet est également disponible.

**Résultat attendu :** l'administrateur dispose d'une vue lui permettant de gérer les projets existants et d'en créer de nouveaux.



### 4.13 Déconnexion de l'administrateur

**Objectif :** permettre à l'administrateur de terminer sa session.

**Parcours :**

1. L'administrateur authentifié sélectionne l'action de déconnexion.
2. L'application met fin à sa session.
3. L'accès aux fonctionnalités protégées n'est plus autorisé.
4. L'administrateur est redirigé vers une page publique ou vers la page d'authentification.

**Résultat attendu :** les fonctionnalités d'administration ne sont plus accessibles sans nouvelle authentification.

### 4.14 Synthèse des parcours

| ID | Parcours | Point de départ | Résultat principal |
|----|----------|-----------------|--------------------|
| PU-001 | Découverte du profil | Accueil | Compréhension du profil professionnel |
| PU-002 | Découverte des projets | Accueil | Accès à la liste des réalisations |
| PU-003 | Consultation détaillée d'un projet | Liste des projets | Consultation des informations et ressources associées au projet |
| PU-004 | Recherche d'un projet | Projets | Affichage des projets correspondant aux termes recherchés |
| PU-005 | Filtrage des projets | Projets | Identification de projets par catégorie |
| PU-006 | Prise de contact | Interface du portfolio | Ouverture du client de messagerie |
| PU-007 | Changement de thème | Interface du portfolio | Application et mémorisation du thème choisi |
| PU-008 | Authentification de l'administrateur | Page d'administration | Accès sécurisé à l'administration |
| PU-009 | Ajout d'un projet | Administration | Création d'un projet en brouillon |
| PU-010 | Modification d'un projet | Administration | Mise à jour d'un projet existant |
| PU-011 | Suppression d'un projet | Administration | Retrait d'un projet |
| PU-012 | Consultation des projets administrables | Administration | Accès à la liste des projets à gérer |
| PU-013 | Déconnexion de l'administrateur | Administration | Fin de la session d'administration |

---

## 5. User Stories

Les User Stories décrivent les principales fonctionnalités de l'application du point de vue de ses utilisateurs.

Elles sont formulées selon la structure suivante :

> En tant que **[acteur]**, je veux **[action]**, afin de **[objectif]**.


### 5.1 Consultation du profil

#### US-001 — Découvrir le profil

**En tant que visiteur**,  
je veux identifier rapidement le profil et le positionnement professionnel du développeur,  
afin de comprendre ses domaines de compétences.

#### US-002 — Accéder aux projets depuis l'accueil

**En tant que visiteur**,  
je veux pouvoir sélectionner l'action **« Découvrir mes projets »**,  
afin d'accéder aux réalisations présentées dans le portfolio.

### 5.2 Consultation des projets

#### US-003 — Consulter la liste des projets

**En tant que visiteur**,  
je veux consulter la liste des projets présentés dans le portfolio,
afin de découvrir les réalisations disponibles.

#### Critères d'acceptation

- les projets publiés sont présentés sous une forme permettant de les distinguer ;
- chaque projet affiche au minimum son titre et ses catégories ;
- la description peut être affichée lorsqu'elle est renseignée ;
- les technologies associées peuvent être affichées lorsqu'elles existent ;
- chaque projet permet d'accéder à sa consultation détaillée.

#### US-004 — Consulter le détail d'un projet

**En tant que visiteur**,  
je veux consulter les informations détaillées d'un projet,
afin de mieux comprendre sa nature et d'accéder aux ressources associées.

#### Critères d'acceptation

- le titre du projet est affiché ;
- la description est affichée lorsqu'elle est renseignée ;
- les catégories associées sont affichées ;
- les technologies associées sont affichées lorsqu'elles existent ;
- les ressources visuelles sont affichées lorsqu'elles existent et respectent l'ordre défini ;
- les ressources visuelles informatives disposent d'une alternative textuelle ;
- un accès à la démonstration est proposé lorsqu'un lien de démonstration est renseigné ;
- un accès au dépôt ou à la documentation externe est proposé lorsqu'un lien correspondant est renseigné.

### 5.3 Recherche et filtrage

#### US-005 — Rechercher un projet

**En tant que visiteur**,  
je veux rechercher des projets à partir de mots-clés,  
afin d'identifier rapidement les réalisations correspondant à mon besoin ou à mon domaine d'intérêt.

#### US-006 — Filtrer les projets

**En tant que visiteur**,  
je veux filtrer les projets selon leur catégorie,  
afin de consulter uniquement les réalisations appartenant à un domaine particulier.

#### US-007 — Réinitialiser la recherche et les filtres

**En tant que visiteur**,  
je veux pouvoir réinitialiser mes critères de recherche et de filtrage,  
afin de retrouver l'ensemble des projets publiés.



### 5.4 Ressources associées aux projets

#### US-008 — Accéder à une démonstration

**En tant que visiteur**,  
je veux pouvoir accéder à la démonstration publique d'un projet lorsqu'elle existe,  
afin d'observer concrètement le résultat obtenu.

#### US-009 — Accéder au dépôt public

**En tant que visiteur**,  
je veux pouvoir accéder au dépôt public d'un projet lorsqu'il est disponible,  
afin de consulter les ressources techniques rendues publiques.

#### US-010 — Identifier un dépôt non public

**En tant que visiteur**,  
je veux être informé lorsqu'un dépôt ou le code d'un projet n'est pas public,  
afin de comprendre l'absence de lien vers son code source.



### 5.5 Liens professionnels et contact

#### US-011 — Accéder aux profils professionnels

**En tant que visiteur**,  
je veux pouvoir accéder aux profils GitHub et LinkedIn du développeur,  
afin de consulter ses autres informations et activités professionnelles publiques.

#### US-012 — Contacter le développeur

**En tant que visiteur**,  
je veux pouvoir initier l'envoi d'un courrier électronique au développeur,  
afin de pouvoir facilement prendre contact avec lui.



### 5.6 Préférences d'affichage

#### US-013 — Changer de thème

**En tant que visiteur**,  
je veux pouvoir choisir entre un thème clair et un thème sombre,  
afin d'adapter l'affichage à ma préférence.

#### US-014 — Conserver le thème sélectionné

**En tant que visiteur**,  
je veux que mon choix de thème soit conservé entre mes visites,  
afin de retrouver automatiquement mon mode d'affichage préféré.



### 5.7 Consultation sur différents appareils

#### US-015 — Consulter le portfolio sur différents écrans

**En tant que visiteur**,  
je veux pouvoir consulter et utiliser les fonctionnalités du portfolio sur ordinateur et sur appareil mobile,  
afin de bénéficier d'une expérience adaptée à mon appareil.


### 5.8 Administration des projets

#### US-016 — S'authentifier

**En tant qu'administrateur**,  
je veux m'authentifier,  
afin d'accéder de manière sécurisée aux fonctionnalités de gestion du portfolio.

#### US-017 — Ajouter un projet

**En tant qu'administrateur**,  
je veux ajouter un nouveau projet,  
afin de publier une nouvelle réalisation dans le portfolio.

#### US-018 — Modifier un projet

**En tant qu'administrateur**,  
je veux modifier un projet existant,  
afin de maintenir ses informations à jour.

#### US-019 — Supprimer un projet

**En tant qu'administrateur**,  
je veux supprimer un projet,  
afin de retirer une réalisation qui ne doit plus être présentée.

#### US-020 — Consulter les projets administrables

**En tant qu'administrateur**,  
je veux consulter les projets existants depuis l'espace d'administration,  
afin de pouvoir sélectionner ceux que je souhaite gérer.

#### US-021 — Se déconnecter

**En tant qu'administrateur**,  
je veux pouvoir me déconnecter de l'espace d'administration,  
afin de terminer ma session d'administration.

### 5.9 Synthèse des User Stories

| ID | Fonctionnalité | Acteur principal | Priorité |
|----|----------------|------------------|----------|
| US-001 | Découvrir le profil | Visiteur | Haute |
| US-002 | Accéder aux projets depuis l'accueil | Visiteur | Haute |
| US-003 | Consulter la liste des projets | Visiteur | Haute |
| US-004 | Consulter le détail d'un projet | Visiteur | Haute |
| US-005 | Rechercher un projet | Visiteur | Haute |
| US-006 | Filtrer les projets | Visiteur | Haute |
| US-007 | Réinitialiser la recherche et les filtres | Visiteur | Haute |
| US-008 | Accéder à une démonstration | Visiteur | Moyenne |
| US-009 | Accéder au dépôt public | Visiteur | Haute |
| US-010 | Identifier un dépôt non public | Visiteur | Haute |
| US-011 | Accéder aux profils professionnels | Visiteur | Haute |
| US-012 | Contacter le développeur | Visiteur | Haute |
| US-013 | Changer de thème | Visiteur | Moyenne |
| US-014 | Conserver le thème sélectionné | Visiteur | Moyenne |
| US-015 | Consulter le portfolio sur différents écrans | Visiteur | Haute |
| US-016 | S'authentifier | Administrateur | Haute |
| US-017 | Ajouter un projet | Administrateur | Haute |
| US-018 | Modifier un projet | Administrateur | Haute |
| US-019 | Supprimer un projet | Administrateur | Haute |
| US-020 | Consulter les projets administrables | Administrateur | Haute |
| US-021 | Se déconnecter | Administrateur | Haute |

---

## 6. Spécifications des fonctionnalités

Cette section décrit le comportement attendu des principales fonctionnalités de la V1 de **Fidel Portfolio**.

Chaque fonctionnalité est identifiée par un identifiant unique `SF-xxx` afin de faciliter sa traçabilité avec les besoins, les User Stories et les futurs cas de test.

---

### 6.1 Présentation du profil

#### SF-001 — Affichage de la page d'accueil

| Élément | Description |
|---------|-------------|
| Objectif | Présenter rapidement le profil professionnel du développeur. |
| Acteur | Visiteur |
| Priorité | Haute |
| User Stories | US-001, US-002 |

La page d'accueil doit permettre au visiteur d'identifier rapidement le développeur et son positionnement professionnel.

Elle doit présenter au minimum :

- l'identité du développeur ;
- son positionnement professionnel ;
- une présentation synthétique de ses domaines de compétences ;
- un élément visuel représentant le développeur ;
- une action **« Découvrir mes projets »**.

L'action **« Découvrir mes projets »** dirige le visiteur vers la page regroupant les projets.

La page d'accueil ne présente pas directement une sélection de projets.

**Résultat attendu :** le visiteur comprend rapidement le positionnement professionnel du développeur et peut poursuivre vers ses réalisations.

---

### 6.2 Consultation des projets

#### SF-002 — Affichage des projets

L'application doit permettre d'afficher uniquement les projets publiés sous une forme synthétique.

Chaque projet présenté doit permettre au minimum d'identifier :

- son titre ;
- sa ou ses catégories.

Lorsqu'elles sont renseignées, la présentation peut également inclure :

- une description synthétique ;
- les technologies associées ;
- une ressource visuelle représentative.

La sélection d'un projet doit permettre d'accéder à sa consultation détaillée.

---

#### SF-003 — Consultation détaillée d'un projet

L'application doit permettre au visiteur de consulter les informations détaillées d'un projet publié.

La vue détaillée doit permettre de présenter :

- le titre du projet ;
- sa ou ses catégories ;
- sa description lorsqu'elle est renseignée ;
- les technologies associées lorsqu'elles existent ;
- les ressources visuelles associées lorsqu'elles existent ;
- les alternatives textuelles associées aux ressources visuelles informatives ;
- un lien vers une démonstration publique lorsqu'il est renseigné ;
- un lien vers le dépôt ou la documentation externe lorsqu'il est renseigné.

Les informations qui ne sont pas applicables à un projet peuvent être omises.

**Résultat attendu :** le visiteur doit pouvoir comprendre la nature du projet, les principales informations qui lui sont associées et accéder, lorsqu'elles existent, aux ressources externes permettant d'en savoir davantage.

---

### 6.3 Recherche et filtrage

#### SF-004 — Recherche par mots-clés

Le système doit permettre au visiteur de rechercher des projets à partir d'un ou plusieurs termes saisis.

La recherche doit pouvoir porter sur les informations pertinentes associées aux projets, notamment :

- le titre ;
- la description ;
- les catégories ;
- les technologies.

Les résultats doivent être mis à jour en fonction des termes recherchés.

---

#### SF-005 — Filtrage par catégorie

Le système doit permettre au visiteur de filtrer les projets selon leur catégorie.

Un projet peut appartenir à plusieurs catégories.

Le filtrage doit prendre en compte les catégories effectivement associées à chaque projet.

---

### 6.4 Ressources associées aux projets

#### SF-006 — Accès à une démonstration

| Élément | Description |
|---------|-------------|
| Objectif | Permettre l'accès au résultat public d'un projet. |
| Acteur | Visiteur |
| Priorité | Moyenne |
| User Story | US-008 |

Lorsqu'une démonstration publique est disponible pour un projet, sa page détaillée doit proposer une action **« Voir la démo »**.

Cette action dirige le visiteur vers la démonstration correspondante.

Si aucune démonstration n'existe, l'action ne doit pas être proposée.

---

#### SF-007 — Accès au dépôt d'un projet

| Élément | Description |
|---------|-------------|
| Objectif | Permettre la consultation du code rendu public. |
| Acteur | Visiteur |
| Priorité | Haute |
| User Stories | US-009, US-010 |

Chaque projet doit distinguer l'un des états suivants pour son dépôt ou sa documentation externe :

- **absent**, lorsqu'aucune ressource n'est associée ;
- **public**, lorsqu'un lien public peut être présenté ;
- **privé**, lorsqu'une ressource existe mais ne doit pas être exposée.

Lorsqu'un dépôt public est associé à un projet, sa page détaillée doit proposer une action **« Voir le dépôt »**.

Lorsque le dépôt n'est pas public, aucun lien vers le code source privé ne doit être exposé.

Une indication telle que **« Dépôt privé »** ou **« Code non public »** peut être affichée afin d'expliquer l'absence d'accès au dépôt.

---

### 6.5 Profils externes et contact

#### SF-008 — Accès aux profils professionnels

| Élément | Description |
|---------|-------------|
| Objectif | Permettre l'accès aux profils professionnels externes. |
| Acteur | Visiteur |
| Priorité | Haute |
| User Story | US-011 |

Le portfolio doit proposer un accès aux profils professionnels publics du développeur.

La V1 prévoit notamment :

- GitHub ;
- LinkedIn.

La sélection d'un lien dirige le visiteur vers le profil externe correspondant.

---

#### SF-009 — Prise de contact

| Élément | Description |
|---------|-------------|
| Objectif | Permettre au visiteur d'initier une prise de contact. |
| Acteur | Visiteur |
| Priorité | Haute |
| User Story | US-012 |

Une action **« Me contacter »** doit être accessible depuis le portfolio.

Lorsqu'elle est sélectionnée :

1. le client de messagerie configuré sur l'appareil du visiteur est sollicité ;
2. l'adresse électronique du développeur est renseignée ;
3. un objet peut être prérempli ;
4. un contenu initial peut éventuellement être proposé.

L'envoi du message est réalisé depuis le client de messagerie du visiteur et non directement par le portfolio.

Aucun formulaire de contact n'est requis pour la V1.

---

### 6.6 Gestion du thème

#### SF-010 — Changement de thème

| Élément | Description |
|---------|-------------|
| Objectif | Permettre au visiteur de personnaliser l'affichage. |
| Acteur | Visiteur |
| Priorité | Moyenne |
| User Story | US-013 |

L'interface doit proposer :

- un thème clair ;
- un thème sombre.

Le visiteur doit pouvoir basculer entre les deux thèmes depuis l'interface.

Le changement doit être appliqué à l'ensemble de l'interface concernée.

---

#### SF-011 — Mémorisation du thème

| Élément | Description |
|---------|-------------|
| Objectif | Conserver la préférence d'affichage du visiteur. |
| Acteur | Visiteur |
| Priorité | Moyenne |
| User Story | US-014 |

Lorsqu'un visiteur sélectionne un thème, son choix doit être conservé entre ses visites lorsque son environnement le permet.

Lors d'une visite ultérieure, le thème précédemment choisi doit être restauré automatiquement.

Le mécanisme technique utilisé pour assurer cette persistance sera défini dans les spécifications techniques.

---

### 6.7 Adaptation de l'interface

#### SF-012 — Consultation sur différents écrans

| Élément | Description |
|---------|-------------|
| Objectif | Garantir l'accès aux fonctionnalités principales sur différentes tailles d'écran. |
| Acteur | Visiteur |
| Priorité | Haute |
| User Story | US-015 |

Le portfolio doit pouvoir être consulté sur ordinateur et sur appareil mobile.

L'adaptation de l'interface ne doit pas supprimer l'accès aux fonctionnalités principales, notamment :

- la navigation ;
- la consultation des projets ;
- la recherche ;
- le filtrage ;
- la consultation détaillée d'un projet ;
- le changement de thème ;
- les liens externes ;
- la prise de contact.

Les modalités techniques précises d'adaptation aux différentes tailles d'écran seront définies dans les spécifications techniques.

---

### 6.8 Animations de l'interface

#### SF-013 — Animations et transitions

| Élément | Description |
|---------|-------------|
| Objectif | Enrichir l'expérience visuelle du portfolio. |
| Acteur | Visiteur |
| Priorité | Moyenne |

L'interface peut proposer des animations et transitions, notamment :

- des transitions entre certains états ;
- des apparitions progressives de contenu ;
- des animations déclenchées lors du défilement ;
- des retours visuels lors des interactions.

Les animations doivent rester secondaires par rapport au contenu et ne doivent pas empêcher l'utilisation des fonctionnalités principales.

Les contraintes de performance et d'accessibilité associées aux animations seront précisées dans les spécifications non fonctionnelles et techniques.

---

### 6.9 Administration des projets

#### SF-014 — Authentification de l'administrateur

| Élément | Description |
|---------|-------------|
| Objectif | Contrôler l'accès aux fonctionnalités d'administration. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Story | US-016 |

L'administrateur doit pouvoir fournir les informations nécessaires à son authentification.

Si les informations fournies sont valides, l'application autorise l'accès à l'espace d'administration.

Si elles sont invalides, l'accès doit être refusé et un message d'erreur doit être présenté.

Les fonctionnalités d'administration ne doivent pas être accessibles à un utilisateur non authentifié.

---

#### SF-015 — Accès à l'espace d'administration

| Élément | Description |
|---------|-------------|
| Objectif | Permettre à l'administrateur de gérer les projets. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Stories | US-016, US-020, US-022 |

Après authentification, l'administrateur doit pouvoir accéder à un espace dédié à la gestion des projets.

Cet espace doit permettre au minimum :

- de consulter les projets existants ;
- d'ajouter un projet ;
- de publier un projet ;
- de dépublier un projet ;
- de sélectionner un projet à supprimer ;
- de se déconnecter.

Lorsqu'une opération administrative modifiant les données est en cours de traitement, l'application doit :

- informer l'administrateur qu'un traitement est en cours ;
- prévenir les soumissions multiples accidentelles d'une même opération depuis l'interface concernée ;
- adapter les actions disponibles en fonction de l'état du traitement.

Lorsque le résultat de l'opération est connu, l'interface doit présenter son résultat et permettre la poursuite des actions compatibles avec celui-ci.

Lorsque le résultat de l'opération ne peut pas être déterminé, l'application doit mettre fin à l'état d'attente et appliquer le comportement défini par CP-019.

---

#### SF-016 — Ajout d'un projet

| Élément | Description |
|---------|-------------|
| Objectif | Permettre la création d'un nouveau projet. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Story | US-017 |

L'administrateur doit pouvoir créer un projet en renseignant les informations nécessaires à sa présentation.

Lorsqu'une ressource visuelle informative est ajoutée, une alternative textuelle doit pouvoir être renseignée.

L'administrateur doit obligatoirement sélectionner le statut du dépôt parmi les valeurs absent, public ou privé. Aucune valeur ne doit être présélectionnée.

Lorsque le statut sélectionné est public, le lien vers le dépôt ou la documentation externe doit être renseigné. Dans les autres cas, aucun lien ne doit être renseigné.

Les informations obligatoires définies par les règles métier doivent être renseignées avant l'enregistrement.

Si les données sont valides, l'application enregistre le projet en brouillon de manière persistante.

Si les données sont invalides ou incomplètes, l'enregistrement doit être refusé et les erreurs doivent être signalées à l'administrateur.

---

#### SF-017 — Modification d'un projet

| Élément | Description |
|---------|-------------|
| Objectif | Permettre la mise à jour d'un projet existant. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Story | US-018 |

L'administrateur doit pouvoir sélectionner un projet existant et accéder à ses informations actuelles.

Il doit pouvoir modifier les informations autorisées puis demander leur enregistrement.

Les informations modifiables comprennent le statut du dépôt et les alternatives textuelles des ressources visuelles.

Les nouvelles données doivent respecter les mêmes règles de validation que lors de la création.

Après validation, les modifications sont enregistrées de manière persistante.

---

#### SF-018 — Suppression d'un projet

| Élément | Description |
|---------|-------------|
| Objectif | Permettre le retrait d'un projet. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Story | US-019 |

L'administrateur doit pouvoir demander la suppression d'un projet existant.

Une confirmation doit être demandée avant l'exécution de la suppression.

Après confirmation, le projet est supprimé et ne doit plus être présenté dans la partie publique du portfolio.

---

#### SF-019 — Consultation des projets administrables

| Élément | Description |
|---------|-------------|
| Objectif | Permettre à l'administrateur de consulter les projets à gérer. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Story | US-020 |

L'espace d'administration doit afficher les projets existants.

Chaque projet doit pouvoir être identifié suffisamment pour permettre à l'administrateur de sélectionner les actions de gestion correspondantes.

L'administrateur doit pouvoir accéder aux actions de modification, de suppression, de publication et de dépublication depuis cette interface.

---

#### SF-020 — Déconnexion de l'administrateur

| Élément | Description |
|---------|-------------|
| Objectif | Permettre à l'administrateur de terminer sa session. |
| Acteur | Administrateur |
| Priorité | Haute |
| User Story | US-021 |

L'administrateur authentifié doit disposer d'une action permettant de se déconnecter.

Après déconnexion, l'accès aux fonctionnalités d'administration doit nécessiter une nouvelle authentification.

## 7. Règles métier

Cette section définit les règles fonctionnelles qui doivent être respectées indépendamment de l'interface ou des choix techniques d'implémentation.

Chaque règle est identifiée par un identifiant unique `RM-xxx` afin de faciliter sa traçabilité et sa vérification.

### 7.1 Gestion des projets

#### RM-001 — Présentation minimale d'un projet

Tout projet enregistré dans le portfolio doit disposer des informations minimales nécessaires à son identification et à son classement.

Un projet doit au minimum :

- comporter un titre ;
- être associé à au moins une catégorie ;
- disposer d'un statut de dépôt explicitement renseigné.

La description d'un projet est facultative mais recommandée afin de permettre au visiteur de comprendre rapidement sa nature.

Les technologies, les ressources visuelles et le lien vers une démonstration sont facultatifs et peuvent être renseignés lorsqu'ils sont pertinents et disponibles.

Le lien vers un dépôt ou une documentation externe est obligatoire lorsque le statut du dépôt est public et doit être absent dans les autres cas.

Tout nouveau projet est enregistré en brouillon. Il reste inaccessible aux visiteurs jusqu'à ce que l'administrateur le publie. La dépublication le remet en brouillon sans supprimer ses données.

---

#### RM-002 — Catégorisation des projets

Chaque projet doit être associé à au moins une catégorie.

Un projet peut appartenir à plusieurs catégories.

Les catégories prévues pour la V1 sont notamment :

- Développement ;
- DevOps ;
- DevSecOps ;
- Cloud ;
- Autres.

---

#### RM-003 — Accès au détail d'un projet

Tout projet affiché dans la liste des projets doit disposer d'une page de présentation détaillée accessible depuis sa carte.

L'accès à cette présentation ne dépend pas de l'existence d'une démonstration ou d'un dépôt public.

---

### 7.2 Démonstrations et dépôts

#### RM-004 — Disponibilité d'une démonstration

L'action **« Voir la démo »** ne doit être proposée que lorsqu'une démonstration publique et accessible est associée au projet.

L'absence de démonstration ne doit pas empêcher la consultation de la page détaillée du projet.

---

#### RM-005 — Disponibilité du dépôt

Le statut du dépôt ou de la documentation externe doit être **absent**, **public** ou **privé**.

L'action **« Voir le dépôt »** ne doit être proposée que lorsque le statut est **public** et qu'un lien public est associé au projet.

Aucun lien permettant d'accéder à un dépôt privé ne doit être exposé publiquement.

---

#### RM-006 — Identification des ressources non publiques

Lorsque le dépôt d'un projet publié est privé, la fiche du projet peut afficher la mention **« Dépôt privé »** ou **« Code non public »**.

Cette indication ne doit révéler aucune information confidentielle relative au projet.

---

### 7.3 Règles de catégorisation et de recherche

#### RM-007 — Association des technologies

Un projet peut être associé à aucune, une ou plusieurs technologies.

Une même technologie peut être associée à plusieurs projets afin de permettre sa réutilisation et son exploitation dans les mécanismes de recherche et de filtrage.

---

#### RM-008 — Combinaison de la recherche et des filtres

La recherche par mots-clés et le filtrage par catégorie peuvent être utilisés simultanément.

Lorsque plusieurs critères sont actifs, seuls les projets correspondant à l'ensemble des critères applicables doivent être affichés.

---

#### RM-009 — Absence de résultat

Lorsqu'aucun projet ne correspond aux critères actifs, aucun résultat incorrect ne doit être présenté.

L'application doit afficher le message :

**« Aucun projet correspondant. »**

Une action permettant de réinitialiser les critères doit être proposée.

---

#### RM-010 — Réinitialisation des critères

La réinitialisation de la recherche et des filtres doit permettre de revenir à l'affichage de l'ensemble des projets publiés.

---

### 7.4 Contact

#### RM-011 — Prise de contact

La prise de contact depuis la V1 est réalisée par l'intermédiaire du client de messagerie du visiteur.

Le portfolio ne réalise pas directement l'envoi du courrier électronique.

Aucun compte utilisateur ni formulaire de contact n'est requis pour cette fonctionnalité.

---

### 7.5 Préférences d'affichage

#### RM-012 — Thèmes disponibles

La V1 doit proposer au minimum :

- un thème clair ;
- un thème sombre.

---

#### RM-013 — Conservation du thème

Lorsqu'un visiteur choisit explicitement un thème, cette préférence doit être conservée entre ses visites lorsque son environnement permet cette mémorisation.

Le choix explicite du visiteur doit être privilégié lors des visites suivantes.

---

### 7.6 Navigation et accès au contenu

#### RM-014 — Accès public

Les contenus et fonctionnalités publics du portfolio sont accessibles sans création de compte ni authentification. Seuls les projets publiés sont accessibles aux visiteurs.

---

#### RM-015 — Accès aux projets depuis l'accueil

La page d'accueil doit proposer une action **« Découvrir mes projets »** permettant d'accéder à la liste des projets.

Les projets ne sont pas directement affichés sur la page d'accueil.

---

#### RM-016 — Accès aux fonctionnalités essentielles

Les fonctionnalités essentielles doivent rester accessibles sur les formats d'écran pris en charge par la V1.

Une adaptation de l'interface ne doit pas entraîner la suppression fonctionnelle de la consultation des projets, de la navigation, de la recherche, du filtrage ou de la prise de contact.

---

### 7.7 Administration des projets

#### RM-017 — Accès à l'administration

Les fonctionnalités d'administration sont réservées à un administrateur authentifié.

Un utilisateur non authentifié ou non autorisé ne doit pas pouvoir créer, modifier, publier, dépublier ou supprimer un projet.

---

#### RM-018 — Données obligatoires lors de l'enregistrement

La création ou la modification d'un projet doit respecter les informations minimales définies par **RM-001 — Présentation minimale d'un projet**.

Un projet ne peut pas être enregistré comme projet valide si les informations obligatoires ne sont pas renseignées.

---

#### RM-019 — Validation des données

Les données d'un projet doivent être validées avant leur enregistrement.

Une donnée ne respectant pas les règles définies pour le projet doit empêcher la validation de l'opération concernée.

Le statut du dépôt doit obligatoirement correspondre à l'une des valeurs autorisées : **absent**, **public** ou **privé**.

Lorsque le statut du dépôt est **public**, un lien public valide vers le dépôt ou la documentation externe doit être renseigné.

Lorsque le statut du dépôt est **absent** ou **privé**, aucun lien associé au dépôt ne doit être renseigné.

Toute incohérence entre le statut du dépôt et le lien associé doit entraîner le refus de l'opération de création ou de modification du projet.

Toute ressource visuelle informative doit posséder une alternative textuelle décrivant son contenu ou sa fonction. Une alternative vide n'est admise que pour une ressource purement décorative.

---

#### RM-020 — Persistance des projets

Toute création ou modification validée doit être conservée de manière persistante.

Les données enregistrées doivent rester disponibles après la fin de la session d'administration.

---

#### RM-021 — Modification d'un projet

Seul un projet existant peut être modifié.

La modification ne doit pas entraîner la création involontaire d'un nouveau projet.

---

#### RM-022 — Suppression d'un projet

La suppression d'un projet doit nécessiter une confirmation explicite de l'administrateur.

Après suppression, le projet ne doit plus être accessible dans la partie publique du portfolio.

---

#### RM-023 — Déconnexion

Après déconnexion, l'administrateur ne doit plus pouvoir accéder aux fonctionnalités protégées sans effectuer une nouvelle authentification.

## 8. Cas particuliers et gestion des erreurs

Cette section décrit les comportements attendus lorsque certaines données sont absentes, qu'une ressource n'est pas disponible ou qu'une action ne peut pas être réalisée normalement.

L'objectif est de garantir que l'utilisateur puisse comprendre la situation et poursuivre sa navigation sans être confronté à une interface incohérente ou bloquante.

### 8.1 Recherche sans résultat

#### CP-001 — Aucun projet correspondant

Lorsqu'aucun projet ne correspond à la recherche ou aux filtres sélectionnés :

- aucune carte projet non pertinente ne doit être affichée ;
- le message **« Aucun projet correspondant. »** doit être présenté ;
- une action permettant de réinitialiser les critères doit être disponible.

Après réinitialisation, l'ensemble des projets publiés doit de nouveau être affiché.

---

### 8.2 Recherche vide

#### CP-002 — Champ de recherche vide

Lorsque le champ de recherche est vide et qu'aucun filtre n'est actif, l'ensemble des projets publiés doit être affiché.

La suppression du contenu précédemment saisi dans le champ de recherche doit permettre de revenir à la liste correspondant aux éventuels filtres encore actifs.

---

### 8.3 Projet inexistant

#### CP-003 — Accès à un projet inexistant

Lorsqu'un visiteur tente d'accéder à une page projet inexistante ou qui n'est plus disponible, l'application ne doit pas afficher une page vide ou provoquer un blocage de la navigation.

Elle doit :

- informer le visiteur que le projet demandé n'est pas disponible ;
- lui permettre de revenir à la liste des projets ;
- lui permettre de poursuivre sa navigation dans le portfolio.

---

### 8.4 Démonstration indisponible

#### CP-004 — Absence de démonstration

Lorsqu'aucune démonstration publique n'est associée à un projet, l'action **« Voir la démo »** ne doit pas être affichée.

La page détaillée du projet reste accessible normalement.

---

### 8.5 Dépôt non public

#### CP-005 — Dépôt privé ou code non public

Lorsqu'un dépôt ne peut pas être rendu public :

- aucun lien vers le dépôt privé ne doit être exposé ;
- aucune information confidentielle ne doit être affichée ;
- une mention telle que **« Dépôt privé »** ou **« Code non public »** peut être présentée.

La présentation détaillée du projet doit rester consultable.

---

### 8.6 Ressource externe indisponible

#### CP-006 — Lien externe inaccessible

Les liens externes proposés par le portfolio doivent correspondre à des ressources configurées comme disponibles.

Lorsqu'une ressource externe n'est plus disponible, son indisponibilité ne doit pas empêcher l'utilisation du reste du portfolio.

Les liens devenus invalides doivent pouvoir être retirés ou corrigés lors de la maintenance du projet.

---

### 8.7 Échec de mémorisation du thème

#### CP-007 — Préférence de thème non conservée

Lorsque l'environnement du visiteur ne permet pas de conserver sa préférence de thème :

- le changement de thème doit continuer à fonctionner pendant la visite en cours ;
- l'impossibilité de conserver la préférence ne doit pas bloquer la navigation ;
- l'application doit utiliser son comportement d'affichage par défaut lors d'une visite ultérieure si aucune préférence ne peut être récupérée.

---

### 8.8 Client de messagerie indisponible

#### CP-008 — Impossible d'ouvrir le client de messagerie

La fonctionnalité **« Me contacter »** repose sur la capacité de l'environnement du visiteur à traiter un lien de courrier électronique.

Si aucun client de messagerie compatible n'est configuré, le portfolio ne peut pas garantir l'ouverture d'une application de messagerie.

Cette situation ne doit pas empêcher la poursuite de la navigation dans le portfolio.

---

### 8.9 Contenu visuel indisponible

#### CP-009 — Élément visuel facultatif absent

Lorsqu'un projet ne dispose pas de schéma, de capture ou d'autre contenu visuel facultatif, la page détaillée doit rester cohérente et entièrement consultable.

Aucun emplacement vide ou élément d'interface inutile ne doit être affiché uniquement pour représenter un contenu inexistant.

---

### 8.10 Animations non disponibles

#### CP-010 — Animation désactivée ou non exécutée

Les animations constituent un enrichissement visuel et ne doivent pas être nécessaires à la compréhension ou à l'utilisation du portfolio.

Si une animation ne peut pas être exécutée ou doit être réduite pour des raisons d'accessibilité, le contenu concerné doit rester accessible et compréhensible.

### 8.11 Authentification incorrecte

#### CP-011 — Informations d'authentification invalides

Lorsque les informations d'authentification fournies sont invalides :

- l'accès à l'administration doit être refusé ;
- un message d'erreur doit être présenté ;
- aucune fonctionnalité protégée ne doit devenir accessible.

---

### 8.12 Accès non authentifié

#### CP-012 — Tentative d'accès à l'administration sans authentification

Lorsqu'un utilisateur non authentifié tente d'accéder à une fonctionnalité d'administration :

- l'accès doit être refusé ;
- l'utilisateur doit être dirigé vers le mécanisme d'authentification prévu.

---

### 8.13 Données de projet invalides

#### CP-013 — Informations obligatoires manquantes ou invalides

Lorsque les informations nécessaires à l'enregistrement d'un projet sont absentes ou invalides :

- le projet ne doit pas être enregistré ;
- les erreurs identifiées doivent être signalées à l'administrateur ;
- les informations valides déjà saisies doivent être conservées lorsque cela est possible.

---

### 8.14 Échec d'enregistrement

#### CP-014 — Impossible d'enregistrer un projet

Lorsqu'une création ou une modification ne peut pas être enregistrée :

- l'application doit informer l'administrateur de l'échec ;
- elle ne doit pas présenter l'opération comme réussie ;
- les données précédemment enregistrées doivent rester cohérentes.

---

### 8.15 Modification d'un projet inexistant

#### CP-015 — Projet à modifier introuvable

Si le projet demandé n'existe plus au moment de sa modification :

- aucune modification ne doit être enregistrée ;
- l'administrateur doit être informé que le projet n'est plus disponible ;
- il doit pouvoir revenir à la liste des projets administrables.

---

### 8.16 Suppression d'un projet inexistant

#### CP-016 — Projet à supprimer introuvable

Si le projet demandé n'existe plus au moment de sa suppression :

- aucune suppression supplémentaire ne doit être effectuée ;
- l'administrateur doit être informé de la situation ;
- la liste des projets administrables doit pouvoir être actualisée.

---

### 8.17 Opération administrative fondée sur un état obsolète

#### CP-017 — Projet modifié depuis sa consultation

Lorsqu'une opération administrative portant sur un projet existant repose sur un état devenu obsolète à la suite d'une modification directe ou indirecte du projet :

- l'opération demandée doit être refusée ;
- les données précédemment enregistrées doivent être préservées ;
- l'administrateur doit être informé que le projet a été modifié depuis sa consultation ;
- les informations saisies localement et non enregistrées doivent être conservées lorsque cela est possible ;
- l'administrateur doit pouvoir consulter l'état actualisé du projet ;
- aucune nouvelle tentative d'exécution de l'opération refusée ne doit être effectuée automatiquement ;
- l'administrateur doit pouvoir réexaminer et confirmer l'opération à partir de l'état actualisé du projet.

Ce comportement s'applique à la modification et à la suppression d'un projet, à sa publication et à sa dépublication ainsi qu'aux opérations de gestion de ses ressources visuelles.

---

### 8.18 Échec de l'actualisation après une opération réussie

#### CP-018 — Impossible d'actualiser un projet après une opération réussie

Lorsqu'une opération administrative portant sur un projet réussit mais que la consultation nécessaire à l'actualisation de son état échoue :

- la réussite de l'opération initiale doit être confirmée à l'administrateur ;
- l'administrateur doit être informé de l'échec de l'actualisation ;
- les éventuelles informations saisies localement et non enregistrées doivent être conservées lorsque cela est possible ;
- les opérations nécessitant un état actualisé du projet doivent être suspendues jusqu'à la réussite de son actualisation ;
- l'administrateur doit pouvoir renouveler la consultation du projet ;
- l'opération initiale ne doit pas être réexécutée automatiquement.

Ce comportement s'applique aux opérations administratives réussies nécessitant une nouvelle consultation d'un projet encore existant.

---

### 8.19 Résultat incertain d'une opération administrative

#### CP-019 — Impossible de déterminer le résultat d'une opération administrative

Lorsque l'application ne dispose pas des informations nécessaires pour déterminer si une opération administrative a réussi ou échoué :

- l'administrateur doit être informé du caractère incertain du résultat de l'opération ;
- l'opération ne doit être présentée ni comme réussie ni comme échouée ;
- les informations saisies localement doivent être conservées lorsque cela est possible ;
- l'administrateur doit pouvoir consulter l'état actualisé des données concernées ;
- aucune réexécution automatique susceptible de provoquer un doublon ou une modification non souhaitée ne doit être effectuée ;
- lorsque le résultat de l'opération initiale ne peut pas être établi, cette incertitude doit être signalée à l'administrateur avant toute nouvelle tentative.

---

### 8.20 Synthèse des cas particuliers

| ID | Situation | Comportement attendu |
|----|-----------|----------------------|
| CP-001 | Aucun résultat de recherche | Afficher un message et proposer une réinitialisation |
| CP-002 | Recherche vide | Afficher les projets correspondant aux éventuels filtres actifs |
| CP-003 | Projet inexistant | Informer le visiteur et proposer un retour vers les projets |
| CP-004 | Démonstration absente | Ne pas afficher l'action « Voir la démo » |
| CP-005 | Dépôt privé | Ne pas exposer le lien et indiquer éventuellement son caractère privé |
| CP-006 | Ressource externe indisponible | Ne pas bloquer le reste du portfolio |
| CP-007 | Thème non mémorisable | Maintenir le fonctionnement de la visite en cours |
| CP-008 | Client de messagerie indisponible | Ne pas bloquer la navigation |
| CP-009 | Contenu visuel facultatif absent | Adapter la présentation sans emplacement vide |
| CP-010 | Animation indisponible ou réduite | Maintenir l'accès au contenu et aux fonctionnalités |
| CP-011 | Informations d'authentification invalides | Refuser l'accès à l'administration et afficher une erreur |
| CP-012 | Accès non authentifié | Refuser l'accès et rediriger vers l'authentification |
| CP-013 | Données de projet invalides | Refuser l'enregistrement et signaler les erreurs |
| CP-014 | Échec d'enregistrement | Informer l'administrateur sans altérer les données existantes |
| CP-015 | Projet à modifier introuvable | Refuser la modification et informer l'administrateur |
| CP-016 | Projet à supprimer introuvable | Ne pas effectuer de suppression supplémentaire et actualiser la liste |
| CP-017 | Projet modifié depuis sa consultation | Refuser l'opération, préserver les saisies et permettre un réexamen de l'état actualisé |
| CP-018 | Échec de l'actualisation après une opération réussie | Confirmer la réussite de l'opération et permettre une nouvelle consultation avant de poursuivre |
| CP-019 | Résultat incertain d'une opération administrative | Signaler l'incertitude, permettre la vérification des données et prévenir les réexécutions non maîtrisées |

---

## 9. Traçabilité

Cette section assure la traçabilité entre les besoins identifiés lors de l'analyse, les exigences fonctionnelles définies dans le cahier des charges, les User Stories, les spécifications fonctionnelles et les règles métier définies dans le présent document.

Les cas de test seront associés aux fonctionnalités lors de la rédaction de la documentation de test.

### 9.1 Traçabilité des besoins utilisateurs

Cette matrice établit la correspondance entre les besoins utilisateurs identifiés lors de l'analyse, les exigences fonctionnelles définies dans le cahier des charges, les User Stories, les spécifications fonctionnelles, les règles métier et les futurs cas de test.

| Besoin | Exigence | User Story | Spécification fonctionnelle | Règle métier | Test |
|--------|----------|------------|------------------------------|---------------|------|
| BU-001 | EF-001, EF-002, EF-003 | US-001 | SF-001 | RM-014, RM-015 | À définir |
| BU-002 | EF-004, EF-005, EF-006, EF-007, EF-010, EF-021 | US-002, US-003, US-004, US-008, US-009, US-010 | SF-001, SF-002, SF-003, SF-006, SF-007 | RM-001 à RM-006, RM-015 | À définir |
| BU-003 | EF-003, EF-006 | US-001, US-003, US-004 | SF-001, SF-002, SF-003 | RM-001, RM-002, RM-007 | À définir |
| BU-004 | EF-010 | US-004 | SF-003 | RM-001, RM-003 | À définir |
| BU-005 | EF-009 | US-012 | SF-009 | RM-011 | À définir |
| BU-006 | EF-001, EF-004, EF-011, EF-012, EF-013 | US-001, US-002, US-003, US-005, US-006, US-007, US-013, US-014, US-015 | SF-001, SF-002, SF-004, SF-005, SF-010, SF-011, SF-012 | RM-008, RM-009, RM-010, RM-012, RM-013, RM-015, RM-016 | À définir |
| BU-007 | EF-014 à EF-020 | US-016 à US-021 | SF-014 à SF-020 | RM-017 à RM-023 | À définir |

### 9.2 Traçabilité des User Stories

| User Story | Spécification | Règle(s) métier associée(s) | Cas particulier |
|------------|---------------|-----------------------------|-----------------|
| US-001 | SF-001 | RM-014 | — |
| US-002 | SF-001 | RM-015 | — |
| US-003 | SF-002 | RM-001, RM-002, RM-003 | — |
| US-004 | SF-003 | RM-001, RM-002, RM-003 | CP-003, CP-009 |
| US-005 | SF-004 | RM-007, RM-008, RM-009, RM-010 | CP-001, CP-002 |
| US-006 | SF-005 | RM-002, RM-008, RM-009, RM-010 | CP-001 |
| US-007 | SF-004, SF-005 | RM-009, RM-010 | CP-001, CP-002 |
| US-008 | SF-006 | RM-004 | CP-004, CP-006 |
| US-009 | SF-007 | RM-005 | CP-006 |
| US-010 | SF-007 | RM-005, RM-006 | CP-005 |
| US-011 | SF-008 | — | CP-006 |
| US-012 | SF-009 | RM-011 | CP-008 |
| US-013 | SF-010 | RM-012 | — |
| US-014 | SF-011 | RM-013 | CP-007 |
| US-015 | SF-012 | RM-016 | — |
| US-016 | SF-014, SF-015 | RM-017 | CP-011, CP-012 |
| US-017 | SF-016 | RM-018, RM-019, RM-020 | CP-013, CP-014 |
| US-018 | SF-017 | RM-018, RM-019, RM-020, RM-021 | CP-013, CP-014, CP-015 |
| US-019 | SF-018 | RM-022 | CP-016 |
| US-020 | SF-015, SF-019 | RM-017 | CP-012 |
| US-021 | SF-020 | RM-023 | — |

### 9.3 Traçabilité des fonctionnalités

| Spécification | Fonctionnalité | User Story(s) |
|---------------|----------------|---------------|
| SF-001 | Présentation du profil et accès aux projets | US-001, US-002 |
| SF-002 | Liste des projets | US-003 |
| SF-003 | Présentation détaillée d'un projet | US-004 |
| SF-004 | Recherche textuelle de projets | US-005, US-007 |
| SF-005 | Filtrage par catégorie | US-006, US-007 |
| SF-006 | Accès à une démonstration | US-008 |
| SF-007 | Accès au dépôt d'un projet | US-009, US-010 |
| SF-008 | Accès aux profils professionnels | US-011 |
| SF-009 | Prise de contact | US-012 |
| SF-010 | Changement de thème | US-013 |
| SF-011 | Mémorisation du thème | US-014 |
| SF-012 | Consultation sur différents écrans | US-015 |
| SF-013 | Animations et transitions | — |
| SF-014 | Authentification de l'administrateur | US-016 |
| SF-015 | Accès à l'espace d'administration | US-016, US-020 |
| SF-016 | Ajout d'un projet | US-017 |
| SF-017 | Modification d'un projet | US-018 |
| SF-018 | Suppression d'un projet | US-019 |
| SF-019 | Consultation des projets administrables | US-020 |
| SF-020 | Déconnexion de l'administrateur | US-021 |

### 9.4 Évolution de la traçabilité

La matrice de traçabilité sera complétée au fur et à mesure de l'avancement du projet.

Les besoins utilisateurs sont rattachés aux exigences fonctionnelles du cahier des charges, aux User Stories, aux spécifications fonctionnelles et aux règles métier correspondantes.

Les futurs cas de test devront permettre de vérifier que les comportements définis dans les spécifications fonctionnelles sont correctement implémentés et que les exigences associées sont satisfaites.

Les identifiants utilisés dans la documentation devront être conservés afin de maintenir les relations entre :

**Besoin → Exigence → User Story → Spécification fonctionnelle → Règle métier → Cas de test**

---

## 10. Documents liés

Les documents suivants participent à la définition et à la réalisation du projet :

- [Glossaire](00-glossaire.md)
- [Vision du projet](01-vision-projet.md)
- [Analyse des besoins](01a-analyse-des-besoins.md)
- [Cahier des charges](02-cahier-des-charges.md)
- [Spécifications techniques](04-specifications-techniques.md)
- [Architecture](05-architecture.md)
- [Sécurité](06-securite.md)
- [Tests](07-tests.md)

---

**Document précédent :**  
➡️ [Cahier des charges](02-cahier-des-charges.md)

**Document suivant :**  
➡️ [Spécifications techniques](04-specifications-techniques.md)
