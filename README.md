# Puissance 4 en Java

> Le jeu du Puissance 4 pour deux joueurs, en console, développé en Java avec une architecture orientée objet, une sauvegarde de partie et 74 tests unitaires JUnit.

## Table des matières

- [1. Aperçu](#1-aperçu)
- [2. Contexte](#2-contexte)
- [3. Fonctionnalités](#3-fonctionnalités)
  - [3.1 Commandes en jeu](#31-commandes-en-jeu)
- [4. Architecture](#4-architecture)
- [5. Tests](#5-tests)
- [6. Technologies](#6-technologies)
- [7. Lancer le jeu](#7-lancer-le-jeu)
- [8. Ce que j'ai appris](#8-ce-que-jai-appris)
- [9. Améliorations possibles](#9-améliorations-possibles)

## 1. Aperçu

```
Grille(6x7) :
   0 1 2 3 4 5 6
0  . . . . . . .
1  . . . . . . .
2  . . . . . . .
3  . . . . . . .
4  . . . R R R .
5  . . . J J J J

Victoire de : JAUNE
Fin de la partie.
```

## 2. Contexte

[Projet réalisé dans le cadre du cours de … à … / projet personnel], [seul·e / en équipe].
L'objectif était de concevoir un jeu complet en programmation orientée objet, en séparant clairement les règles du jeu de l'affichage, et de valider le tout par des tests unitaires.

## 3. Fonctionnalités

- Grille de 6 lignes × 7 colonnes (dimensions centralisées dans `Config`)
- Deux joueurs, **Jaune** et **Rouge**, le premier joueur étant tiré au sort
- Le jeton tombe dans la case libre la plus basse de la colonne choisie
- Détection de la victoire après chaque coup : 4 jetons alignés à l'**horizontale**, à la **verticale** ou sur l'une des **deux diagonales**
- Détection du **match nul** quand la grille est pleine
- **Abandon** possible à tout moment (l'adversaire gagne)
- **Sauvegarde et chargement** d'une partie en cours (sérialisation Java)
- Gestion des erreurs : colonne pleine, colonne inexistante, saisie invalide

### 3.1 Commandes en jeu

| Saisie | Action |
|---|---|
| `0` à `6` | Jouer dans la colonne correspondante |
| `A` | Abandonner la partie |
| `S` | Sauvegarder la partie et quitter |

Au lancement, le jeu propose de reprendre la dernière partie sauvegardée.

## 4. Architecture

Le code sépare la **logique métier** (`business`) de l'**affichage** (`view`) : les règles du jeu ne dépendent pas de la console, ce qui permettrait d'ajouter une interface graphique sans les modifier.

```
src/
├── main/java/
│   ├── business/
│   │   ├── Puissance4.java            # Façade du jeu : jouer, abandonner, sauvegarder, charger
│   │   ├── Partie.java                # État de la partie : grille, joueurs, tour, gagnant
│   │   ├── Grille.java                # Insertion des jetons et détection des alignements
│   │   ├── Joueur.java                # Joueur identifié par sa couleur (immuable)
│   │   ├── Jeton.java                 # Jeton coloré (immuable)
│   │   ├── Position.java              # Coordonnées (ligne, colonne) (immuable)
│   │   ├── Couleur.java               # Énumération JAUNE / ROUGE
│   │   ├── Config.java                # Dimensions de la grille
│   │   └── Puissance4Exception.java   # Exception métier (ex. colonne pleine)
│   └── view/
│       └── MainView.java              # Interface console et boucle de jeu
└── test/java/TestUnitaire/
    ├── GrilleTest.java                # 64 tests sur la grille et les alignements
    └── Puissance4Test.java            # 10 tests sur le déroulement d'une partie
```

**Détection de la victoire :** après chaque coup, seule la position du dernier jeton est analysée. Le programme compte les jetons de même couleur de part et d'autre de cette position dans les quatre directions. Il n'a donc jamais besoin de parcourir toute la grille.

## 5. Tests

74 tests unitaires avec **JUnit 5** couvrent l'insertion des jetons, les quatre types d'alignement, les bords de la grille, le match nul, l'abandon, l'alternance des joueurs et les cas d'erreur.

```bash
mvn test
```

## 6. Technologies

- **Java 25**
- **Maven** (gestion du projet et des dépendances)
- **JUnit 5** (tests unitaires)
- Sérialisation Java (`ObjectOutputStream` / `ObjectInputStream`) pour la sauvegarde

## 7. Lancer le jeu

**Prérequis :** Java 25 et Maven.

```bash
git clone https://github.com/arazfyn/Puissance4.git
cd Puissance4
mvn compile
java -cp target/classes view.MainView
```

Avec IntelliJ IDEA, ouvre le projet puis lance la classe `view.MainView`.

## 8. Ce que j'ai appris

- Concevoir un programme en classes aux responsabilités claires et séparer le métier de l'affichage
- Écrire un algorithme de détection d'alignement efficace dans quatre directions
- Utiliser des objets immuables (`Jeton`, `Position`, `Joueur`) pour éviter les modifications accidentelles
- Gérer les erreurs avec des exceptions métier et valider les saisies de l'utilisateur
- Écrire des tests unitaires avec JUnit pour vérifier les règles du jeu, y compris les cas limites
- Sauvegarder et restaurer l'état d'un programme grâce à la sérialisation

## 9. Améliorations possibles

- Interface graphique avec JavaFX
- Mode un joueur contre l'ordinateur (algorithme minimax)
- Choix du nom des joueurs et tableau des scores
