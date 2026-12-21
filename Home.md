# Cahier des charges — Gestion du tournoi de tennis de table du TTC Les Raquettes du Bois
Informations sur le document
### Titre : Cahier des charges — Gestion du tournoi de tennis de table du TTC Les Raquettes du Bois
### Auteurs : Groupe 2TL2-5
### Date de validation par le client : en attente de validation par Marc Delvaux
|Version | Date | Modification|
|--------|------|-------------|
|1.0 | 29/10/2026 | Première version suite à l’entretien avec le client|
|2.0 | [à compléter] | Refonte de la liste des fonctionnalités (F-01 à F-15) et des tableaux d’opérations sur les données|
|3.0 | 07/12/2026 | Refonte complète : contexte, acteurs, règles métier (ajout de RM-07 à RM-10), données (ajout de D-04 à D-06), fonctionnalités (ajout de F-16 à F-19) avec exigences et critères d’acceptation, exigences non fonctionnelles, contraintes, budget, planning, validation, maintenance, questions ouvertes, glossaire. Les identifiants des versions précédentes (RM-01 à RM-06, D-01 à D-03, F-01 à F-15) sont conservés.|
# Déclaration d’usage de l’IA: 
Autres usages de l’IA sur les versions 1.0 et 2.0 : [à compléter par le groupe]
Vérification par l’équipe : [à compléter par le groupe : relecture effectuée, corrections apportées]
Apport et coût de cet usage (analyse réflexive) : [à compléter par le groupe]
Conventions d’identification
Chaque élément du cahier des charges reçoit un identifiant unique. Ces identifiants permettent d’y faire référence partout : dans le document lui-même, dans les diagrammes UML, les tests, les issues GitHub et lors de la recette. Un identifiant, une fois attribué, n’est jamais modifié ni réutilisé : les nouveaux éléments reçoivent le numéro suivant.

# 1. Contexte
## 1.1. Présentation du client / de l’entreprise
* Le TTC Les Raquettes du Bois est un club de tennis de table situé à Ottignies. Il compte une soixantaine de membres. Son comité est composé de trois personnes : Marc Delvaux, président bénévole, et deux membres du comité, Jacques et René.

* Le club organise l’Open de la Saint-Nicolas, un tournoi qui réunit, au début du mois de décembre, une centaine de joueurs venus de toute la province. Le tournoi se déroule sur une journée complète : les joueurs, répartis sur quatre tableaux (voir Q-01), disputent des poules le matin, puis un tableau final à élimination directe l’après-midi.

* L’organisation (inscriptions, poules, feuilles de match) est assurée par Marc Delvaux. Le jour du tournoi, Jacques et René tiennent la table de marque.

* Pour le club, deux enjeux dominent cette journée : la fiabilité des classements et des scores, et le respect du créneau de salle (de 9 h à 20 h).

## 1.2. Présentation du projet
Situation actuelle. Marc Delvaux prépare le tournoi avec des fichiers Excel conçus en interne (macros comprises) : inscriptions, tirage des poules et préparation des feuilles de match. Le jour J, deux membres du comité tiennent la table de marque : ils encodent les scores en direct et gèrent les joueurs sur place. Cette organisation pose trois problèmes :

La fiabilité ; le fichier Excel plante parfois et commet des erreurs dans le calcul des classements de poule, en particulier dans les cas de départage. Avec une centaine de joueurs, la moindre erreur de classement ou de score fausse toute la journée et entraîne des contestations. Marc Delvaux passe aujourd’hui la nuit précédant le tournoi à tout vérifier.
Le temps et la capacité d’accueil. La salle n’est mise à disposition que de 9 h à 20 h. Le club dispose, par convention avec la salle, de 12 tables, et le tournoi ne comporte que des matchs en simple, avec un arbitre par table : au plus 12 matchs (24 joueurs) se jouent donc en même temps. Tous les matchs doivent tenir dans ce créneau, ce qui impose une rotation continue des tables.
La transmission des résultats. Après le tournoi, Marc Delvaux recopie à la main les résultats pour la fédération provinciale (pour chaque match, les numéros de licence des deux joueurs et le score) : une corvée de plusieurs heures.
Parties prenantes.

