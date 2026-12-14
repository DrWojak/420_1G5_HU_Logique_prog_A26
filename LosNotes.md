# Note finale : aide-mémoire détaillé

## Menu

| Je dois... | Aller à |
|---|---|
| Savoir quoi faire à l'examen | [Plan d'examen](#plan-dexamen) |
| Lire un organigramme | [Organigramme](#organigramme) |
| Écrire du pseudo-code | [Pseudo-code](#pseudo-code) |
| Réparer des erreurs | [Débogage](#débogage) |
| Conditions et boucles | [Bases](#bases) |
| Faire une fonction | [Fonctions](#fonctions) |
| Gérer des erreurs (try/except) | [Exceptions](#exceptions) |
| Valider une entrée | [Validation](#validation) |
| Listes et dictionnaires | [Listes et dictionnaires](#listes-et-dictionnaires) |
| Écrire des tests | [PyTest](#pytest) |
| hashlib, random, datetime | [Modules](#modules) |
| Fichiers txt, csv, json | [Fichiers](#fichiers) |
| Voir un programme complet | [Exemple complet](#exemple-complet) |

---

## Plan d'examen

Les examens 2023 et 2024 ont les mêmes 4 parties.

| Partie | Ce qu'on me demande | Premier geste |
|---|---|---|
| PyTest | Tester une fonction fournie, au moins 5 cas | Lire le `def` et le `return` |
| Pseudo-code | Écrire la logique en français | Trouver entrées, règles, sortie |
| Débogage | Réparer 5 erreurs et les expliquer | Lancer le code et lire l'erreur |
| Code Python | Programmer à partir d'un énoncé ou organigramme | Découper en blocs |

**Méthode pour n'importe quel problème :**
1. Lire l'énoncé au complet une fois.
2. Souligner les **entrées** (ce qu'on reçoit ou demande).
3. Souligner les **règles** (minimum, maximum, interdit, format).
4. Écrire la **sortie attendue**.
5. Découper : une tâche = une fonction.
6. Coder un bloc, le **tester**, passer au suivant.
7. Relire l'énoncé et cocher chaque exigence.

**Bloqué ?** Écrire les étapes en commentaires `#`, puis coder une ligne sous chaque commentaire. Passer à la partie suivante et revenir.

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

### Exemple inventé : l'entrée au navire

```mermaid
flowchart TD
    A([Début]) --> B[/Lire age/]
    B --> C{age entre 0 et 120 ?}
    C -- Non --> B
    C -- Oui --> D{age >= 18 ?}
    D -- Oui --> E[/Afficher Bienvenue/]
    D -- Non --> F[/Afficher Refusé/]
    E --> G([Fin])
    F --> G
```

### Traduire, étape par étape

1. Ovale `Début` : rien à écrire.
2. Parallélogramme `Lire age` : `input()`.
3. Premier losange : la flèche `Non` **remonte**, donc c'est une boucle `while`.
4. Deuxième losange : les deux flèches **descendent**, donc `if / else`.
5. Parallélogrammes `Afficher` : `print()`.

```python
age = int(input("Âge : "))
while age < 0 or age > 120:
    age = int(input("Âge : "))

if age >= 18:
    print("Bienvenue")
else:
    print("Refusé")
```

| Ce que je vois | Ce que j'écris |
|---|---|
| Flèche qui remonte | `while` |
| 2 chemins qui descendent | `if / else` |
| Losanges à la suite | `if / elif / else` |
| Compteur + flèche qui remonte | `for i in range(n)` |

[⬆ Menu](#menu)

---

## Pseudo-code

Le pseudo-code, c'est la logique en français, sans la syntaxe Python.

| Mot | Python |
|---|---|
| `LIRE x` | `x = input()` |
| `AFFICHER x` | `print(x)` |
| `x <- 5` | `x = 5` |
| `SI / SINON SI / SINON / FIN SI` | `if / elif / else` |
| `TANT QUE / FIN TANT QUE` | `while` |
| `POUR CHAQUE / FIN POUR` | `for` |
| `FONCTION / RETOURNER` | `def / return` |

### Exemple inventé : trouver le trésor le plus cher

**Énoncé :** à partir d'une liste `[nom, maudit, valeur]`, afficher les trésors non maudits et le plus cher d'entre eux.

**Analyse :** entrée = la liste. Règle = pas maudit. Sortie = les noms et le plus cher.

```text
DÉBUT
    tresors <- liste de [nom, maudit, valeur]
    bons <- liste vide
    meilleur <- AUCUN

    POUR CHAQUE tresor DANS tresors
        SI tresor n'est pas maudit ALORS
            AJOUTER tresor À bons
            SI meilleur = AUCUN OU valeur de tresor > valeur de meilleur ALORS
                meilleur <- tresor
            FIN SI
        FIN SI
    FIN POUR

    SI bons est vide ALORS
        AFFICHER "Aucun trésor"
    SINON
        AFFICHER les noms de bons
        AFFICHER nom de meilleur
    FIN SI
FIN
```

**La même chose en Python :**

```python
tresors = [["Perle", False, 50], ["Idole", True, 900], ["Couronne", False, 300]]
bons = []
meilleur = None

for nom, maudit, valeur in tresors:
    if not maudit:
        bons.append(nom)
        if meilleur is None or valeur > meilleur[1]:
            meilleur = [nom, valeur]

if not bons:
    print("Aucun trésor")
else:
    print(bons)          # ['Perle', 'Couronne']
    print(meilleur[0])   # Couronne
```

[⬆ Menu](#menu)

---

## Débogage

**Format demandé :**

```text
Mauvais code :
Bon code :
Explications :
```

### Méthode
1. Lancer le programme.
2. Lire la **dernière ligne** de l'erreur (le type), puis le **numéro de ligne**.
3. Corriger **une** erreur, relancer.
4. Quand ça ne plante plus, comparer le résultat avec l'énoncé : les erreurs de logique ne plantent pas.

### Exemple inventé avec 5 erreurs

Code défectueux :

```text
def moyenne(notes)
    total = 0
    for note in notes:
        total = note
    return total / len(note)

choix = input("Choix (1 ou 2) : ")
if choix = 1:
    print(moyenne([80, 90]))
```

| Mauvais code | Bon code | Explication |
|---|---|---|
| `def moyenne(notes)` | `def moyenne(notes):` | Il manque `:` |
| `total = note` | `total += note` | On écrasait au lieu d'additionner |
| `len(note)` | `len(notes)` | Mauvaise variable |
| `if choix = 1:` | `if choix == 1:` | `=` range, `==` compare |
| `input(...)` | `int(input(...))` | `input` donne du texte, `"1" != 1` |

### Chasse aux erreurs
- [ ] `:` après `if`, `elif`, `else`, `for`, `while`, `def`, `try`, `except`
- [ ] Indentation
- [ ] `=` contre `==`
- [ ] `int()` ou `float()` autour de `input()`
- [ ] `<` contre `<=` (la limite)
- [ ] `and` contre `or`
- [ ] Index : le premier est `0`, le dernier est `-1`
- [ ] `range(5)` s'arrête à 4
- [ ] `return` manquant ou placé dans la boucle
- [ ] Variable remise à zéro dans la boucle
- [ ] `while` qui ne change jamais
- [ ] `import` manquant

### Débogueur PyCharm
1. Cliquer dans la marge = point d'arrêt.
2. `Shift+F9` = lancer le débogage.
3. `F8` = ligne suivante, `F7` = entrer dans la fonction, `F9` = continuer.
4. Regarder les valeurs des variables à chaque ligne.

[⬆ Menu](#menu)

---

## Bases

### Entrées et sorties

```python
nom = input("Nom : ").strip()      # texte, sans espaces autour
age = int(input("Âge : "))         # entier
taille = float(input("Taille : ")) # décimal
print(f"{nom} a {age} ans")
print(f"{taille:.2f}")             # 2 décimales
```

### Conditions

```python
x = 10
if x > 10:
    print("grand")
elif x == 10:
    print("pile")
else:
    print("petit")

if 0 <= x <= 100:                  # entre 0 et 100 inclus
    print("valide")
if x in [1, 5, 10]:                # dans une liste
    print("trouvé")
```

| `and` | les deux vrais |
|---|---|
| `or` | au moins un vrai |
| `not` | inverse |

### Boucles

```python
for i in range(1, 6):              # 1 à 5
    print(i)

for i, fruit in enumerate(["kiwi", "poire"]):
    print(i, fruit)                # position et valeur

essais = 0
while essais < 3:
    essais += 1
    if essais == 2:
        break                      # sortir de la boucle
```

| Outil | Quand |
|---|---|
| `for` | je sais sur quoi ou combien de fois je boucle |
| `while` | je répète tant qu'une condition est vraie |
| `break` | sortir tout de suite |
| `continue` | sauter au prochain tour |

[⬆ Menu](#menu)

---

## Fonctions

```python
def prix_total(prix, rabais=0):    # rabais a une valeur par défaut
    total = prix - rabais
    return total

def main():
    a = prix_total(100)            # 100
    b = prix_total(100, 20)        # 80
    print(a, b)

if __name__ == "__main__":
    main()
```

| Terme | Sens |
|---|---|
| Paramètre | le nom entre parenthèses dans le `def` |
| Argument | la valeur envoyée à l'appel |
| `return` | renvoie une valeur et **quitte** la fonction |
| `print` | affiche seulement, ne renvoie rien |

**Retourner 2 valeurs :** `return a, b` puis `x, y = ma_fonction()`.

**Modules :** dans `outils.py` je mets mes fonctions, puis dans `main.py` : `from outils import ma_fonction` (sans `.py`). Le `if __name__ == "__main__":` empêche le programme de se lancer pendant un `import` (important pour PyTest).

[⬆ Menu](#menu)

---

## Exceptions

Une exception est une erreur **pendant l'exécution**. `try/except` évite le plantage.

### La forme complète

```python
try:
    nombre = int(input("Nombre : "))   # code risqué
    resultat = 100 / nombre
except ValueError:                     # pas un nombre
    print("Entre un nombre entier.")
except ZeroDivisionError:              # nombre = 0
    print("Pas de division par zéro.")
else:                                  # seulement s'il n'y a PAS d'erreur
    print(resultat)
finally:                               # TOUJOURS exécuté
    print("Terminé")
```

### Plusieurs types, message d'erreur, attrape-tout

```python
try:
    valeur = [1, 2][5]
except (IndexError, KeyError) as e:    # deux types ensemble
    print("Introuvable :", e)
except Exception as e:                 # tout le reste, TOUJOURS en dernier
    print(type(e).__name__, e)
```

### Lancer sa propre erreur

```python
def verifier_age(age):
    if age < 0:
        raise ValueError("Âge négatif")
    return age

try:
    verifier_age(-1)
except ValueError as e:
    print(e)
```

### Tous les types à connaître

| Exception | Arrive quand | Exemple qui la cause |
|---|---|---|
| `ValueError` | bon type, mauvaise valeur | `int("abc")` |
| `TypeError` | mauvais type | `"5" + 1` |
| `ZeroDivisionError` | division par zéro | `10 / 0` |
| `IndexError` | position hors de la liste | `[1, 2][5]` |
| `KeyError` | clé absente | `{"a": 1}["b"]` |
| `NameError` | nom inconnu | `print(inconnu)` |
| `AttributeError` | méthode inexistante | `"abc".append("d")` |
| `FileNotFoundError` | fichier absent | `open("rien.txt")` |
| `PermissionError` | accès refusé au fichier | écrire dans un fichier protégé |
| `json.JSONDecodeError` | JSON mal formé | `json.loads("{")` |
| `UnicodeDecodeError` | mauvais encodage | lire sans `encoding="utf-8"` |
| `ModuleNotFoundError` | module absent | `import rien` |
| `ImportError` | nom absent du module | `from math import rien` |
| `EOFError` | `input()` sans rien à lire | entrée fermée |
| `KeyboardInterrupt` | l'utilisateur fait `Ctrl+C` | arrêt manuel |
| `OverflowError` | résultat trop grand | `10.0 ** 1000` |
| `SyntaxError` | code mal écrit | `if x = 1:` |
| `IndentationError` | indentation incorrecte | bloc mal aligné |

`SyntaxError` et `IndentationError` se corrigent dans le code : un `try` dans le même fichier ne les attrape pas.

[⬆ Menu](#menu)

---

## Validation

### Entier dans un intervalle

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
        print(f"Entre {mini} et {maxi}.")
```

**Étapes :** boucle infinie → essayer de convertir → si ça rate, recommencer → si c'est dans les limites, `return` (sort de la boucle) → sinon, recommencer.

### Choix dans une liste

```python
def demander_choix(choix_permis):
    reponse = input("Choix : ").strip().lower()
    while reponse not in choix_permis:
        reponse = input("Choix : ").strip().lower()
    return reponse
```

### Un nom (examen 2023)

```python
def nom_est_valide(nom):
    if len(nom) < 3 or not nom[0].isupper():
        return False
    for c in nom:
        if not (c.isalpha() or c in " -'"):
            return False
    return True
```

| Méthode | Vrai si |
|---|---|
| `.isalpha()` | lettres seulement |
| `.isdigit()` | chiffres seulement |
| `.isupper()` | majuscules |
| `.isalnum()` | lettres ou chiffres |

[⬆ Menu](#menu)

---

## Listes et dictionnaires

### Liste

```python
l = ["a", "b", "c"]
l.append("d")          # ajouter à la fin
l.insert(0, "z")       # ajouter à une position
l[1] = "A"             # modifier
l.remove("b")          # enlever par valeur
dernier = l.pop()      # enlever et récupérer le dernier
del l[0]               # enlever par position
print(len(l), l[0], l[-1], "c" in l)
l.sort()               # trier
```

### Dictionnaire

```python
d = {"nom": "Luffy", "age": 19}
d["role"] = "capitaine"        # ajouter
d["age"] = 20                  # modifier
del d["role"]                  # supprimer
print(d["nom"])                # KeyError si absent
print(d.get("prime", 0))       # 0 si absent, pas d'erreur
for cle in d:
    print(cle)
for valeur in d.values():
    print(valeur)
for cle, valeur in d.items():
    print(cle, valeur)
```

### Liste 2D

```python
grille = [[1, 2, 3], [4, 5, 6]]
print(grille[1][2])            # 6 : ligne 1, colonne 2
for ligne in grille:
    for case in ligne:
        print(case)
```

### Liste de dictionnaires

```python
equipage = [
    {"nom": "Luffy", "prime": 3000, "blesse": False},
    {"nom": "Zoro", "prime": 1100, "blesse": True},
]
equipage.append({"nom": "Nami", "prime": 366, "blesse": False})

en_forme = []
total = 0
for membre in equipage:
    total += membre["prime"]
    if not membre["blesse"]:
        en_forme.append(membre["nom"])
print(en_forme, total)         # ['Luffy', 'Nami'] 4466
```

**Comment lire `equipage[0]["nom"]` :** la liste → le 1er dictionnaire → la valeur de la clé `nom`.

[⬆ Menu](#menu)

---

## PyTest

### Les étapes

1. Lire le `def` : ce qui **entre**.
2. Lire le `return` : ce qui **sort**.
3. Lire chaque `if` : ce sont les **cas** à tester.
4. Remplir le `parametrize`.
5. Lancer `pytest`.

### Exemple inventé

La fonction, dans `billet.py` :

```python
def prix_billet(age, membre):
    if age < 0:
        raise ValueError("Âge invalide")
    if age < 12:
        prix = 5
    elif age >= 65:
        prix = 8
    else:
        prix = 12
    if membre:
        prix -= 2
    return prix
```

**Plan de tests :**

| Cas | age | membre | attendu |
|---|---|---|---|
| Enfant | 6 | False | 5 |
| Limite enfant | 11 | False | 5 |
| Limite adulte | 12 | False | 12 |
| Juste avant aîné | 64 | False | 12 |
| Limite aîné | 65 | False | 8 |
| Membre | 30 | True | 10 |
| Erreur | -1 | False | `ValueError` |

Le test, dans `test_billet.py` :

```python
import pytest
from billet import prix_billet            # sans .py

@pytest.mark.parametrize("age, membre, prix_attendu", [
    (6, False, 5),
    (11, False, 5),
    (12, False, 12),
    (64, False, 12),
    (65, False, 8),
    (30, True, 10),
])
def test_prix_billet(age, membre, prix_attendu):
    assert prix_billet(age, membre) == prix_attendu

def test_age_negatif():
    with pytest.raises(ValueError):
        prix_billet(-1, False)
```

### Si la fonction retourne 2 choses

```text
noms, nombre = ma_fonction(entree)     un seul =  : ranger
assert noms == noms_attendus           deux ==    : comparer
assert nombre == nombre_attendu
```

| Piège | Correct |
|---|---|
| `from billet.py import` | `from billet import` |
| `[1]` pour un nombre | `1` |
| `[{}]` pour une liste vide | `[]` |
| `"parameterize"` | `parametrize` |

[⬆ Menu](#menu)

---

## Modules

### hashlib

```python
import hashlib
message = "Bonjour"
resultat = hashlib.sha256(message.encode()).hexdigest()
print(resultat)        # 64 caractères
```

Étapes : texte → `.encode()` (octets) → `sha256` → `.hexdigest()` (texte lisible). Un seul caractère différent donne un hash complètement différent.

### random

```python
import random
couleurs = ["rouge", "bleu", "vert"]
print(random.choice(couleurs))     # un au hasard
print(random.sample(couleurs, 2))  # deux différents
print(random.randint(1, 6))        # 1 à 6 inclus
print(random.random())             # 0 à 1
random.shuffle(couleurs)           # mélange la liste
```

### datetime

```python
from datetime import date, datetime

def demander_date():
    while True:
        texte = input("Date (JJ-MM-AAAA) : ")
        try:
            return datetime.strptime(texte, "%d-%m-%Y").date()
        except ValueError:
            print("Date invalide.")

def calculer_age(naissance):
    auj = date.today()
    pas_encore = (auj.month, auj.day) < (naissance.month, naissance.day)
    return auj.year - naissance.year - pas_encore

print(calculer_age(date(2000, 1, 1)))
```

`strptime` = texte → date. `strftime` = date → texte. `pas_encore` vaut 1 si l'anniversaire n'est pas passé cette année.

[⬆ Menu](#menu)

---

## Fichiers

| Mode | Effet |
|---|---|
| `"r"` | lire |
| `"w"` | écrire (**efface** l'ancien) |
| `"a"` | ajouter à la fin |

`with open(...)` ferme le fichier tout seul.

### Texte

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("Luffy\n")
with open("notes.txt", "a", encoding="utf-8") as f:
    f.write("Zoro\n")
with open("notes.txt", "r", encoding="utf-8") as f:
    noms = f.read().splitlines()
print(noms)            # ['Luffy', 'Zoro']
```

### CSV (listes)

```python
import csv
donnees = [["nom", "prime"], ["Luffy", 3000]]

with open("primes.csv", "w", newline="", encoding="utf-8") as f:
    csv.writer(f).writerows(donnees)

with open("primes.csv", "r", newline="", encoding="utf-8") as f:
    lignes = list(csv.reader(f))

for nom, prime in lignes[1:]:          # sauter l'en-tête
    print(nom, int(prime))             # tout revient en TEXTE
```

### JSON (dictionnaires)

```python
import json

def sauvegarder(donnees, chemin):
    with open(chemin, "w", encoding="utf-8") as f:
        json.dump(donnees, f, ensure_ascii=False, indent=4)

def charger(chemin):
    try:
        with open(chemin, "r", encoding="utf-8") as f:
            return json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):
        return []

sauvegarder([{"nom": "Luffy"}], "equipage.json")
print(charger("equipage.json"))
```

`dump` = écrire dans le fichier. `load` = relire dans une variable.

[⬆ Menu](#menu)

---

## Exemple complet

**Énoncé inventé :** demander des trésors (nom et valeur) jusqu'à un nom vide, les sauvegarder en JSON, afficher le plus cher.

**Découpage :** 1) demander la valeur, 2) collecter, 3) trouver le plus cher, 4) sauvegarder.

```python
import json

def demander_valeur():
    while True:
        try:
            valeur = int(input("Valeur : "))
        except ValueError:
            print("Nombre entier.")
            continue
        if valeur > 0:
            return valeur
        print("Doit être positif.")

def collecter():
    tresors = []
    while True:
        nom = input("Nom (vide pour finir) : ").strip()
        if nom == "":
            return tresors
        tresors.append({"nom": nom, "valeur": demander_valeur()})

def plus_cher(tresors):
    if not tresors:
        return None
    meilleur = tresors[0]
    for tresor in tresors:
        if tresor["valeur"] > meilleur["valeur"]:
            meilleur = tresor
    return meilleur

def main():
    tresors = collecter()
    with open("tresors.json", "w", encoding="utf-8") as f:
        json.dump(tresors, f, ensure_ascii=False, indent=4)
    meilleur = plus_cher(tresors)
    if meilleur is None:
        print("Aucun trésor.")
    else:
        print(f"Le plus cher : {meilleur['nom']}")

if __name__ == "__main__":
    main()
```

[⬆ Menu](#menu)
