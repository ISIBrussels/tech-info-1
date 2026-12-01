# Archive d'examen — 17 janvier 2023

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="exercices_seance_06.html">Exercices</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<p class="archive-meta">Laboratoire de Techniques Informatiques 1 · sujet d'archive (session réelle)</p>

## Consignes

- L'examen dure 4 heures. L'exercice est à réaliser sur un ordinateur de la salle de classe.
- Vous n'avez pas le droit d'utiliser une machine personnelle : ordinateur portable, smartphone, montre connectée, etc.
- Vous avez le droit de consulter les documents que vous avez apportés pour l'examen, sur clef USB ou sur papier.

## Énoncé

Vous devez créer une application permettant d'encoder des fiches étudiantes. Une fiche étudiante contient des AA et les notes correspondantes, ainsi que la moyenne générale.

Le programme devra fonctionner ainsi :

- Importer les fiches existantes, qui sont stockées dans un fichier.
- Afficher un menu principal, permettant de choisir entre :

1. **Créer ou mettre à jour une fiche étudiante** :
   - Le programme demande le nom et le prénom.
   - Si la fiche existe déjà, le programme ne devra pas créer une nouvelle fiche, mais permettre de mettre à jour celle existante. Le programme indiquera de manière explicite si la fiche existe déjà ou non.
   - Les noms et prénoms ne doivent pas être sensibles à la casse (par exemple, écrire Sylvain Huraux revient au même que d'écrire sylvain huraux ou sylvain HURAUX).
   - L'entrée nom et prénom doit être au bon format : au moins un espace dans la chaîne de caractères.
   - Le programme demande si l'on souhaite ajouter une paire AA:note ou arrêter. Le programme permet d'ajouter des AA tant que l'on ne choisit pas d'arrêter.
   - Une AA doit forcément être au bon format : `*ZZXXXX`, avec :
     - L'étoile : soit un chiffre entre 1 et 5 inclus, soit un `C`.
     - Les 4 `XXXX` : 4 chiffres. Les deux premiers ou les deux derniers ne peuvent pas être `00`.
     - Par exemple, `2ZZ0301` est un nom d'AA valide mais `6ZZ0311`, `3ZZ0100`, `2ZZ010A` ou encore `1ZD0104` non.
   - Si l'AA est déjà présente dans la fiche, alors le programme demandera si l'on souhaite remplacer la note par celle que l'on vient de rentrer ou non.

2. **Afficher une fiche étudiante** :
   - Le programme demande le nom et le prénom. Si cette fiche n'existe pas, le programme doit l'indiquer explicitement.
   - Si la fiche existe, alors le programme affiche les AAs et notes correspondantes, puis la moyenne.

3. **Afficher les moyennes** : le programme affiche les moyennes individuelles et la moyenne générale (de « la classe »). Si aucune fiche n'a été créée, le programme doit l'indiquer explicitement.

4. **Afficher toutes les notes pour une AA** : le programme affiche le nom et la note correspondante. Si l'AA n'existe pas, le programme doit l'indiquer explicitement.

5. **Arrêter le programme** : avant de terminer, le programme sauvegarde les fiches dans un fichier. Le choix du type du fichier est libre.

- Une fois l'action effectuée, le programme retourne sur le menu principal (sauf si évidemment on a choisi d'arrêter le programme).

Les fiches étudiantes doivent être stockées dans un dictionnaire Python, et chaque fiche doit elle-même être un dictionnaire Python. Le programme va donc travailler avec un dictionnaire de dictionnaires.

Décomposez votre programme en fonctions le plus judicieusement possible. Ainsi, votre code devra toujours être au maximum à 3 niveaux d'indentation.

La « propreté » de votre code sera également évaluée : respect des normes PEP (mise en page, variables en camel_case, etc), code en anglais et sans faute d'orthographe.

Nommez votre script `NOM_PRENOM_student_sheet_manager.py`.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="exercices_seance_06.html">Exercices</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
