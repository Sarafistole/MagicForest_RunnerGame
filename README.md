# Magic Forest — Runner Game

**Prototype de jeu de type Endless Runner 2D développé avec Unity et C#.**

Magic Forest est un projet personnel d'apprentissage inspiré du Chrome Dino Runner, transposé dans un univers fantastique en pixel art.

L'objectif principal est d'explorer le développement de jeux vidéo, la programmation orientée objet et les systèmes interactifs à travers l'implémentation progressive de différentes mécaniques de jeu.

**Statut :** Prototype expérimental — Projet d'apprentissage.

---

## 1. Objectifs du projet

Ce projet a été initié afin de mettre en pratique mes connaissances en C# tout en découvrant le moteur de jeu Unity.

Mes principaux objectifs pédagogiques sont :

- Appliquer les principes de la programmation orientée objet à un projet concret.
- Comprendre l'architecture par composants de Unity.
- Gérer les états du jeu et les interactions entre les différents composants.
- Implémenter les déplacements du personnage et la détection des collisions.
- Manipuler les animations, les sprites et les interfaces utilisateur.
- Comprendre les boucles de jeu, la gestion du temps et la persistance des données.
- Expérimenter différentes approches de programmation et d'organisation du code.

Le projet n'a pas pour objectif immédiat de devenir un jeu commercial abouti. Il constitue avant tout un espace d'expérimentation permettant de comprendre les fondements techniques du développement d'applications interactives.

---

## 2. Principe du jeu

Magic Forest reprend le principe de l'Endless Runner : le joueur contrôle un personnage évoluant dans un environnement à défilement continu.

L'objectif est de survivre le plus longtemps possible, d'éviter les ennemis et d'améliorer son meilleur score.

### Mécaniques implémentées

- Saut du personnage avec hauteur et durée paramétrables.
- Animations du personnage : repos, course et saut.
- Défilement continu des éléments du décor.
- Recyclage des éléments sortant du champ de la caméra.
- Espacement aléatoire des éléments recyclés.
- Détection des collisions avec les ennemis.
- Système de trois points de vie.
- Période temporaire d'invulnérabilité après un impact.
- Progression du score pendant la partie.
- Sauvegarde locale du meilleur score.
- Menu principal et écran de fin de partie.
- Interface d'affichage du score et des points de vie.

---

## 3. Stack technique

| Technologie | Utilisation |
|---|---|
| C# | Programmation des comportements et de la logique du jeu |
| Unity 6 — 6000.4.2f1 | Moteur de jeu et environnement de développement |
| Unity Input System | Gestion des entrées utilisateur |
| Universal Render Pipeline (URP) | Pipeline de rendu graphique |
| Unity 2D | Sprites, animations et collisions |
| TextMesh Pro | Affichage des textes et des scores |
| Unity UI | Menus et indicateurs de vie |
| PlayerPrefs | Persistance locale du meilleur score |
| Git / GitHub | Gestion de versions |

---

## 4. Architecture du projet

Le projet repose sur l'architecture par composants de Unity. Les différentes responsabilités sont réparties entre plusieurs scripts C# afin de séparer la logique du jeu, les comportements du personnage, la gestion de l'environnement et les interfaces utilisateur.

### Organisation des scripts

| Script | Responsabilité |
|---|---|
| `GameManager.cs` | Gestion des états du jeu, des points de vie, du score, des menus et du meilleur score |
| `PlayerController.cs` | Gestion des entrées, du saut et des animations du personnage |
| `PlayerCollider.cs` | Détection des collisions, application des dégâts et invulnérabilité temporaire |
| `BackgroundManager.cs` | Défilement, duplication et recyclage des éléments du décor |
| `PlayerHealthUI.cs` | Affichage des points de vie restants |
| `PlayerScoreUI.cs` | Affichage du score courant |
| `BestScoreText.cs` | Affichage du meilleur score |
| `PressStartText.cs` | Animation du texte invitant à démarrer la partie |

### 4.1. Gestion des états du jeu

Le `GameManager` centralise les principales informations relatives à la partie et coordonne les différents états du jeu :

- Menu principal.
- Partie en cours.
- Fin de partie.
- Retour au menu principal.

Les autres composants peuvent accéder aux informations partagées par l'intermédiaire d'une instance statique du `GameManager`.

