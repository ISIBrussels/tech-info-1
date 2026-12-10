# Séance 6 — Exercices

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

## A. Ensembles (`set`)

### 1. Filtrage des doublons

Écrivez une fonction `remove_duplicates(items)` qui prend une liste d’éléments et renvoie une liste sans doublons (pas besoin de conserver l'ordre initial des éléments).

### 2. Vérification de disponibilité

Écrivez une fonction `check_availability(stock, items)` qui prend un ensemble représentant les produits disponibles en stock et une liste d’articles demandés. La fonction renvoie les articles disponibles et ceux qui sont indisponibles (structure de votre choix : deux listes, deux ensembles, un dictionnaire, etc.).

### 3. Liste d’invités communs

Écrivez une fonction `find_common_guests(event1, event2)` qui prend deux ensembles de noms d’invités pour deux événements et renvoie l’ensemble des invités présents aux **deux** événements.

### 4. Catégories uniques

Écrivez une fonction `unique_categories(categories)` qui prend une liste de catégories (chaînes, éventuellement répétées) et renvoie un ensemble contenant toutes les catégories distinctes.

### 5. Comparaison de deux ensembles

Écrivez une fonction `compare_sets(left, right)` qui prend deux ensembles et renvoie :

- les éléments présents uniquement dans `left` ;
- ceux présents uniquement dans `right` ;
- ceux communs aux deux.

### 6. Union de plusieurs listes

Écrivez une fonction `union_of_lists(nested)` qui prend une liste dont chaque élément est une liste (ou un itérable) et renvoie l’**ensemble** de toutes les valeurs apparaissant au moins une fois dans l’une de ces listes.

### 7. Sous-ensemble

Écrivez une fonction `is_subset(candidate, container)` qui renvoie `True` si tout élément de `candidate` est aussi dans `container`, sinon `False`. Utilisez la méthode d’ensemble prévue à cet effet (`issubset` ou équivalent).

### 8. Ensembles disjoints

Écrivez une fonction `are_disjoint(left, right)` qui renvoie `True` si `left` et `right` n’ont aucun élément en commun, sinon `False`.

### 9. Différence symétrique (sans modifier les originaux)

Écrivez une fonction `symmetric_difference_sets(left, right)` qui renvoie un **nouvel** ensemble contenant les éléments qui sont dans `left` ou dans `right`, mais pas dans les deux à la fois. Ni `left` ni `right` ne doivent être modifiés.

### 10. Invités sur plusieurs événements

Écrivez une fonction `guest_stats(events)` qui prend une liste non vide d’ensembles de noms (un ensemble par événement). Elle renvoie un couple `(present_everywhere, present_at_least_once)` : le premier ensemble contient les noms présents dans **tous** les événements, le second la **réunion** de tous les invités (au moins un événement).

## B. Dictionnaires (`dict`)

### 11. Liste vers dictionnaire

Écrivez une fonction `list_to_dict(keys, values)` qui prend deux listes de **même longueur** (clefs et valeurs) et renvoie le dictionnaire correspondant.

### 12. Occurrences de mots

Écrivez une fonction `word_count(text)` qui prend une chaîne et renvoie un dictionnaire dont les clefs sont les mots et les valeurs le nombre d’occurrences de chaque mot.

### 13. Gestion d’un inventaire

Écrivez une fonction `update_inventory(inventory, action, item, quantity=0)` qui prend un dictionnaire d’inventaire (produit → quantité), une action parmi `"add"`, `"remove"` et `"update"`, un nom de produit et une quantité optionnelle. La fonction met à jour l’inventaire en place selon l’action.

### 14. Fusion de commandes

Écrivez une fonction `merge_orders(orders1, orders2)` qui prend deux dictionnaires (produit → quantité commandée) et renvoie un dictionnaire fusionné en **additionnant** les quantités pour les produits communs.

### 15. Article le plus vendu

Écrivez une fonction `find_top_item(sales)` qui prend un dictionnaire (article → quantité vendue) et renvoie l’article le plus vendu (en cas d’égalité, indiquez la convention que vous adoptez).

### 16. Moyennes par élève

Écrivez une fonction `calculate_averages(grades)` qui prend un dictionnaire (élève → liste de notes) et renvoie un nouveau dictionnaire associant chaque élève à sa moyenne arithmétique.

### 17. Catalogue filtré par prix

Écrivez une fonction `filter_catalog(catalog, price_limit)` qui prend un catalogue (produit → prix) et renvoie un dictionnaire ne contenant que les produits dont le prix est inférieur ou égal à `price_limit`.

### 18. Fusion de carnets d’adresses

Écrivez une fonction `merge_contacts(contacts1, contacts2)` qui fusionne deux dictionnaires (nom → numéro). En cas de nom présent dans les deux carnets, le numéro issu de `contacts2` l’emporte.

### 19. Tri par valeurs

Écrivez une fonction `sort_by_values(data)` qui prend un dictionnaire et renvoie une **liste de tuples** `(clef, valeur)` triée par valeur croissante.

### 20. Suivi des connexions

Écrivez une fonction `track_access(logs, user)` qui prend un dictionnaire (utilisateur → nombre de connexions) et un nom d’utilisateur. Elle incrémente le compteur de cet utilisateur (création à `1` s’il était absent) et renvoie le dictionnaire mis à jour.

### 21. Fréquences avec `get`

Écrivez une fonction `tally(items)` qui prend une liste d’éléments *hashables* et renvoie un dictionnaire (élément → nombre d’occurrences). Construisez le résultat en utilisant **`dict.get`** (pas `Counter`).

### 22. Filtrer par préfixe de clef

Écrivez une fonction `keys_starting_with(data, prefix)` qui prend un dictionnaire dont les clefs sont des chaînes et renvoie un **nouveau** dictionnaire ne contenant que les paires dont la clef commence par `prefix`.

### 23. Inverser le dictionnaire

Écrivez une fonction `invert_mapping(original)` qui prend un dictionnaire dont les **valeurs sont hashables** (pour pouvoir servir de clefs). Elle renvoie un nouveau dictionnaire où chaque valeur de `original` devient une clef ; la valeur associée est la **liste** de toutes les clefs de `original` ayant cette valeur (ordre libre dans chaque liste).

### 24. Notes au-dessus d’un seuil

Écrivez une fonction `scores_above(scores, threshold)` qui prend un dictionnaire (nom → note numérique) et un seuil. Elle renvoie un nouveau dictionnaire avec uniquement les entrées dont la note est **strictement supérieure** à `threshold`.

### 25. Initialisation avec `setdefault`

Écrivez une fonction `append_to_groups(groups, key, value)` où `groups` associe une clef de groupe à une **liste**. La fonction ajoute `value` à la liste du groupe `key`. Si la clef n’existe pas encore, la liste doit être créée. Utilisez **`setdefault`** sur le dictionnaire pour gérer la création de liste.

### 26. Mise à jour en place

Écrivez une fonction `apply_patch(base, patch)` qui met à jour `base` **en place** avec les paires de `patch` (comme `update`), puis renvoie `base` (le même objet).

### 27. Retrait avec valeur par défaut

Écrivez une fonction `pop_or_default(mapping, key, default)` qui retire `key` de `mapping` et renvoie la valeur associée si elle existait ; si la clef est absente, ne modifie pas le dictionnaire et renvoie `default`. Utilisez la méthode **`pop`** avec sa forme à deux arguments.

### 28. Grille de scores à zéro

Écrivez une fonction `zero_scores(players)` qui prend une liste de noms de joueurs et renvoie un nouveau dictionnaire associant chaque joueur au nombre `0`, en vous aidant de **`dict.fromkeys`** (ou en documentant l’équivalent).

### 29. Fusionner des compteurs

Écrivez une fonction `merge_counts(dicts)` qui prend une liste de dictionnaires (clef → entier positif ou nul). Elle renvoie un **nouveau** dictionnaire : pour chaque clef apparue dans au moins un des dictionnaires, la valeur est la **somme** des entiers correspondants.

### 30. Classement par score

Écrivez une fonction `rank_by_score(scores)` qui prend un dictionnaire (participant → score numérique) et renvoie une **liste de noms** triée par score **décroissant**. En cas d’égalité de score, ordonnez les noms par ordre **alphabétique** croissant.

## C. Archives d'examen

### Consignes générales

- Créez un fichier par exercice, nommés `exercise1.py`, `exercise2.py`, etc.
- Placez tous les scripts Python sur la clef USB fournie pendant l'examen, dans un même dossier nommé `student_XXXXX` (remplacez `XXXXX` par votre matricule ; conservez le mot `student` tel quel).

### Exercice 1 : Vitesse de sortie d'un entraînement

Définissez la fonction `calculate_drive_speed`, devant avoir 3 paramètres :

- `motor_rpm` : type `float`. Vitesse du moteur, en tours par minute.
- `gear_ratio` : type `float`. Rapport de réduction de la transmission (strictement positif).
- `operating_mode` : type `str`. Mode de fonctionnement : `"eco"`, `"normal"` ou `"boost"`.

La fonction doit déterminer le coefficient de mode selon `operating_mode` :

- `"eco"` : coefficient 0,85 ;
- `"normal"` : coefficient 1,00 ;
- `"boost"` : coefficient 1,15.

Puis calculer la `output_rpm` (vitesse de sortie) avec la formule :

`output_rpm = (motor_rpm / gear_ratio) × coefficient_de_mode`

Classer ensuite l'entraînement dans une `speed_category` selon la `output_rpm` :

- `"slow"` : vitesse strictement inférieure à 500 tr/min ;
- `"medium"` : vitesse entre 500 tr/min et 1500 tr/min inclus ;
- `"fast"` : vitesse strictement supérieure à 1500 tr/min.

La fonction doit renvoyer un tuple contenant :

- la `output_rpm` (type `float`), arrondie à 2 décimales ;
- la `speed_category` (type `str`).

#### Exemple

Entrée :
`motor_rpm = 3000.0`, `gear_ratio = 4.0`, `operating_mode = "normal"`

Tuple en sortie :
`(750.0, "medium")`

---

### Exercice 2 : Traitement des notes d'étudiants

Définissez la fonction `process_student_grades`, devant avoir 2 paramètres :

- `student_grades` : type `dict`. Les clefs sont des `str` (noms des étudiants) ; chaque valeur est une `list` d’`int` (notes de l’étudiant).
- `min_passing_grade` : type `int`. Note minimale requise pour réussir.

La fonction doit :

- pour chaque étudiant, calculer sa moyenne arithmétique à partir de sa liste de notes ;
- arrondir chaque moyenne à 2 décimales ;
- déterminer le statut de chaque étudiant :
  - `"Passed"` si la moyenne est supérieure ou égale à `min_passing_grade` ;
  - `"Failed"` sinon ;
- construire un dictionnaire résultat dont :
  - chaque clef est le nom de l’étudiant ;
  - chaque valeur est un dictionnaire contenant exactement deux clefs :
    - `"Average"` : la moyenne (type `float`) ;
    - `"Status"` : `"Passed"` ou `"Failed"` (type `str`).

La fonction doit renvoyer ce dictionnaire (type `dict`).

#### Exemple

Entrée :

```python
student_grades = {"Alice": [12, 15, 10], "Bob": [8, 9, 7]}
min_passing_grade = 10
```

Dictionnaire en sortie :

```python
{
    "Alice": {"Average": 12.33, "Status": "Passed"},
    "Bob": {"Average": 8.00, "Status": "Failed"},
}
```

---

### Exercice 3 : Formatage d'adresse postale

Définissez la fonction `format_address`, devant avoir 1 paramètre :

- `address` : type `str`. Adresse postale brute, potentiellement mal ordonnée ou mal capitalisée.

Les adresses de test contiennent toujours une virgule suivie d’un espace (`", "`) qui sépare la partie « rue » de la partie « commune ».

La fonction doit produire une adresse normalisée qui respecte toutes les règles suivantes :

- le nom de la rue a une majuscule en tête de chaque mot ;
- le numéro de rue apparaît après le nom de la rue (s’il était placé avant, le réordonner) ;
- après le numéro de rue : une virgule, puis un espace ;
- un code postal de 4 chiffres ;
- le nom de la commune est écrit entièrement en majuscules ;
- dans la partie commune, le code postal précède le nom de la commune (s’ils étaient inversés, les réordonner).

La fonction doit renvoyer l’adresse formatée (type `str`).

#### Exemple

Entrée :
`"150 RUE royale, bruxelles 1000"`

Chaîne en sortie :
`"Rue Royale 150, 1000 BRUXELLES"`

---

### Exercice 4 : Analyse d'opérations atelier

Définissez la fonction `analyze_workshop_operations`, devant avoir 2 paramètres :

- `operations` : type `list` de `dict`. Chaque dictionnaire représente une opération avec les clefs `"part_name"`, `"quantity"` (type `int`), `"unit_price"` (type `int`) et `"operation_date"` (type `datetime.datetime`).
- `reference_date` : type `datetime.datetime`. Date de référence pour les comparaisons.

La fonction doit :

- valider chaque opération :
  - opération valide si `quantity > 0`, `unit_price > 0`, et `"operation_date"` est antérieure ou égale à `reference_date` ;
  - opération invalide sinon ;
- pour chaque opération valide :
  - calculer `line_total = quantity * unit_price` ;
  - attribuer une catégorie :
    - `"small"` si `line_total < 5` ;
    - `"medium"` si `5 <= line_total < 10` ;
    - `"large"` si `line_total >= 10` ;
- construire un dictionnaire `report` contenant :
  - `"reference_date"` : la date de référence (type `datetime.datetime`) ;
  - `"total_cost"` : somme des `line_total` des opérations valides ;
  - `"valid_operations_count"` ;
  - `"invalid_operations_count"` ;
  - `"operations_in_reference_month"` : nombre d’opérations valides dont le mois et l’année de `"operation_date"` correspondent à ceux de `reference_date` ;
  - `"by_category"` : dictionnaire des quantités par catégorie (`"small"`, `"medium"`, `"large"`).

La fonction doit renvoyer un tuple contenant :

- le dictionnaire `report` ;
- un booléen indiquant s’il existe au moins une opération invalide.

#### Exemple

Entrée :

```python
operations = [
    {"part_name": "bearing", "quantity": 2, "unit_price": 12, "operation_date": datetime(2026, 6, 10)},
    {"part_name": "seal", "quantity": 3, "unit_price": 1, "operation_date": datetime(2026, 6, 1)},
    {"part_name": "filter", "quantity": -1, "unit_price": 5, "operation_date": datetime(2026, 6, 5)},
    {"part_name": "belt", "quantity": 1, "unit_price": 8, "operation_date": datetime(2026, 7, 1)},
]
reference_date = datetime(2026, 6, 15)
```

Tuple en sortie :

```python
(
    {
        "reference_date": datetime(2026, 6, 15),
        "total_cost": 27,
        "valid_operations_count": 2,
        "invalid_operations_count": 2,
        "operations_in_reference_month": 2,
        "by_category": {"small": 1, "medium": 0, "large": 1},
    },
    True,
)
```

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
