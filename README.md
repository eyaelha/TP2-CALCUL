# Application Calculatrice à Double Orientation (Calculator)

**Auteur :** AYA ELHAFIANI
**Contexte :** Développement Android Natif - Travaux Pratiques
**Plateforme :** Android natif (Java)
**Système de build :** Gradle (version 8.10) avec Android Gradle Plugin (version 8.5.0)

---

## 1. Présentation du projet

Cette application Android native est une calculatrice qui s'adapte automatiquement à l'orientation de l'écran. En mode **Portrait**, elle propose une calculatrice Standard destinée aux opérations courantes. Dès que l'appareil est basculé en mode **Paysage**, l'application passe automatiquement à une calculatrice Scientifique offrant des fonctions avancées.

---

## 2. Fonctionnalités principales

### 2.1 Mode Portrait (calculatrice standard)

Conçu pour les calculs rapides du quotidien. Il comprend :
- les opérations de base : addition (+), soustraction (-), multiplication (x) et division (/) ;
- le changement de signe (+/-), qui inverse la valeur saisie ;
- le pourcentage (%), qui divise la valeur courante par 100 ;
- l'effacement (C), qui réinitialise la saisie.

### 2.2 Mode Paysage (calculatrice scientifique)

En pivotant l'appareil, l'utilisateur accède à un clavier étendu comprenant :
- toutes les opérations de base du mode Portrait ;
- les fonctions trigonométriques : sinus (sin), cosinus (cos), tangente (tan) ;
- la constante Pi (π) ;
- les fonctions logarithmiques et exponentielles : logarithme népérien (ln), logarithme base 10 (log), exponentielle (exp), racine carrée (√) ;
- la gestion des parenthèses pour construire des expressions imbriquées ;
- le rappel du dernier résultat (Ans), qui insère la valeur précédente dans l'expression en cours ;
- un analyseur d'expression (parser) capable d'évaluer des formules complètes comportant plusieurs opérateurs et fonctions.

---

## 3. Fonctionnement de l'application (workflow)

Le fonctionnement de l'application repose sur deux axes : la bascule automatique entre les deux orientations, et le traitement de la saisie utilisateur pour produire un résultat.

### 3.1 Bascule automatique entre Portrait et Paysage

Chaque activité (PortraitActivity et LandscapeActivity) surveille les changements de configuration de l'écran grâce à la méthode onConfigurationChanged. Lorsqu'un changement d'orientation est détecté :
- si l'orientation devient Paysage, l'application démarre LandscapeActivity et ferme l'activité courante ;
- si l'orientation devient Portrait, l'application démarre PortraitActivity et ferme l'activité courante.

Cette bascule est immédiate et transparente pour l'utilisateur : la rotation physique de l'appareil déclenche directement le changement d'interface.

### 3.2 Déroulement du calcul en mode Portrait

**Étape 1 - Saisie du premier opérande**
L'utilisateur appuie sur des chiffres. Chaque appui ajoute le chiffre correspondant à la saisie courante (currentInput), qui est affichée à l'écran.

**Étape 2 - Sélection de l'opérateur**
Lorsque l'utilisateur appuie sur un opérateur (+, -, x, /), la valeur saisie jusqu'ici est convertie en nombre et stockée comme premier opérande (operand1). L'opérateur choisi est mémorisé et la saisie est réinitialisée pour recevoir le second nombre.

**Étape 3 - Saisie du second opérande**
L'utilisateur saisit le second nombre de la même manière que le premier.

**Étape 4 - Calcul du résultat**
Un appui sur le bouton égal déclenche le calcul : le second opérande est extrait, puis l'opération correspondant à l'opérateur mémorisé est appliquée entre les deux opérandes. Le résultat est affiché à l'écran et devient la nouvelle saisie courante.

**Actions complémentaires** : le changement de signe inverse la valeur affichée, le pourcentage divise la valeur par 100, et le bouton d'effacement réinitialise entièrement l'état de la calculatrice (saisie, opérande et opérateur).

### 3.3 Déroulement du calcul en mode Paysage

**Étape 1 - Construction de l'expression**
Chaque appui sur un chiffre, une fonction, un opérateur ou une parenthèse ajoute le symbole correspondant à une expression textuelle (StringBuilder), affichée en temps réel à l'écran grâce à un mécanisme d'observation (ObservableValue). Ce mécanisme déclenche automatiquement la mise à jour de l'affichage à chaque modification de l'expression.

**Étape 2 - Gestion de la saisie**
Certaines touches ont un comportement particulier :
- un appui sur un opérateur remplace l'opérateur précédent si aucun nombre n'a été saisi entre les deux ;
- le bouton de suppression retire le dernier caractère de l'expression ;
- le bouton Ans insère directement le dernier résultat calculé dans l'expression en cours ;
- le bouton d'effacement général (AC) réinitialise complètement l'expression.