Cette architecture constitue une première approche de la centralisation de la logique du jeu et de la communication entre composants.

### 4.2. Déplacement du personnage

Le système de saut repose sur une courbe mathématique plutôt que sur une simulation physique classique.

La hauteur du personnage est calculée à partir d'une fonction sinusoïdale appliquée à la progression normalisée du saut.

```csharp
float progress = jumpTimer / jumpDuration;

float height = Mathf.Sin(progress * Mathf.PI) * jumpHeight;
```

Cette approche permet de paramétrer indépendamment :

- La hauteur maximale du saut.
- La durée du saut.
- La trajectoire verticale du personnage.

Les états d'animation sont également actualisés en fonction du comportement du personnage.

### 4.3. Défilement et recyclage de l'environnement

Le système de défilement repose sur une collection d'éléments graphiques réutilisables.

Plutôt que d'instancier continuellement de nouveaux objets pendant la partie, les éléments existants sont déplacés horizontalement, puis repositionnés lorsqu'ils sortent du champ visible de la caméra.

Le système permet de configurer :

- La vitesse de défilement.
- Le nombre de copies des éléments.
- L'espacement minimal et maximal entre les éléments.
- La variation aléatoire des espacements.

Cette approche permet d'explorer les principes de réutilisation des objets, de gestion des collections et de génération continue d'un environnement.

### 4.4. Gestion des collisions et des points de vie

Les collisions avec les ennemis sont détectées à l'aide du système de déclencheurs 2D de Unity (`OnTriggerEnter2D`).

Le personnage dispose initialement de trois points de vie.

Lors d'une collision avec un ennemi, un système de temporisation empêche l'application successive de dégâts dans un intervalle trop court.

```csharp
if (Time.time - lastHitTime < invulnerabilityTime)
    return;
```

L'interface utilisateur représente les points de vie restants à l'aide d'indicateurs visuels sous forme de cœurs.

### 4.5. Gestion du score et persistance des données

Le score progresse pendant la partie en fonction du temps.

À la fin de la partie, le score obtenu est comparé au meilleur score enregistré.

Lorsqu'un nouveau record est atteint, celui-ci est sauvegardé localement à l'aide de `PlayerPrefs`.

```csharp
PlayerPrefs.SetInt("BestScore", bestScore);
PlayerPrefs.Save();
```

Ce mécanisme permet de conserver le meilleur score entre plusieurs sessions de jeu et constitue une première approche de la persistance des données dans Unity.

---

## 5. Organisation du dépôt

```text
MagicForest_RunnerGame/
├── Assets/
│   ├── Animation/
│   ├── Fonts/
│   ├── Ressources/
│   ├── Scenes/
│   ├── Scripts/
│   │   ├── BackgroundManager.cs
│   │   ├── BestScoreText.cs
│   │   ├── GameManager.cs
│   │   ├── PlayerCollider.cs
│   │   ├── PlayerController.cs
│   │   ├── PlayerHealthUI.cs
│   │   ├── PlayerScoreUI.cs
│   │   └── PressStartText.cs
│   └── prefabs/
├── Packages/
├── ProjectSettings/
└── README.md
```

| Dossier | Contenu |
|---|---|
| `Animation/` | Animations et contrôleurs d'animation |
| `Fonts/` | Ressources typographiques |
| `Ressources/` | Ressources graphiques importées |
| `Scenes/` | Scènes Unity |
| `Scripts/` | Scripts C# développés pour le projet |
| `prefabs/` | Objets Unity réutilisables |
| `Packages/` | Dépendances du projet |
| `ProjectSettings/` | Paramètres et configuration Unity |

---

## 6. Installation et lancement

### Prérequis

- Unity Hub
- Unity Editor — version 6000.4.2f1
- Git
- Un éditeur de code compatible avec C#, tel que Visual Studio ou VS Code

### Cloner le dépôt

```bash
git clone https://github.com/Sarafistole/MagicForest_RunnerGame.git
```

### Ouvrir le projet

1. Lancer Unity Hub.
2. Ajouter le projet depuis le dossier local précédemment cloné.
3. Ouvrir le projet avec la version correspondante de Unity Editor.
4. Attendre l'importation des ressources et l'installation des dépendances.

### Lancer le prototype

1. Ouvrir la scène `Assets/Scenes/SampleScene.unity`.
2. Activer le mode Play dans Unity.
3. Démarrer la partie depuis le menu principal.

