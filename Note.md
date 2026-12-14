# Aide-mémoire : examen final

## Menu

| Je dois... | Aller à |
|---|---|
| Savoir quoi faire à l'examen | [Plan d'examen](#plan-dexamen) |
| Lire un organigramme | [Organigramme](#organigramme) |
| Écrire du pseudo-code | [Pseudo-code](#pseudo-code) |
| Réparer des erreurs | [Débogage](#débogage) |
| Conditions et boucles | [Bases](#bases) |
| Faire une fonction | [Fonctions](#fonctions) |
| Valider une entrée | [Exceptions et validation](#exceptions-et-validation) |
| Listes et dictionnaires | [Listes et dictionnaires](#listes-et-dictionnaires) |
| Écrire des tests | [PyTest](#pytest) |
| hashlib, random, datetime | [Modules](#modules) |
| Fichiers txt, csv, json | [Fichiers](#fichiers) |

---

## Plan d'examen

Les examens 2023 et 2024 ont les **mêmes 4 parties** :

1. PyTest (au moins **5 cas**, toutes les conditions)
2. Pseudo-code
3. Débogage (**5 erreurs**)
4. Code Python

**Avant de coder, je souligne dans l'énoncé :**
- [ ] Les **entrées** (ce qu'on demande)
- [ ] Les **règles** (min, max, interdit, format)
- [ ] La **sortie** attendue
- [ ] Les fonctions sont-elles **obligatoires** ?
- [ ] Le format de données imposé (ex. : liste de dictionnaires)

[⬆ Menu](#menu)

---

## Organigramme

| Forme | Nom | Veut dire | En Python |
|---|---|---|---|
| Ovale | Terminal | Début / Fin | début et fin du programme |
| Parallélogramme | Entrée / Sortie | Lire ou afficher | `input()` / `print()` |
| Rectangle | Traitement | Calculer, affecter | `x = a + b` |
| Losange | Décision | Question oui / non | `if` ou `while` |
| Rectangle à barres doubles | Sous-programme | Appel de fonction | `ma_fonction()` |
| Flèche | Flux | L'ordre à suivre | ligne suivante |

```mermaid
flowchart TD
    A([Début]) --> B[/Lire x/]
    B --> C{x entre -180 et 180 ?}
    C -- Non --> B
    C -- Oui --> D[[hasher_message]]
    D --> E[/Afficher le hash/]
    E --> F([Fin])
```

**Le truc pour traduire un losange :**
- Une flèche **remonte** en arrière → `while`
- Les flèches **continuent** vers le bas → `if / else`
- Plusieurs losanges de suite → `if / elif / else`

[⬆ Menu](#menu)

---

## Pseudo-code

```text
DÉBUT
    habitables <- liste vide
    POUR CHAQUE planete DANS planetes
        SI planete n'est pas habitée ET température entre 12 et 22 ALORS
            AJOUTER planete À habitables
        FIN SI
    FIN POUR
    AFFICHER habitables
FIN
```

Mots utiles : `LIRE`, `AFFICHER`, `SI / SINON SI / SINON / FIN SI`, `TANT QUE / FIN TANT QUE`, `POUR / FIN POUR`, `RETOURNER`, `<-` (affecter).

**Trouver le plus grand :**

```text
meilleur <- AUCUN
POUR CHAQUE element
    SI meilleur = AUCUN OU element > meilleur ALORS
        meilleur <- element
    FIN SI
FIN POUR
```

[⬆ Menu](#menu)

---

## Débogage

**Format de réponse demandé :**

```text
Mauvais code :
Bon code :
Explications :
```

**Liste de chasse aux erreurs :**
- [ ] `=` (ranger) au lieu de `==` (comparer)
- [ ] `:` manquant après `if`, `for`, `while`, `def`
- [ ] Indentation
- [ ] `input()` donne du texte : il faut `int()` ou `float()`
- [ ] `<` au lieu de `<=` (la limite)
- [ ] `and` au lieu de `or`
- [ ] Index : le premier est `0`
- [ ] Variable mal écrite
- [ ] `return` manquant ou mal indenté (dans la boucle)
- [ ] Boucle `while` qui ne change jamais : infinie
- [ ] `import` manquant

**Lire une erreur :** commencer par la **dernière ligne** (type), puis le **numéro de ligne**.

| Erreur | Cause probable |
|---|---|
| `SyntaxError` | `:`, parenthèse, guillemet |
| `IndentationError` | espaces |
| `NameError` | variable ou import manquant |
| `TypeError` | mélange de types (`"5" + 1`) |
| `ValueError` | `int("abc")` |
| `IndexError` | index hors de la liste |
| `KeyError` | clé absente du dictionnaire |
| `ZeroDivisionError` | division par 0 |
| `FileNotFoundError` | mauvais nom de fichier |

**Aucune erreur mais mauvais résultat ?** Débogueur PyCharm :
1. Cliquer dans la marge = point d'arrêt
2. `Shift+F9` = lancer le débogage
3. `F8` = ligne suivante, `F7` = entrer dans la fonction, `F9` = continuer
4. Regarder les valeurs des variables

[⬆ Menu](#menu)

---

## Bases

```python
age = int(input("Âge : "))        # lire un nombre
print(f"Tu as {age} ans")         # afficher

if age >= 18 and age < 65:
    print("adulte")
elif age >= 65:
    print("aîné")
else:
    print("mineur")

for i in range(5):                # 0, 1, 2, 3, 4
    print(i)

compteur = 0
while compteur < 3:
    compteur += 1
```

| Opérateur | Sens |
|---|---|
| `+ - * /` | calcul |
| `//` `%` `**` | division entière, reste, puissance |
| `== != < <= > >=` | comparer |
| `and` `or` `not` | combiner |

[⬆ Menu](#menu)

---

## Fonctions

```python
def calculer(a, b):               # paramètres
    somme = a + b
    produit = a * b
    return somme, produit         # retour

def main():
    s, p = calculer(2, 3)         # appel
    print(s, p)

if __name__ == "__main__":        # programme principal
    main()
```

**Séparer en modules :** dans `outils.py` je mets mes fonctions, puis dans `main.py` : `from outils import calculer` (sans `.py`).

[⬆ Menu](#menu)

---

## Exceptions et validation

**Redemander jusqu'à ce que ce soit bon :**

```python
def demander_entier(mini, maxi):
    while True:
        try:
            valeur = int(input("Nombre : "))
        except ValueError:
            print("Entre un nombre entier.")
            continue
        if mini <= valeur <= maxi:
            return valeur
        print("Hors limites.")
```

**Valider un nom (2023) :**

```python
def nom_est_valide(nom):
    if len(nom) < 3 or not nom[0].isupper():
        return False
    for c in nom:
        if not (c.isalpha() or c in " -'"):
            return False
    return True
```

[⬆ Menu](#menu)

---

## Listes et dictionnaires

### Liste

```python
fruits = ["pomme", "kiwi"]
fruits.append("mangue")       # ajouter
fruits[0] = "poire"           # modifier
fruits.remove("kiwi")         # supprimer par valeur
del fruits[0]                 # supprimer par position
for fruit in fruits:
    print(fruit)
```

### Dictionnaire

```python
perso = {"nom": "Luffy", "age": 19}
perso["role"] = "pirate"      # ajouter
perso["age"] = 20             # modifier
del perso["role"]             # supprimer
for cle, valeur in perso.items():
    print(cle, valeur)
```

### Liste dans une liste

```python
planetes = [["Ignora", False, 14], ["Xenora", True, 23]]
print(planetes[0][2])         # 14 : ligne 0, colonne 2
for nom, habitee, temperature in planetes:
    print(nom, temperature)
```

### Liste de dictionnaires

```python
cadeaux = [{"nom": "Cristal", "etat": "Neuf"}]
print(cadeaux[0]["nom"])      # Cristal
neufs = []
for cadeau in cadeaux:
    if cadeau["etat"] == "Neuf":
        neufs.append(cadeau["nom"])
```

[⬆ Menu](#menu)

---

## PyTest

**Regarder 2 lignes du code :** `def f(x)` = ce qui entre, `return a, b` = ce qui sort.

```python
import pytest
from fichier import ma_fonction           # sans .py

@pytest.mark.parametrize("x, a_attendu, b_attendu", [
    (1, 2, 3),                            # un test par parenthèse
    (5, 6, 7),
])
def test_ma_fonction(x, a_attendu, b_attendu):
    a, b = ma_fonction(x)                 # = ranger
    assert a == a_attendu                 # == comparer
    assert b == b_attendu
```

**Plan de tests (au moins 5) :**

| Cas | Exemple |
|---|---|
| Normal qui passe | valeur au milieu |
| Échoue, pour **chaque** condition | pas neuf, pas assez cher |
| Limite exacte | `10` si `>= 10` |
| Juste à côté | `9` |
| Vide | `[]` (pas `[{}]`) |
| Mélange | bons et mauvais |

Lancer : `pytest`. Fichier et fonction commencent par `test_`.

**Tester une erreur attendue :**

```python
import pytest

with pytest.raises(ValueError):
    int("abc")
```

[⬆ Menu](#menu)

---

## Modules

### hashlib

```python
import hashlib
resultat = hashlib.sha256("mon message".encode()).hexdigest()
```

### random

```python
import random
random.choice(["rouge", "bleu"])   # un élément au hasard
random.randint(1, 6)               # entier de 1 à 6 inclus
random.shuffle(ma_liste)           # mélanger (modifie la liste)
```

### datetime

```python
from datetime import date, datetime
naissance = datetime.strptime("15-06-1990", "%d-%m-%Y").date()  # ValueError si invalide
auj = date.today()
age = auj.year - naissance.year - ((auj.month, auj.day) < (naissance.month, naissance.day))
print(naissance.strftime("%d-%m-%Y"))
```

[⬆ Menu](#menu)

---

## Fichiers

| Mode | Effet |
|---|---|
| `"r"` | lire |
| `"w"` | écrire (**efface** l'ancien) |
| `"a"` | ajouter à la fin |

### Texte

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("Bonjour\n")

with open("notes.txt", "r", encoding="utf-8") as f:
    lignes = f.read().splitlines()        # liste de lignes
```

### CSV (listes)

```python
import csv
donnees = [["Ignora", 14], ["Frostane", 21]]

with open("planetes.csv", "w", newline="", encoding="utf-8") as f:
    csv.writer(f).writerows(donnees)

with open("planetes.csv", "r", newline="", encoding="utf-8") as f:
    relu = list(csv.reader(f))            # tout revient en TEXTE
```

### JSON (dictionnaires)

```python
import json
cadeaux = [{"nom": "Cristal", "etat": "Neuf"}]

with open("cadeaux.json", "w", encoding="utf-8") as f:
    json.dump(cadeaux, f, ensure_ascii=False, indent=4)

with open("cadeaux.json", "r", encoding="utf-8") as f:
    cadeaux = json.load(f)                # revient dans la variable
```

`dump` = écrire, `load` = relire.

[⬆ Menu](#menu)