Partie prenante	Rôle
Marc Delvaux (président du club, coordonnateur du tournoi)	Client principal et commanditaire de la solution. Responsable de la préparation globale : inscriptions, constitution des poules, feuilles de match. Valide le cahier des charges et la recette.
Jacques et René (membres du comité, bénévoles à la table de marque)	Encodent les scores en direct le jour J et gèrent les appels des joueurs sur place. Utilisateurs de l’application.
Le Groupe 2TL2-5 (équipe informatique)	Prestataire. Réalise l’application.
Les participants	Environ 100 joueurs qui s’affrontent lors du tournoi et qui consultent l’affichage des résultats et des classements.
Les arbitres	Un arbitre par table. Leur rôle éventuel vis-à-vis de l’outil est à préciser (Q-14).
La fédération provinciale	Récupère les résultats officiels des matchs (numéros de licence des deux joueurs et score) pour la mise à jour des classements fédéraux individuels.
Grandes lignes du projet. Une application qui accompagne l’organisateur de l’inscription des joueurs à la transmission des résultats à la fédération : inscriptions, poules, feuilles de match, saisie des scores, classements, tableau final, affichage des résultats dans la salle et export des résultats.

## 1.3. Objectifs du projet
Fiabiliser les classements. L’outil calcule sans erreur les classements de poule, départages compris. Critère : sur les cas réels fournis par le client, 100 % des classements calculés sont conformes au règlement (recette, section 7).
Supprimer la vérification manuelle de la veille. L’organisateur n’a plus à contrôler à la main les poules et les classements. Critère : confirmé par le client lors du tournoi test (J5).
Couvrir la préparation et le suivi du tournoi. Inscriptions, poules, feuilles de match imprimées, encodage des scores et tableau final à élimination directe sont gérés par l’outil. Critère : toutes les fonctionnalités indispensables (section 3.1) sont validées en recette.
Faire tenir tous les matchs dans le créneau de 9 h à 20 h. L’outil permet de suivre l’occupation des 12 tables (F-07). Critère : vérifié lors du tournoi test (J5).
Supprimer la recopie manuelle des résultats pour la fédération. L’outil génère le document destiné à la fédération (F-14). Critère : pour chaque match terminé, le document contient les numéros de licence des deux joueurs et le score, conformément au modèle fourni par le client.
Plus-value attendue. Élimination des erreurs de classement et des contestations le jour du tournoi ; gain de temps pour l’organisateur, qui n’a plus à effectuer les vérifications de la veille ; suppression de la recopie manuelle des résultats destinés à la fédération provinciale (plusieurs heures économisées après l’événement).

Risques en cas de non-réalisation, alternatives. Les dysfonctionnements du fichier Excel actuel persistent et le risque d’erreur de classement le jour du tournoi demeure ; la vérification manuelle de la nuit précédente se poursuit. Le client a cherché des logiciels de gestion de tournoi : il en existe de génériques, mais aucun ne correspond exactement à son règlement, notamment pour les cas de départage en poule. L’alternative consiste donc à poursuivre avec Excel et ses macros, au détriment de la fiabilité de l’événement.

# 2. Description générale
## 2.1. Vue d’ensemble du produit et de son environnement
Environnement cible. L’application est utilisée le jour du tournoi par les membres du comité, à la table de marque, sur un ordinateur : le client ne souhaite ni tablette ni téléphone. Le matériel disponible est à confirmer (Q-18).
Fonctionnement hors ligne. L’application fonctionne sur l’ordinateur de la table de marque, sans connexion Internet, afin de garantir la fiabilité et de s’affranchir des aléas de réseau dans la salle.
Systèmes existants et interfaces :
Fichiers Excel du club (entrée). La liste des inscrits est fournie en amont sous forme de fichier Excel ou CSV et importée dans l’application (F-01). L’application remplace le fichier Excel actuel de gestion du tournoi.
Fédération provinciale (sortie). Les résultats lui sont transmis à la fin du tournoi (F-14). Le format exact est à préciser (Q-12).
Équipements de la salle. Un moniteur, un écran de télévision ou un vidéoprojecteur sert à l’affichage des résultats (F-13) et une imprimante à l’édition des feuilles de match (F-16). Leur disponibilité est à confirmer (Q-18).

