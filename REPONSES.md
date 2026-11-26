# Réponses aux Questions – TP 8 : Stratégies GitHub Actions

**Auteur :** Imadeddine Oukrati (imadeddine2005)  
**Dépôt GitHub :** [https://github.com/imadeddine2005/python-fastapi-app](https://github.com/imadeddine2005/python-fastapi-app)  
**Branche :** `feature/tp-strategies`  
**Date :** 26 Novembre 2026  

---

## 📷 Preuves d'Exécution & Captures d'Écran

### 1. Tous les jobs de la matrice (Partie 4 – Exécution finale avec succès)
Cette capture d'écran présente l'exécution du workflow matriciel avec les 6 combinaisons (`ubuntu-latest` 3.11, 3.12, 3.13, 3.14 et `windows-latest` 3.12, 3.13), toutes validées avec succès.

![Tous les jobs de la matrice](screenshots/capture_actions_matrix_jobs.png)

### 2. Historique complet des runs dans l'onglet Actions
Historique montrant les différents runs correspondant à chaque partie du TP (matrice de base, include/exclude, fail-fast true, fail-fast false, max-parallel).

![Historique des workflows](screenshots/capture_actions_workflow_runs.png)

### 3. Effet de `fail-fast: true` (Partie 3 – Échec contrôlé)
Mise en évidence de l'annulation automatique des jobs encore en cours dès la détection du premier échec sur Windows.

![Fail-fast true](screenshots/capture_actions_fail_fast_jobs.png)

---

## Question 1 (Partie 1 – La matrice de base)
> **Q1. Combien de jobs sont générés ? Donnez la liste des combinaisons.**

### Réponse :
Le nombre total de jobs générés correspond au **produit cartésien** des éléments déclarés dans les dimensions de la matrice :

$$\text{Nombre de jobs} = |\text{os}| \times |\text{python-version}| = 2 \times 3 = \mathbf{6\text{ jobs}}$$

### Liste des 6 combinaisons générées :
1. **`ubuntu-latest`** avec Python **`3.11`**
2. **`ubuntu-latest`** avec Python **`3.12`**
3. **`ubuntu-latest`** avec Python **`3.13`**
4. **`windows-latest`** avec Python **`3.11`**
5. **`windows-latest`** avec Python **`3.12`**
6. **`windows-latest`** avec Python **`3.13`**

Dans GitHub Actions, chaque combinaison est instanciée sous la forme d'un job distinct exécuté en parallèle sur l'infrastructure sélectionnée (`runs-on: ${{ matrix.os }}`) avec la version d'interpréteur correspondante injectée dynamiquement via `actions/setup-python@v5` (`python-version: ${{ matrix.python-version }}`). Les versions sont impérativement encadrées de guillemets pour éviter que `3.10` ne soit interprété numériquement comme `3.1`.

---

## Question 2 (Partie 2 – exclude et include)
> **Q2. Combien de jobs au total ? Rappel : exclude s'applique avant include.**

### Réponse :
Le nombre total de jobs générés après l'application combinée des directives `exclude` et `include` est de **6 jobs au total**.

### Détail du calcul et justification :
1. **Génération initiale (produit cartésien de base) :**  
   2 systèmes (`ubuntu-latest`, `windows-latest`) $\times$ 3 versions (`3.11`, `3.12`, `3.13`) = **6 combinaisons initiales**.
2. **Application de la clause `exclude` :**  
   La combinaison `windows-latest` avec Python `3.11` est retirée :  
   $$6 - 1 = 5\text{ jobs restants}$$
3. **Application de la clause `include` :**  
   La combinaison spécifique `ubuntu-latest` avec Python `3.14` (marquée `experimental: true`) est ajoutée :  
   $$5 + 1 = \mathbf{6\text{ jobs au total}}$$

### Liste exhaustive des 6 jobs finaux :
1. `Test (ubuntu-latest, Python 3.11)`
2. `Test (ubuntu-latest, Python 3.12)`
3. `Test (ubuntu-latest, Python 3.13)`
4. `Test (windows-latest, Python 3.12)`
5. `Test (windows-latest, Python 3.13)`
6. `Test (ubuntu-latest, Python 3.14)` *(associé à `continue-on-error: ${{ matrix.experimental == true }}`)*

---

## Question 3 (Partie 2 – exclude et include)
> **Q3. Que se passerait-il si vous tentiez d'exclure la combinaison 3.14 ? Pourquoi ?**

### Réponse :
Si l'on tentait de définir une règle `exclude` ciblant la combinaison Python `3.14` (par exemple `- os: ubuntu-latest, python-version: "3.14"`), **cette exclusion n'aurait strictement aucun effet** : le job avec Python `3.14` serait **quand même exécuté**.

### Explication technique de l'ordonnancement GitHub Actions :
Le moteur d'évaluation des matrices de GitHub Actions respecte un ordre de traitement strict et immuable :
1. **Génération du produit cartésien :** GitHub Actions croise d'abord les listes déclarées au niveau racine de `matrix` (`os: [ubuntu-latest, windows-latest]` et `python-version: ["3.11", "3.12", "3.13"]`). La version `3.14` n'existe pas encore à cette étape.
2. **Filtrage par `exclude` :** GitHub Actions applique les filtres `exclude` sur ce produit cartésien initial. Comme aucune entrée de ce produit cartésien ne contient `3.14`, le filtre ne trouve aucune correspondance et ne supprime rien.
3. **Injection par `include` :** GitHub Actions procède ensuite à l'évaluation de la section `include`, et injecte la combinaison supplémentaire `ubuntu-latest` + `3.14`.

Par conséquent, **`exclude` s'exécute toujours avant `include`**. Il ne peut en aucun cas supprimer un élément qui n'a été inséré qu'ultérieurement par `include`. Si l'objectif est de ne pas tester `3.14`, la méthode correcte consiste simplement à ne pas déclarer cette entrée dans `include`.

---

## Question 4 (Partie 3 – fail-fast)
> **Q4. Quelle est la différence observée ? Dans quel cas choisiriez-vous true ? false ?**

### Différence observée lors de l'expérimentation avec `test_break.py` :
L'introduction contrôlée d'une assertion défaillante sur Windows (`assert sys.platform != "win32"`) a permis de mettre en évidence les deux comportements :

- **Avec `fail-fast: true` (comportement par défaut de GitHub Actions) :**  
  Dès que l'un des jobs de la matrice échoue (`Test (windows-latest, Python 3.12)` dans notre run), GitHub Actions transmet immédiatement un signal d'annulation à tous les autres jobs de la matrice encore en file d'attente ou en cours d'exécution.
  - **Résultat observé (Run #3) :**
    - Les jobs Ubuntu déjà terminés avant l'échec sont validés (`success`).
    - Le job Windows ayant détecté l'erreur passe en échec (`failure`).
    - L'autre job Windows encore en vol est interrompu et marqué **`cancelled`** (annulé).
- **Avec `fail-fast: false` :**  
  GitHub Actions ignore l'échec individuel d'un job pour le reste de la matrice et laisse chaque runner aller au bout de ses étapes.
  - **Résultat observé (Run #4) :**
    - Les 4 jobs Ubuntu s'exécutent et réussissent (`success`).
    - Les 2 jobs Windows s'exécutent entièrement et échouent (`failure`).
    - **Aucun job n'est annulé** : la couverture de test sur l'ensemble des cibles est complète.

### Recommandations en entreprise :
- **Choisir `fail-fast: true` :**
  - **Économie de budget et de minutes de calcul :** Très recommandé sur les branches de travail quotidiennes et les Pull Requests. Dès qu'un test échoue, le commit est invalidé ; annuler immédiatement les 10 ou 15 autres jobs évite de gaspiller inutilement le quota de minutes GitHub Actions.
  - **Cycle de feedback court :** Les développeurs reçoivent une notification d'échec immédiate sans attendre l'achèvement de toute la matrice.
- **Choisir `fail-fast: false` :**
  - **Rapports de compatibilité exhaustifs :** Indispensable pour les builds de release, les tests nocturnes (*nightly builds*) ou les librairies multi-plateformes. Cela permet de savoir en une seule exécution si un bug est purement spécifique à Windows ou s'il impacte aussi Linux, et sur quelles versions mineures de Python il apparaît.
  - **Diagnostic global :** Évite l'effet "tunnel" où corriger un premier bug révèle au run suivant un deuxième bug qui aurait pu être identifié dès le départ.

---

## Question 5 (Partie 4 – max-parallel)
> **Q5. Donnez deux raisons d'utiliser max-parallel en entreprise.**

### Réponse :
Deux motifs stratégiques et techniques majeurs justifient l'utilisation de `max-parallel` en production :

1. **Gestion des quotas et équité de partage des runners (Contention de ressources) :**  
   Dans une entreprise comptant plusieurs équipes de développement, le pool de runners (qu'il s'agisse des runners hébergés GitHub avec limite de concurrence par forfait ou d'un cluster de runners auto-hébergés / *self-hosted*) est une ressource partagée. Une matrice large non bridée (ex: $4\text{ OS} \times 4\text{ versions} \times 2\text{ architectures} = 32\text{ jobs}$) monopoliserait l'intégralité des runners de l'organisation pendant plusieurs minutes, mettant en attente les déploiements urgents de production et les hotfixes des autres collègues. La directive `max-parallel: 2` (ou une valeur adaptée) plafonne l'empreinte concurrente et garantit une saine cohabitation.

2. **Protection des services externes partagés et contournement du Rate Limiting :**  
   Les suites de tests CI interagissent fréquemment avec des services tiers ou des briques d'infrastructure partagées : base de données de pré-production/recette, registres de conteneurs internes, passerelles d'API tierces soumises à des restrictions strictes de requêtes (*API Rate Limits*, ex: 60 requêtes/minute), ou serveurs de licences logicielles flottantes (ex: SonarQube, outils d'analyse statique). Exécuter trop de jobs en parallèle provoque des congestions de sockets, des dépassements de quotas (erreurs HTTP 429 *Too Many Requests*) ou des blocages de verrous de base de données. `max-parallel` régule le flux et stabilise les tests.
