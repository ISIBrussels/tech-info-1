---
marp: true
theme: isib
title: "Séance 6 — set, dict, main"
paginate: true
header: "Tech Info 1 — Séance 6 [Sylvain Huraux - HE2B - ISIB](mailto:shuraux@he2b.be)"
footer: "[Accueil](../../index.html)"
---

# Séance 6

Types `set` et `dict`, fonction `main()`

[Syllabus](syllabus_seance_06.html)
[Quiz](quiz_seance_06.html)
[Exercices](exercices_seance_06.html)

---

## Objectifs de la séance

- Collections non ordonnées : `set` et `frozenset`
- Dictionnaires : paires clef → valeur
- Structurer un script avec `main()` et `if __name__ == "__main__"`

---

## Le type `set`

Collection **non ordonnée**, longueur variable. Accolades `{}` :

```python
elements = {1, 2, 3, 4, 5, 5, "Hello", 4.5}
```

Pas de doublons : le `5` n'apparaît **qu'une fois**, même écrit deux fois.

Pas d'indexation : `elements[i]` n'existe pas. On ne « modifie » pas un élément par indice, mais on peut **ajouter** ou **retirer**.

---

## `set` : méthodes de lecture

- `s.isdisjoint(other)` : aucun élément en commun
- `s.issubset(other)` : tous les éléments de `s` sont dans `other`
- `s.issuperset(other)` : tous les éléments de `other` sont dans `s`

---

## `set` : méthodes d'ajout

- `s.add(x)` : ajoute l'élément `x`

---

## `set` : méthodes de suppression

- `s.discard(x)` : retire `x` s'il est présent (pas d'erreur sinon)
- `s.remove(x)` : retire `x` (erreur si absent)
- `s.pop()` : retire un élément au hasard
- `s.clear()` : vide l'ensemble

---

## `set` : méthodes de modification

- `s.update(other)` : union en place
- `s.difference_update(other)` : retire les éléments de `other`
- `s.intersection_update(other)` : ne garde que l'intersection
- `s.symmetric_difference_update(other)` : garde la différence symétrique

Différence : dans `s` mais pas dans `other`. Différence **symétrique** : dans l'un ou l'autre, pas les deux.

---

## `set` : méthodes qui renvoient un nouvel ensemble

Ne modifient pas les originaux :

- `s.difference(other)` : éléments de `s` absents de `other`
- `s.intersection(other)` : éléments communs
- `s.symmetric_difference(other)` : dans l'un ou l'autre, pas les deux
- `s.union(other)` : tous les éléments des deux

---

## `frozenset`

Au `set` ce que le `tuple` est à la `list` : **non ordonné** et **immuable**.

```python
fs = frozenset([1, 2, 3, 4])
```

Seul le constructeur permet de le créer.

`set` ↔ `list` comme `frozenset` ↔ `tuple`.

---

## Le type `dict`

Collection **mutable** de paires **clef → valeur** (ordre d'insertion conservé en Python 3.7+).

Analogie du dictionnaire papier : un mot (clef) a une définition (valeur).

```python
d = {
    6: 4.5,
    "size": [4, "flat"],
    75.23: False,
    (1, 2, 3): 10,
}
```

Écrire sur plusieurs lignes : lisibilité (ligne trop longue sinon).

---

## Clefs *hashables*

Les **valeurs** : n'importe quel type.

Les **clefs** : objets *hashables* (en pratique **immuables**). Pas de liste comme clef.

Très souvent des `str`.

---

## Crochets : lire, ajouter, modifier

```python
a = d[6]           # valeur de la clef 6
d[75.23] = 1       # modification (clef déjà présente)
d["hello"] = 55    # création de la paire
```

Si la clef n'existe pas, `d[key]` **lève une erreur**.

---

## `dict` : méthodes de lecture

- `d.get(key)` : valeur associée ; **pas d'erreur** si la clef manque
- `d.keys()` : itérable des clefs
- `d.values()` : itérable des valeurs
- `d.items()` : itérable de tuples `(clef, valeur)`

Les 3 méthodes qui renvoient des itérables servent à parcourir les éléments avec une boucle `for`.

Exemple :

```python
for key, value in d.items():
    print(key, value)
```

---

## `dict` : méthodes d'ajout

- `d.setdefault(key, default)` : ajoute seulement si la clef est absente ; renvoie toujours la valeur liée à `key`

---

## `dict` : méthodes de suppression

- `d.pop(key)` : retire la paire ; **erreur** si la clef manque ; avec un 2ᵉ argument, le renvoie (défaut) sans erreur
- `d.popitem()` : retire la **dernière** paire ajoutée
- `d.clear()` : vide

---

## `dict` : méthodes de modification

- `d.update(pairs)` : souvent un autre dictionnaire

---

## Copie et `fromkeys`

- `d.copy()` : copie
- `dict.fromkeys(keys, value)` : nouveau dict, mêmes valeur pour toutes les clefs (`value` défaut `None`)

`fromkeys` est un **constructeur** : on l'appelle en général sur la classe `dict`, pas sur une instance (le dict renvoyé ne dépend pas de celle-ci).

---

## Structuration d'un script Python

On structure un script en **2 parties** :

1. **Définitions** de fonctions
2. Le **programme** qui « fait quelque chose »

Jusqu'ici, le programme était écrit au « niveau zéro » du fichier. En pratique, on le met dans une fonction `main()`.

---

## `main()` et `if __name__ == "__main__"`

```python
def my_function(values, start, stop):
    result = 0
    return result

def main():
    values = [1, 2, 3]
    value = my_function(values, 0, 100)

if __name__ == "__main__":
    main()
```

Le rôle exact de cette condition sera vu plus tard. **À l'examen** : toujours tester dans `main()`, toujours l'appeler dans **exactement** ce `if`.

---

## Conclusion de la séance

- `set` : unique, non indexable ; `frozenset` = version immuable
- `dict` : clefs hashables → valeurs ; `get`, `items`, `update`, `pop`…
- Script structuré : définitions, puis `main()`, puis `if __name__ == "__main__": main()`

[Syllabus](syllabus_seance_06.html) [Quiz](quiz_seance_06.html) [Exercices](exercices_seance_06.html)