## 2.2. Profils utilisateurs (acteurs)
Président (Marc Delvaux)

Qui il est : président bénévole du club et coordonnateur du tournoi. Il prépare les inscriptions, les poules et les feuilles de match. Il valide le cahier des charges et la recette.
Attentes : un outil fiable qui gère le tournoi de l’inscription aux résultats, qui applique le règlement tel qu’il est écrit, et qui met fin aux vérifications de la nuit précédant le tournoi.
Familiarité avec l’informatique : utilise Excel (fichier et macros) pour préparer le tournoi, sans être informaticien.
Contraintes particulières : seul à pouvoir changer un joueur de poule ou modifier le tableau final (RM-09). Il souhaite tester chaque version « sur des cas réels » et vérifier chaque détail avant de valider.
Bénévole de la table de marque (Jacques et René)

Qui ils sont : les deux membres du comité qui tiennent la table de marque le jour du tournoi. Ils encodent et corrigent les scores et vérifient les paiements (RM-09).
Attentes : rapidité d’exécution, calcul automatique sans erreur des classements, gestion fluide des scores et des tableaux.
Familiarité avec l’informatique : non-informaticiens, familiarité bureautique classique.
Contraintes particulières : forte intensité le jour J ; besoin d’une interface claire et tolérante aux erreurs.
Organisateur : terme générique du cahier des charges désignant un membre de la table de marque (président ou bénévole) lorsqu’aucune restriction de droits ne s’applique (RM-09).

Système : acteur automatique, qui effectue des traitements sans intervention d’un utilisateur (enregistrement du journal, purge des données).

Participants (lecture seule) : environ 100 joueurs. Ils consultent l’affichage des résultats dans la salle (F-13) mais n’ont aucun accès direct à l’application.

Fédération provinciale : destinataire du document de résultats (F-14). Elle n’utilise pas l’application.

## 2.3. Périmètre
Inclus
    La gestion des inscriptions des joueurs :encodage manuel.
    La génération des poules (4 joueurs).
    Le calcul automatique des classements de poule (règles de départage).
    La génération automatique du tableau final à élimination directe.
    L’affichage public des poules, des matchs et des résultats sur un écran local, sans dépendance à Internet.

Exclus
    L’accès direct à l’application par les joueurs ou les spectateurs (usage strictement interne à la table de marque).
    La gestion de la buvette et de la logistique matérielle (par exemple le nombre de barrières ou de tables).
    La conservation des données d’un tournoi à l’autre (historique des éditions).
    Les exclusions seront validées avec le client lors de la validation du cahier des charges.

## 2.4. Règles métier
* RM-01 (Format*  et constitution des poules). Les joueurs sont répartis en poules de 4 joueurs. La constitution des poules est aléatoire.

* RM-02 (Format des matchs). Le gagnant est designé par l'utilisateur

* RM-03 (Classement en poule). Le classement dans une poule s’établit aléatoirement.

* RM-04 (Qualification pour le tableau final). Seuls les deux premiers de chaque poule sont qualifiés pour accéder au tableau à élimination directe.

* RM-05 (Départage en poule). En cas d’égalité de victoires entre plusieurs joueurs d’une même poule, le départage s’effectue aléatoirement pour l'instant

* RM-06 (Droit d’inscription). Le droit d’inscription est de 8 € par tableau, payé sur place.

* RM-07 (Droits au sein du comité). Seul le président peut changer un joueur de poule ou modifier le tableau final. Les deux bénévoles encodent et corrigent les scores et vérifient les paiements.

## 2.5. Données
* D-01 — Joueur
> Contenu : nom, prénom, club d’origine, numéro de licence (indispensable pour l’export fédéral), classement officiel (si applicable : voir Q-10). Le rattachement du joueur à un ou plusieurs tableaux dépend de Q-01.
> Volume : environ 100 joueurs par édition.
> Origine : saisie manuelle sur place.
> Conservation et confidentialité : données strictement locales, pertes à la fermeture de l'application.
> Opération	Acteur	Fonctionnalité
> Créer / importer	Organisateur	F-01, F-02
> Consulter	Organisateur	F-03, F-05, F-14, F-16
> Consulter (nom uniquement, lecture seule)	Participants	F-13
> Pointer (présence et paiement)	Organisateur	F-04