Le prototype est actuellement destiné à être exploré et testé directement depuis l'éditeur Unity.

---

## 7. Compétences et notions abordées

### Programmation C# et POO

- Classes, méthodes et attributs.
- Encapsulation.
- Héritage à travers la classe `MonoBehaviour`.
- Séparation des responsabilités.
- Collections et listes d'objets.
- Références entre instances.
- Conditions et structures de contrôle.
- Gestion des états.
- Communication entre composants.

### Développement avec Unity

- Architecture par composants.
- Cycle de vie des scripts (`Awake`, `Start`, `Update`).
- Manipulation des `GameObject` et des `Transform`.
- Instanciation et réutilisation des objets.
- Paramétrage des composants depuis l'Inspector.
- Gestion des sprites et des animations.
- Gestion des entrées utilisateur.
- Détection des collisions.
- Interfaces utilisateur.
- Persistance locale des données.

### Algorithmique et logique applicative

- Calcul de trajectoire à l'aide d'une fonction mathématique.
- Gestion des temporisations.
- Génération d'espacements aléatoires.
- Parcours de collections.
- Recyclage des éléments de l'environnement.
- Comparaison et sauvegarde des scores.

Au-delà de l'implémentation des fonctionnalités, ce projet me permet également d'identifier les limites de mes premières approches et de réfléchir progressivement à des solutions plus robustes, structurées et maintenables.

---

## 8. Limites actuelles et perspectives d'évolution

Magic Forest reste un prototype d'apprentissage. Plusieurs aspects de son architecture et de ses mécaniques peuvent encore être améliorés.

### Améliorations techniques

- Restructurer la gestion des états du jeu à l'aide d'une énumération.
- Améliorer l'encapsulation des données et la communication entre composants.
- Sécuriser l'ordre d'initialisation des composants.
- Rendre la progression du score indépendante du framerate.
- Fiabiliser les transitions entre les états du jeu.
- Améliorer la réinitialisation du personnage et de l'environnement entre deux parties.
- Limiter les actualisations inutiles des interfaces utilisateur.
- Harmoniser les conventions de nommage C#.
- Mettre en place des tests structurés des mécaniques du jeu.

### Évolutions du gameplay

- Diversification des ennemis et des obstacles.
- Augmentation progressive de la difficulté.
- Introduction de nouvelles mécaniques de jeu.
- Amélioration des animations et des retours visuels.
- Intégration de nouvelles interactions.

### Audio interactif et accessibilité

Compte tenu de mon expérience professionnelle dans l'ingénierie audio, j'aimerais également explorer l'utilisation du son comme véritable composante du gameplay.

Les pistes envisagées comprennent :

- Création et intégration d'effets sonores.
- Retours audio associés aux actions du joueur.
- Indications sonores signalant la proximité d'un obstacle ou d'un ennemi.
- Spatialisation et différenciation des informations sonores.
- Exploration de mécaniques favorisant l'accessibilité du jeu.

L'objectif serait de ne pas limiter le son à un rôle esthétique, mais de l'utiliser également comme vecteur d'information et d'interaction avec le joueur.

Ces évolutions constituent des pistes d'expérimentation et non des fonctionnalités déjà implémentées.

---

## 9. Ressources graphiques et crédits

L'univers visuel de Magic Forest repose sur l'utilisation de ressources graphiques tierces en pixel art :

- Décors et arrière-plans.
- Personnages.
- Ennemis.
- Éléments d'interface.
- Polices de caractères.
- Éléments d'environnement.

Mon travail porte principalement sur la programmation des comportements, la composition de l'environnement, l'intégration technique des ressources et l'expérimentation des fonctionnalités de Unity.

Les ressources tierces restent la propriété de leurs auteurs respectifs et sont soumises à leurs conditions de licence d'origine.

Les fichiers de licence et de documentation disponibles sont conservés dans les dossiers des ressources correspondantes, notamment `Assets/Ressources/` et `Assets/Fonts/`.

---

## 10. À propos

Projet personnel développé par **Sarah Sanchez (Sarafistole)** dans le cadre de ma reconversion vers le développement logiciel.

- [Profil GitHub](https://github.com/Sarafistole)
- [LinkedIn](https://www.linkedin.com/in/sarahsanchez-dev/)