**Étape 3 - Évaluation de l'expression**
Un appui sur le bouton égal transmet l'expression complète à la classe utilitaire Calculator, qui l'analyse et calcule le résultat final. Si l'expression est invalide, un message d'erreur ("Error") est affiché à la place du résultat.

**Étape 4 - Analyse de l'expression (moteur de calcul)**
La classe Calculator lit l'expression caractère par caractère à l'aide de deux piles (une pour les nombres, une pour les opérateurs) et applique les règles de priorité des opérations. Les parenthèses ouvrent un sous-calcul indépendant, et les fonctions (sin, cos, tan, log, exp, sqrt, abs) sont détectées par leur nom puis appliquées à l'expression qu'elles contiennent.

---

## 4. Architecture du projet

Le projet est organisé en trois couches : les activités (interface et interaction), les classes utilitaires (logique de calcul) et les ressources (mise en page et style visuel).

### 4.1 Couche activités (sous `/app/src/main/java/com/example/calculator/`)

**PortraitActivity.java**
Gère l'interface et la logique du mode standard. Elle conserve l'état du calcul (saisie courante, premier opérande, opérateur choisi) et déclenche le changement d'activité lors d'une rotation vers le mode Paysage.

**LandscapeActivity.java**
Gère l'interface et la logique du mode scientifique. Elle construit l'expression saisie par l'utilisateur, gère les boutons spécifiques (fonctions, parenthèses, Ans, suppression) et délègue l'évaluation finale à la classe Calculator.

### 4.2 Couche utilitaire (sous `/app/src/main/java/com/example/calculator/utils/`)

**Calculator.java**
Moteur de calcul principal. Il contient la logique d'analyse et d'évaluation des expressions mathématiques, y compris la gestion des priorités d'opérateurs, des parenthèses et des fonctions scientifiques.

**CalculatorInterface.java**
Interface définissant le contrat que doit respecter un moteur de calcul (méthodes evaluate et applyFunction), afin de permettre une éventuelle autre implémentation du moteur.

**ObservableValue.java**
Classe utilitaire générique implémentant un mécanisme d'observation simple. Elle permet de déclencher automatiquement une action (mise à jour de l'affichage) chaque fois que la valeur qu'elle encapsule est modifiée.

### 4.3 Couche ressources (sous `/app/src/main/res/`)

**layout/activity_portrait.xml**
Disposition en grille verticale du clavier standard, optimisée pour un usage rapide en mode Portrait.

**layout/activity_landscape.xml**
Disposition en grille multi-colonnes du clavier scientifique, adaptée à l'espace horizontal disponible en mode Paysage.

**drawable/circle_orange.xml, circle_gray_dark.xml, circle_gray_light.xml**
Formes circulaires personnalisées utilisées comme arrière-plan des touches, chacune associée à une couleur définie dans colors.xml.

**values/colors.xml et values/themes.xml**
Définissent la palette de couleurs et le thème visuel global de l'application (voir section suivante).

---

## 5. Palette de couleurs

La palette de couleurs de l'application a été revue afin d'obtenir un rendu plus moderne et plus cohérent, tout en conservant les mêmes noms de ressources (aucune référence dans les fichiers de mise en page n'a donc dû être modifiée).

| Rôle de la couleur                         | Ressource     | Ancienne valeur | Nouvelle valeur |
|--------------------------------------------|---------------|------------------|------------------|
| Couleur principale du thème                | purple_500    | violet           | bleu (#0A5BFF)   |
| Variante foncée de la couleur principale   | purple_700    | violet foncé     | bleu foncé (#063C99) |
| Variante claire de la couleur principale   | purple_200    | violet clair     | bleu clair (#9DB8FF) |
| Couleur secondaire du thème                | teal_200      | turquoise        | vert menthe (#5FE3C0) |
| Variante foncée de la couleur secondaire   | teal_700      | turquoise foncé  | vert menthe foncé (#128F73) |
| Fond principal / texte sombre              | black         | noir pur         | noir adouci (#121212) |
| Touches opérateurs (+, -, x, /, =)         | orange        | orange           | bleu vif (#0A84FF) |
| Touches fonctions (C, +/-, %, parenthèses) | gray_light    | gris clair       | gris clair adouci (#D6D6DC) |
| Touches numériques (0 à 9)                 | gray_dark     | gris foncé       | gris anthracite (#2C2C2E) |

Cette nouvelle palette conserve la même logique de contraste que l'originale (touches numériques foncées, touches fonctions claires, touches opérateurs mises en évidence) mais remplace le duo orange/violet par un duo bleu/vert menthe, jugé plus sobre et plus professionnel pour une application de calcul.

---