* D-02 — Poule
Contenu : numéro de poule, l> iste des joueurs rattachés (D-01), liste des matchs de la poule (D-03), classement actualisé selon les règles de victoires (RM-03) et de départage (RM-04).
> Volume : environ 25 à 30 poules par tournoi (hypothèse à vérifier : Q-01).
> Origine : constituée par l’application à partir des joueurs encodés, selon RM-01 ; le classement est calculé par le système.
> Conservation et confidentialité : durée à définir (Q-17). Les poules sont affichées publiquement (F-13).
> Opération	Acteur	Fonctionnalité
> Générer	Organisateur	F-05
> Calculer le classement	Organisateur (calcul automatique)	F-11
> Consulter	Organisateur	F-11, F-12
> Consulter (lecture seule)	Participants	F-13
* D-03 — Match
Contenu : identifiant, phase > (poule, puis les tours du tableau final : par exemple 16es de finale, 8es, quarts, demi-finales, finale — voir Q-08), joueur 1 (D-01), joueur 2 (D-01), table attribuée, score détaillé par set, vainqueur (D-01), état (à venir, en cours, terminé), mention éventuelle d’un abandon ou d’un forfait (F-10).
> Volume : environ 250 à 350 matchs au total sur la journée (hypothèse à vérifier : Q-01).
> Origine : généré par l’application lors de la création des poules et du tableau final.
> Conservation et confidentialité : durée à définir (Q-17). Les matchs et résultats sont affichés publiquement (F-13).
> Opération	Acteur	Fonctionnalité
> Générer	Organisateur	F-05 (matchs de poule), F-12 (matchs du tableau final)
> Affecter une table	Organisateur	F-07
> Encoder un score	Organisateur	F-08
> Corriger un score	Organisateur	F-09
> Déclarer un abandon ou un forfait	Organisateur	F-10
> Consulter	Organisateur	F-07, F-11, F-14, F-16
> Consulter (lecture seule)	Participants	F-13
* D-04 — Tableau final
Contenu : les joueurs qualifié> s (D-01) avec leur poule d’origine, leur rang et leur statut de tête de série (RM-05, RM-06), la position de chaque joueur dans l’arbre, et les matchs du tableau (D-03).
> Volume : un tableau final à élimination directe par tableau ou un seul pour le tournoi (à préciser : Q-01).
> Origine : généré à partir des classements de poule (F-12).
> Conservation et confidentialité : durée à définir (Q-17). Le tableau final est affiché publiquement (F-13).
> Opération	Acteur	Fonctionnalité
> Générer	Organisateur	F-12
> Modifier	Président	F-17
> Consulter	Organisateur	F-07, F-14, F-16
> Consulter (lecture seule)	Participants	F-13
* D-06 — Utilisateur
Contenu : nom, rôle (président ou bénévole), moyen d’identification (à définir : > Q-15).
> Volume : 3 utilisateurs (le président et les deux bénévoles).
> Origine : à définir (Q-15).
> Conservation et confidentialité : le moyen d’identification est confidentiel ; durée de conservation à définir (Q-17).
> Opération	Acteur	Fonctionnalité
> Consulter (pour identifier l’utilisateur)	Système	F-19
> Créer / modifier un utilisateur	— (à préciser : Q-15)


# 4\. Contraintes

* **Règlement :** le règlement du club fait foi. Les règles non précisées seront confirmées avec le client et ajoutées en annexe.
* **Fédération :** l’export des résultats n’est pas inclus dans cette version simplifiée.
* **Données personnelles :** les données des joueurs sont accessibles uniquement au comité. L’écran public et la purge automatique ne sont pas prévus.
* **Matériel :** utilisation sur un ordinateur à la table de marque, sans dépendance à Internet.
* **Organisation :** tournoi sur une journée, avec jusqu’à 12 tables et des matchs en simple.
* **Fiabilité :** les données encodées doivent être conservées pendant toute la journée.
* **Technologies :** Python et une interface texte (TUI), conformément aux consignes du cours.
* **Échéance :** l’application doit être prête et testée avant le tournoi. La date exacte reste à confirmer.

