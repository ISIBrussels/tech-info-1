# Archive d'examen — 20 août 2024

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="exercices_seance_06.html">Exercices</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<p class="archive-meta">Laboratoire de Techniques Informatiques 1 · sujet d'archive (session réelle)</p>

## Consignes

- Vous devez rendre 4 scripts : `exercise1.py`, `exercise2.py`, `exercise3.py` et `exercise4.py` (et uniquement ces 4 scripts). Placez-les dans un dossier que vous appellerez `student_VotreMatricule`.
- **ATTENTION** :
  - Vérifiez l'orthographe de vos variables ! Elle doit être identique à celle de l'énoncé.
  - Respectez également l'ordre des paramètres !
  - Lorsque l'on vous demande de lever une exception, veillez bien à ce que le message d'erreur soit identique à celui indiqué dans l'énoncé : n'oubliez pas la majuscule au début, et le point à la fin !

## Exercice 0 : définitions de constantes

Déclarez les 3 constantes globales ci-dessous dans chacun des 4 scripts, et affectez-leur les valeurs demandées :

- `NAME` : type `str`. Doit contenir votre nom de famille, en majuscules.
- `FIRST_NAME` : type `str`. Doit contenir votre/vos prénom(s), en majuscules.
- `STUDENT_ID` : type `int`. Doit contenir votre matricule étudiant.

## Exercice 1 : `convert_temperature`

Définissez la fonction ci-dessus, qui doit avoir 2 paramètres :

- `temperature` : type `int` ou `float`. Les tests ne vérifieront pas si la fonction est capable de détecter si l'argument reçu est invalide.
- `scale` : type `str`. La fonction doit fonctionner si le paramètre reçoit en argument un des opérateurs suivants : `'C_to_F'`, `'F_to_C'`, `'C_to_K'`, `'K_to_C'`, `'F_to_K'`, `'K_to_F'`. Si l'argument passé au paramètre n'est pas un de ceux cités, la fonction lèvera l'exception `ValueError("Scale is incorrect.")`.

La fonction doit renvoyer le résultat de la conversion, sous forme de `int` ou `float`.

Formules :

- °C = (°F − 32) / 1,8
- °F = °C × 1,8 + 32
- K = °C + 273
- °C = K − 273
- K = (°F − 32) / 1,8 + 273
- °F = 1,8 × (K − 273) + 32

Si le résultat contient plus de 2 décimales, le résultat renvoyé ne doit contenir que ces 2 premières décimales. Par exemple, `4.52135` → `4.52`.

## Exercice 2 : `verify_belgian_iban`

Définissez la fonction ci-dessus qui doit avoir 1 paramètre :

- `iban` : type `str`. Une chaîne de caractères représentant un numéro IBAN belge. Les tests ne vérifieront pas si la fonction est capable de détecter si l'argument reçu est invalide.

Un IBAN belge est valide si :

- Il commence par les lettres `'BE'`.
- Il est composé de 16 caractères au total.
- Les deux caractères suivants (après `'BE'`) sont des chiffres représentant un code de contrôle valide. La validité d'un code se vérifie ainsi :
  - Après avoir déplacé les quatre premiers caractères (`'BE'` + les deux chiffres de contrôle) à la fin de la chaîne et remplacé chaque lettre par deux chiffres (A=10, B=11, …, Z=35), si le reste de la division du nombre résultant par 97 est égal à 1, alors l'IBAN est valide.

La fonction doit renvoyer `True` si `iban` reçoit un numéro de IBAN belge valide, `False` sinon.

## Exercice 3 : `reveal_minesweeper_cell`

Définissez la fonction ci-dessus, qui doit avoir 3 paramètres :

- `grid` : type `list[list[str]]`. Une liste de listes de `str`, représentant une grille de démineur. Les tests ne vérifieront pas si la fonction est capable de détecter si l'argument reçu est invalide.
- `row_coord` : type `int`. La coordonnée verticale (c'est-à-dire la ligne) de la case à révéler. Si l'argument passé au paramètre n'est pas un `int`, la fonction lèvera l'exception `ValueError("Row coordinates must be an int.")`.
- `column_coord` : type `int`. La coordonnée horizontale (c'est-à-dire la colonne) de la case à révéler. Si l'argument passé au paramètre n'est pas un `int`, la fonction lèvera l'exception `ValueError("Column coordinates must be an int.")`.

La fonction doit renvoyer ce que contient la case visée, si la case visée existe bel et bien.

- Si la case contient le `str` d'un chiffre, la fonction doit renvoyer le `int` équivalent.
- Si la case contient le `str` `"B"`, la fonction doit renvoyer le `str` `"You loose."`
- Si la case visée n'existe pas (c'est-à-dire si les coordonnées reçues en entrée de la fonction sont « hors-limite » de la grille), la fonction renverra le `str` `"Out of bound."`

## Exercice 4 : `update_order_status`

Définissez la fonction ci-dessus, qui doit avoir 3 paramètres :

- `order_status` : type `dict{int : str}`. Représente le statut des commandes où la clé est un numéro de commande (type `int`) et la valeur est un `str` représentant l'état actuel de la commande. Les tests ne vérifieront pas si la fonction est capable de détecter si l'argument reçu est invalide.
- `order_number` : type `int`. Le numéro de commande que l'on souhaite mettre à jour. Si le numéro passé au paramètre n'existe pas dans le dictionnaire `order_status`, la fonction lèvera l'exception `ValueError("Order number not found.")`.
- `new_status` : type `str`. Le nouveau statut à appliquer à la commande spécifiée. Les tests ne vérifieront pas si la fonction est capable de détecter si l'argument reçu est invalide.

La fonction doit mettre à jour le statut de la commande avec `new_status` dans le dictionnaire `order_status`. Elle doit renvoyer le dictionnaire mis à jour.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="exercices_seance_06.html">Exercices</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
