# Archive d'examen — 31 août 2023

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="exercices_seance_06.html">Exercices</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<p class="archive-meta">Laboratoire de Techniques Informatiques 1 · sujet d'archive (session réelle)</p>

## Consignes générales

- Nommez votre script `nom_prenom_lti1.py`. −1 point si le fichier n'est pas bien nommé, pas au format `.py` ou si vous rendez plus d'un seul fichier !
- La « propreté » de votre code est évaluée : respect des normes PEP, en anglais et sans faute. 1 point !
- Votre code doit être au maximum à 3 niveaux d'indentation. Pour y arriver, décomposez votre programme en fonctions le plus judicieusement possible. 1 point également.

## Exercice

Vous devez créer une application permettant d'encoder des bons de commande pour l'ISIB.

L'exécution du script doit se dérouler ainsi :

- Importer les bons de commande existants, qui sont stockés dans un fichier.
- Afficher un menu principal, permettant de choisir entre :

1. **Créer ou mettre à jour un bon de commande** :
   - Le programme demande un numéro de bon de commande et le nom de l'entreprise chez qui l'on souhaite commander. L'utilisateur·ice doit rentrer son input en respectant le format suivant : `XX00 - Entreprise_Béton`.
     - `XX` ne peut prendre que 4 valeurs : `CH`, `GT`, `GE`, `ME`.
     - Il doit toujours y avoir un espace avant et après le tiret séparant le code du nom de l'entreprise.
     - Chaque mot du nom de l'entreprise doit commencer par une majuscule, et chacun de ces mots doit être séparé par un underscore.
   - Si l'input n'est pas au bon format, le programme retourne au menu principal (le programme ne demande jamais à l'utilisateur·ice de re-rentrer un input si le premier essai est incorrect).
   - Si le bon existe déjà, le programme ne devra pas créer un nouveau bon, mais permettre de mettre à jour celui déjà existant. Le programme indiquera de manière explicite si le bon existe déjà ou non.
   - Le programme demande ensuite si l'on souhaite ajouter une paire `object:prix unitaire` ou arrêter (objet dans le sens objet à acheter, pas objet dans le sens programmation orientée objet). Le programme permet d'ajouter des objets tant que l'on ne choisit pas d'arrêter. L'objet doit être une chaîne de caractères, et le prix un nombre à virgule flottante.
   - Si l'objet est déjà présent dans la fiche, alors le programme demandera si l'on souhaite modifier le prix de l'objet en question.
   - **Bonus** : inclure, en plus du prix unitaire, la possibilité d'entrer une quantité d'objets (pour pouvoir acheter plusieurs fois le même objet, ce qui n'est pas possible de base ici).

2. **Afficher un bon de commande** :
   - Le programme demande le nom du bon de commande. Si ce bon n'existe pas, le programme doit indiquer spécifiquement que ce bon n'existe pas.
   - Si le bon existe, alors le programme affiche les objets et prix correspondants, puis le prix total de la commande.

3. **Afficher le prix par entreprise** : le programme affiche une liste de toutes les entreprises pour laquelle il existe un ou des bons de commandes, ainsi que le prix total dépensé chez chacune de ces entreprises.

4. **Afficher la quantité totale d'objets commandés pour chaque objet** : le programme affiche une liste de tous les objets commandés, ainsi que la quantité totale commandée pour chacun de ces objets (NB : bonus du bonus si vous avez fait le bonus du point 1, et que vous arrivez bien à afficher la bonne quantité totale).

5. **Arrêter le programme** : avant de terminer, le programme sauvegarde les bons dans un fichier. Le choix du type du fichier est libre.

- Une fois l'action effectuée, le programme retourne sur le menu principal (sauf si évidemment on a choisi d'arrêter le programme).

Lors de l'exécution du script, les bons de commande doivent être contenus dans un objet de type `dict`, et chaque bon doit lui-même être de type `dict`. Le programme va donc travailler avec un dictionnaire de dictionnaires.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="exercices_seance_06.html">Exercices</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