# 5\. Budget

&#x09;///////

# 6\. Livrables et planning

## 6.1. Livrables

* \[ ] **L-01 — Application :** application Python fonctionnelle, prête à être utilisée.
* \[ ] **L-02 — Code source :** code et instructions de lancement.
* \[ ] **L-03 — Guide utilisateur :** explication courte des opérations principales.
* \[ ] **L-04 — Tests :** scénarios de test et résultats attendus.

## 6.2. Planning

|Étape|Travail attendu|
|-|-|
|1. Analyse|Confirmer les règles nécessaires au fonctionnement des poules et du classement.|
|2. Développement|Réaliser la gestion des joueurs, les poules et les classements|
|3. Finalisation|Générer le tableau final et corriger les problèmes.|
|4. Validation|Tester les fonctions principales avec le client.|

## 6.3. Retours du client

Le client vérifie principalement :

* l'encodage des joueurs ;
* la création des poules ;
* l’encodage des scores ;
* le calcul des classements ;
* la génération du tableau final.

# 7\. Validation du projet

Le projet est validé par Marc Delvaux. La validation porte sur les points suivants :

* les joueurs et leurs inscriptions peuvent être enregistrés ;
* les poules sont créées selon les règles confirmées ;
* les scores peuvent être encodés et corrigés ;
* les classements sont calculés correctement ;
* le tableau final est généré à partir des joueurs qualifiés ;
* les données restent disponibles pendant l’utilisation.

Le projet est accepté lorsque les fonctions indispensables sont opérationnelles et qu’aucune anomalie bloquante ou majeure ne subsiste.

# 8\. Maintenance

L’équipe corrige les anomalies liées aux fonctionnalités prévues dans ce cahier des charges jusqu’à la défense du projet en janvier.

Les demandes de nouvelles fonctionnalités ne sont pas comprises dans cette maintenance. Leur ajout pourra être envisagé séparément.

# 9\. Questions à confirmer

Les points suivants doivent être clarifiés avec le client pour éviter d’inventer des règles :

|ID|Question|
|-|-|
|Q-01|Que représentent les différents tableaux et un joueur peut-il s’inscrire à plusieurs tableaux ?|
|Q-02|Quelle est la date exacte du tournoi ?|
|Q-03|Quelles règles appliquer en cas d’abandon, de forfait ou d’absence ?|
|Q-04|Comment répartir les joueurs selon le serpentin, notamment sans classement officiel ?|
|Q-05|Que faire lorsque le nombre de joueurs ne permet pas de former uniquement des poules de 3 ou 4 ?|
|Q-06|Quels critères appliquer pour départager les joueurs à égalité ?|
|Q-07|Quel est le format exact d’un match et d’un set ?|
|Q-08|Combien de joueurs sont qualifiés et comment gérer les exemptions du tableau final ?|

Les questions concernant les fonctions reportées (export fédération, affichage public et feuilles de match) ne sont pas prioritaires pour cette version.

# 10\. Glossaire

|Terme|Définition|
|-|-|
|**Abandon**|Arrêt d’un match par un joueur avant sa fin.|
|**Forfait**|Joueur qui ne se présente pas à un match.|
|**Classement officiel**|Classement attribué au joueur par la fédération.|
|**Poule**|Groupe de joueurs qui s’affrontent avant le tableau final.|
|**Serpentin**|Méthode de répartition des joueurs dans les poules selon leur classement.|
|**Départage**|Méthode permettant de classer des joueurs à égalité.|
|**Tableau final**|Phase à élimination directe entre les joueurs qualifiés.|
|**Tête de série**|Joueur placé dans le tableau final pour éviter une rencontre trop précoce entre favoris.|
|**TUI**|Interface utilisateur en mode texte.|
|**RGPD**|Règlement général sur la protection des données personnelles.|

\---

## Annexe — Clarifications du règlement

|Date|Règle concernée|Décision du client|
|-|-|-|
|À compléter|À compléter|À compléter|