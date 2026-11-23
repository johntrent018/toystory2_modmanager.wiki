# Guide technique complet — Gestionnaire de mods Toy Story 2 PC (version 1.5.4)

> **Sommaire**
> - Partie 0 : les notions de base (Python, Tkinter) dont tout le reste dépend.
> - Partie 1 : la vue d'ensemble (l'architecture : qui fait quoi et pourquoi).
> - Partie 2 : le cycle de vie de l'application (ce qui se passe quand on la lance, quand on clique…).
> - Partie 3 : **chaque fichier, bloc par bloc**, dans un ordre logique (des plus simples aux plus complexes).
> - Partie 4 : **le catalogue des difficultés techniques** : « pourquoi on a dû coder comme ça et pas autrement ».
> - Partie 5 : **recettes** pour modifier l'appli (ajouter une langue, une catégorie de ressource, un réglage…).
> - Partie 6 : méthode de débogage, tests, et conseils pour la suite.
>
> **Convention :** quand je cite du code, c'est le code réel de la version 1.5.4. Les numéros de lignes ne sont pas
> donnés (ils changent à chaque modification) : on repère le code par le **nom du fichier** et le **nom de la
> fonction**.

---

# PARTIE 0 — Les notions de base

## 0.1 Ce qu'est cette application, en une phrase

Une fenêtre (Tkinter) qui permet de **créer, importer, exporter, activer et désactiver des « mods »** pour Toy Story 2
PC. Un mod est une archive `.zip` contenant des fichiers de remplacement (niveaux `.ngn`, écrans…) ; **activer** un mod =
copier ses fichiers dans le dossier du jeu (en gardant une sauvegarde de l'original) ; **désactiver** = remettre
l'original.

## 0.2 Python : les notions utilisées partout

Python lit un fichier de haut en bas. Il exécute chaque ligne dans l'ordre. Voici les notions qu'on rencontre sans
arrêt. Je les explique **une fois ici** ; ensuite je dis simplement « voir 0.2.x ».

### 0.2.1 Modules et `import`
Un fichier `.py` s'appelle un **module**. Pour utiliser ce qui est écrit dans un autre module, on l'**importe** :
```python
import json                          # on prend tout le module json ; on écrira json.loads(...)
from pathlib import Path             # on prend seulement l'outil "Path" ; on écrira Path(...)
from app.event_bus import EventBus   # "app.event_bus" = le fichier app/event_bus.py ; on prend la classe EventBus
```
- Le point dans `app.event_bus` représente les **dossiers** : `app/event_bus.py`.
- Le dossier `app/` contient des fichiers vides `__init__.py` : ils disent à Python « ce dossier est un *package*
  (un dossier de modules importables) ». Sans eux, `from app.event_bus import …` ne marcherait pas de façon fiable.
- **Pourquoi autant de petits fichiers ?** Pour que chaque fichier ait *une seule responsabilité* : quand tu cherches
  « où est gérée la langue ? », tu ouvres `language_manager.py`. C'est de l'organisation, pas de la magie.

### 0.2.2 `from __future__ import annotations` (première ligne de presque tous les fichiers)
Les **annotations de type** (voir 0.2.3) comme `def f(x: int) -> str:` sont évaluées par Python au moment où il lit la
définition. Cette ligne dit à Python : « ne les évalue pas tout de suite, garde-les comme du texte ». Conséquences
utiles : on peut écrire `Path | None` (« un Path ou rien ») et se référer à une classe **avant** qu'elle soit définie,
sans erreur. C'est une ligne de confort et de compatibilité ; elle ne change rien au comportement de l'application.

### 0.2.3 Annotations de type (« type hints »)
```python
def get_path(self) -> Path | None:        # "cette fonction renvoie un Path, ou None"
def set(self, key: str, value: Any) -> None:   # "key est un texte (str), value peut être n'importe quoi, ne renvoie rien"
```
Elles **ne font rien à l'exécution** : Python ne vérifie pas. Elles servent à (1) toi, pour comprendre ce qu'une
fonction attend ; (2) les éditeurs de code, qui te soufflent des erreurs. Vocabulaire :
- `str` = texte, `int` = entier, `bool` = vrai/faux, `bytes` = suite d'octets bruts (le contenu brut d'un fichier).
- `list[str]` = liste de textes ; `dict[str, int]` = dictionnaire clé-texte → valeur-entier ; `tuple[int, int]` = paire.
- `X | None` = « soit X, soit `None` » (`None` = « rien », l'absence de valeur).
- `Any` = n'importe quoi ; `Callable[..., None]` = « une fonction qui ne renvoie rien » (on peut la stocker et l'appeler plus tard).

### 0.2.4 Classes, `self`, `__init__`, méthodes
Une **classe** est un moule pour fabriquer des **objets** qui regroupent des données et des fonctions.
```python
class Preferences:
    def __init__(self, file_path):   # "constructeur" : appelée automatiquement quand on écrit Preferences(...)
        self._file = file_path       # on range des données DANS l'objet
    def get(self, key):              # une "méthode" : fonction qui appartient à l'objet
        return self._data.get(key)
```
- `self` = « cet objet-ci ». Python l'ajoute automatiquement quand tu écris `preferences.get("x")` : en réalité il appelle
  `Preferences.get(preferences, "x")`. C'est pour ça que toutes les méthodes ont `self` en premier paramètre.
- Un underscore devant un nom (`self._file`, `_load`) est une **convention** : « usage interne, n'y touche pas de l'extérieur ».
  Python ne l'interdit pas ; c'est un panneau « privé » entre développeurs.
- Une classe peut **hériter** d'une autre : `class ModListTab(ttk.Frame):` = « un ModListTab *est* un Frame ttk, avec en plus
  mes ajouts ». `super().__init__(parent)` appelle le constructeur de la classe mère pour qu'elle s'initialise.

### 0.2.5 Décorateurs : `@property`, `@staticmethod`, `@classmethod`, `@dataclass`
Un **décorateur** (ligne commençant par `@`) modifie la fonction/classe située juste dessous.
- `@property` : transforme une méthode en **attribut en lecture**. `mod.name` (sans parenthèses) exécute en réalité une fonction.
  Avantage : on peut calculer la valeur à la volée tout en gardant une écriture simple.
- `@staticmethod` : méthode qui n'a **pas besoin de `self`** (elle n'utilise aucune donnée de l'objet). On la range dans la
  classe pour la cohérence, mais c'est une fonction ordinaire.
- `@classmethod` : méthode qui reçoit **la classe** (`cls`) au lieu de l'objet. Sert aux « usines » : `Mod.from_json(...)` fabrique un `Mod`.
- `@dataclass` : fabrique **automatiquement** `__init__`, l'affichage, la comparaison, à partir de la liste des champs.
  `@dataclass(frozen=True)` = objet **figé** (on ne peut plus modifier ses champs ; il devient aussi utilisable comme clé de dictionnaire).
  `@dataclass(order=True)` = on peut trier les objets (comparaison champ par champ).

### 0.2.6 Exceptions : `try / except / raise / finally`
Une **exception** est une « alerte d'erreur » qui remonte les fonctions jusqu'à ce que quelqu'un l'attrape.
```python
try:
    contenu = fichier.read_text()      # peut échouer (fichier absent...)
except OSError as err:                 # "si ça a échoué avec une erreur système, fais ceci"
    contenu = ""                       # plan B
```
- `raise ModError("clé")` **déclenche** une exception volontairement.
- `raise ModError(...) from err` : « cette erreur est causée par err » (utile pour le diagnostic).
- `finally:` : bloc exécuté **dans tous les cas** (succès ou erreur), pour nettoyer.
- `OSError` = erreur du système (fichier introuvable, disque plein, accès refusé). `KeyError` = clé absente d'un dictionnaire.
  `ValueError` = valeur invalide (ex. JSON mal formé). `TypeError`, `AttributeError` = mauvaise utilisation d'un objet.

### 0.2.7 `with` (gestionnaire de contexte)
```python
with zipfile.ZipFile(chemin) as archive:   # ouvre l'archive ; la FERME automatiquement à la sortie du bloc, même en cas d'erreur
    ...
```
C'est la manière correcte d'ouvrir un fichier : sans `with`, on risquerait d'oublier de le fermer (et Windows refuse alors
de le supprimer/renommer).

### 0.2.8 `lambda` et le piège de la « capture tardive »
`lambda e: print(e)` est une **mini-fonction sans nom** écrite sur une ligne. On l'utilise pour donner un petit morceau de
code à exécuter plus tard (quand on clique). Piège important :
```python
for index in range(3):
    bouton.bind("<Button-1>", lambda e: print(index))   # ❌ toutes affichent 2 : "index" est lu AU MOMENT du clic
    bouton.bind("<Button-1>", lambda e, i=index: print(i))  # ✅ "i=index" FIGE la valeur à la création
```
Tu verras partout `lambda _e, mod_id=mod.mod_id: ...` : le `mod_id=mod.mod_id` est cette astuce de **valeur par défaut** pour
figer la valeur de la boucle. `_e` (avec underscore) = « paramètre reçu mais jamais utilisé ».

### 0.2.9 `*args` et `**kwargs`
`def f(**payload)` = « accepte n'importe quels arguments **nommés** et mets-les dans un dictionnaire `payload` ».
`f(**dico)` fait l'inverse : « déplie le dictionnaire en arguments nommés ». C'est la base du système d'événements (3.4).
`**_` = « accepte-les tous mais ignore-les ».

### 0.2.10 Compréhensions, `sorted`, `sum`, `any`, `next`, `zip`, `enumerate`
- `[x*2 for x in liste]` : **compréhension de liste** = construire une liste en une ligne. Avec `{...}` on construit un dict ou un set.
- `sorted(liste, key=fonction)` : liste triée ; `key` dit *selon quoi* trier.
- `sum(1 for m in mods if condition)` : compte combien de fois la condition est vraie.
- `any(...)` / `all(...)` : « au moins un » / « tous » éléments vérifient la condition.
- `next(iterateur, defaut)` : premier élément qui correspond, ou `defaut`.
- `zip(a, b)` : parcourt deux listes en parallèle ; `enumerate(liste, start=1)` : donne (numéro, élément).

### 0.2.11 f-strings
`f"images/{i:02d}{suffixe}"` : texte où `{...}` est remplacé par la valeur. `:02d` = entier sur 2 chiffres avec zéro devant (`07`).

### 0.2.12 `pathlib.Path` (manipuler les chemins de fichiers)
`Path("a/b") / "c.txt"` → `a/b/c.txt` (l'opérateur `/` **joint** des morceaux de chemin, correctement sous Windows). Méthodes courantes :
`.exists()`, `.is_file()`, `.is_dir()`, `.read_text()`, `.write_text()`, `.read_bytes()`, `.write_bytes()`, `.mkdir(parents=True, exist_ok=True)`
(crée le dossier et ses parents sans erreur s'il existe), `.unlink(missing_ok=True)` (supprime un fichier), `.glob("*.zip")`
(liste les fichiers correspondants), `.name` (nom du fichier), `.stem` (nom sans extension), `.suffix` (extension avec le point),
`.parent` (dossier parent), `.as_posix()` (chemin avec `/`), `.resolve()` (chemin absolu « propre »).
**Pourquoi `Path` plutôt que des textes ?** Windows utilise `\`, d'autres systèmes `/` ; `Path` gère la différence.

### 0.2.13 Les modules de la bibliothèque standard utilisés
| Module | À quoi il sert ici |
|---|---|
| `json` | Lire/écrire les fichiers `.json` (`json.loads(texte)` → objets Python ; `json.dumps(objet)` → texte) |
| `zipfile` | Lire/écrire les archives `.zip` des mods |
| `shutil` | Copier des fichiers (`copyfile`, `copyfileobj`) |
| `os` | `os.replace(a, b)` : **renomme** a en b en écrasant b d'un seul geste (opération « atomique ») |
| `tempfile` | Trouver le dossier temporaire du système |
| `re` | Expressions régulières (reconnaître des motifs dans du texte) |
| `unicodedata` | Enlever les accents (`é` → `e`) pour fabriquer les identifiants |
| `io.BytesIO` | Faire passer des octets en mémoire pour un « faux fichier » |
| `sys` | Infos sur Python/le système (`sys.platform`, `sys.frozen`, `sys._MEIPASS`) |
| `dataclasses`, `typing`, `functools`, `weakref`, `collections` | Outils de structure (voir quand ils apparaissent) |
| `webbrowser` | Ouvrir un lien dans le navigateur |
| `tkinter` | L'interface graphique (voir 0.3) |
| `PIL` (Pillow, **dépendance externe**) | Manipuler les images (lire un PNG, rogner, dessiner les icônes) |

## 0.3 Tkinter : les notions indispensables

**Tkinter** est la bibliothèque graphique fournie avec Python. Elle pilote **Tk**, une boîte à outils graphique ancienne mais
stable. Tout est construit avec des **widgets** (« composants ») : fenêtre, bouton, zone de texte, liste, etc.

### 0.3.1 La boucle d'événements (`mainloop`)
Une fenêtre graphique n'est pas un script qui s'exécute puis se termine. Après avoir construit la fenêtre, on appelle
`root.mainloop()` : Python **entre dans une boucle infinie** qui attend les événements (clic, touche, mouvement de souris,
fermeture…) et appelle la fonction prévue pour chacun. Le programme « vit » dans cette boucle. Conséquence capitale :
**une fonction appelée par un événement doit se terminer vite**, car tant qu'elle tourne, la fenêtre est figée
(Windows écrit alors « Ne répond pas »). C'est exactement ce qui est arrivé avec le ralentissement du changement de
langue (voir 4.12).

### 0.3.2 `tk` contre `ttk`
- `tkinter` (importé `as tk`) : widgets **classiques** (`tk.Label`, `tk.Frame`, `tk.Text`, `tk.Canvas`, `tk.Listbox`…). Look un peu
  ancien, mais très personnalisables (couleurs, curseur…).
- `tkinter.ttk` : widgets **thématiques** (`ttk.Button`, `ttk.Frame`, `ttk.Label`, `ttk.Notebook`, `ttk.Combobox`, `ttk.Entry`…) qui
  reprennent le style natif de Windows (boutons modernes). Ils se personnalisent via des **styles**.
- **Pourquoi mélanger ?** On prend `ttk` quand l'apparence native compte (boutons, onglets, listes déroulantes) et `tk` quand on a
  besoin de contrôle fin (couleur de fond d'une ligne sélectionnée, dessin libre sur un `Canvas`, `Text` avec liens).

### 0.3.3 Les trois gestionnaires de placement (« geometry managers »)
Un widget créé n'apparaît pas tant qu'on ne le **place**. Trois façons, qu'on ne mélange pas dans un même conteneur
(sauf cas particulier) :
1. **`pack`** : empile les widgets les uns après les autres dans un côté (`side="left"` = les uns à droite des autres).
   Options : `fill="x"` (s'étire en largeur), `expand=True` (prend l'espace restant), `padx/pady` (marges), `anchor` (alignement).
2. **`grid`** : tableau (lignes `row`, colonnes `column`). `sticky="nsew"` colle aux 4 bords (n=nord, s=sud, e=est, w=ouest).
   `rowspan/columnspan` : la cellule couvre plusieurs lignes/colonnes. `columnconfigure(0, weight=1)` : cette colonne se
   **répartit l'espace en plus** (le « poids »). `minsize` : taille minimale.
3. **`place`** : position **exacte** en pixels (`x=…, y=…`). Utilisé pour le marqueur d'insertion qui doit se
   positionner au pixel près par-dessus la liste.

`widget.pack_forget()` / `grid_remove()` : retire le widget de l'affichage (sans le détruire).
`widget.destroy()` : le détruit définitivement.

### 0.3.4 Variables Tk et `trace_add`
`tk.StringVar()` est une « boîte » à texte liée à un widget (un champ `Entry` écrit dedans, et réciproquement).
`variable.get()` lit, `variable.set("…")` écrit. `variable.trace_add("write", fonction)` appelle `fonction` à **chaque
modification** : c'est comme ça que la barre de recherche filtre pendant la frappe.

### 0.3.5 Callbacks : `command=`, `bind`, `after`
- `ttk.Button(..., command=self._on_save)` : au clic, Tkinter appelle `self._on_save()` (sans argument).
- `widget.bind("<Button-1>", fonction)` : lie un **événement** (clic gauche) à une fonction, qui reçoit un objet `event`
  (coordonnées `event.x`, `event.y_root`…). Séquences vues : `<Button-1>` clic, `<Double-Button-1>` double-clic,
  `<B1-Motion>` déplacement bouton enfoncé, `<ButtonRelease-1>` relâchement, `<Configure>` taille changée, `<Enter>/<Leave>`
  la souris entre/sort, `<<ComboboxSelected>>` (événement « virtuel ») une valeur a été choisie, `<<NotebookTabChanged>>` onglet changé.
- `widget.after(60, fonction)` : exécute `fonction` **dans 60 ms** (sans bloquer). `after_idle(f)` : dès que la boucle est libre.

### 0.3.5 bis — Les options de widgets
`cursor="hand2"` (forme du curseur), `state="disabled"`/`"readonly"`, `foreground=`/`background=` (couleurs), `wraplength=`
(largeur de retour à la ligne d'un texte), `font=`, `image=`, `padding=`, `highlightthickness` (épaisseur du liseré), `width`/`height`.

### 0.3.6 Les images Tk et le ramasse-miettes (piège n°1 de Tkinter)
Quand on met une image dans un widget (`label.configure(image=photo)`), Tk n'en garde **pas** une copie « propriétaire »
côté Python : si la variable `photo` est détruite (ramasse-miettes de Python), **l'image disparaît** de l'écran. Il faut
donc **garder une référence** (`self._photo = photo`). Tu verras ces références partout (`self._thumb_refs`, `self._photo`…) ;
sans elles, les images deviennent blanches.

### 0.3.7 Notions de géométrie
`winfo_width()/winfo_height()` : taille réelle actuelle ; `winfo_reqwidth()/reqheight()` : taille **demandée** par le widget ;
`winfo_x()/winfo_y()` : position dans le parent ; `winfo_rootx()/rooty()` : position sur l'**écran** ; `event.x_root/y_root` : position
de la souris sur l'écran. `update_idletasks()` : force Tk à terminer les calculs d'affichage en attente.

---

# PARTIE 1 — La vue d'ensemble : l'architecture

## 1.1 L'arbre des fichiers

```
ts2_modmanager/
├── main.py                      ← le point d'entrée : c'est lui qu'on lance (python main.py)
├── requirements.txt             ← les dépendances à installer (Pillow)
├── README.md
├── assets/
│   ├── game_resources.json      ← la table "nom dans l'interface" → "fichier du jeu" (maintenue par toi)
│   ├── cursors/                 ← curseurs main ouverte / poing fermé (.cur)
│   └── ts2_manager.ico / .png   ← (à ajouter par toi) l'icône de la fenêtre
├── lang/
│   ├── fr_FR.json               ← tous les textes de l'interface en français
│   └── en_GB.json               ← … en anglais britannique
└── app/
    ├── app_info.py              ← version, auteur, liens (onglet « À propos »)
    ├── app_paths.py             ← où se trouvent les fichiers (compatible PyInstaller)
    ├── event_bus.py             ← le « haut-parleur » : les composants se préviennent par événements
    ├── preferences.py           ← lecture/écriture de preferences.json
    ├── language_manager.py      ← traductions + langue préférée
    ├── game_path_manager.py     ← validation et mémorisation du dossier du jeu
    ├── models/                  ← la LOGIQUE MÉTIER (aucun import de Tkinter ici)
    │   ├── errors.py            ← ModError : l'erreur « traduisible »
    │   ├── file_source.py       ← d'où vient un fichier du formulaire (disque, archive, mémoire)
    │   ├── resource_table.py    ← lit game_resources.json ; ResourceId, Resource
    │   ├── mod.py               ← la classe Mod, ModTexts, slugify, make_mod_id
    │   ├── logo.py              ← rognage de l'icône d'un mod
    │   ├── mod_repository.py    ← lire/valider/créer/modifier/importer/exporter/supprimer les archives
    │   └── mod_activator.py     ← activer/désactiver : copier dans le jeu + sauvegardes
    ├── controllers/             ← les INTERMÉDIAIRES entre vues et modèles
    │   ├── settings_controller.py
    │   ├── mod_list_controller.py
    │   └── create_mod_controller.py
    └── views/                   ← l'AFFICHAGE (tout Tkinter est ici)
        ├── main_window.py       ← assemble les 5 onglets
        ├── mod_list_tab.py      ← onglet « Liste des mods »
        ├── create_mod_tab.py    ← onglet « Créer un mod » (et modification)
        ├── settings_tab.py      ← onglet « Paramètres »
        ├── help_tab.py          ← onglet « Aide »
        ├── about_tab.py         ← onglet « À propos »
        ├── resource_panel.py    ← sous-onglet « Niveaux » / « Écrans »…
        ├── resource_labels.py   ← noms lisibles des ressources
        ├── image_strip.py       ← bande de miniatures glissables
        ├── image_viewer.py      ← fenêtre d'agrandissement d'une image
        ├── crop_dialog.py       ← fenêtre de rognage de l'icône
        ├── widgets.py           ← petits composants réutilisables
        ├── icons.py             ← icônes dessinées par code
        ├── cursors.py           ← chargement des curseurs
        └── app_icon.py          ← icône de la fenêtre
```
Et, **à côté de l'application** (créés au fil de l'usage, jamais livrés) :
```
mods/                            ← dossier des mods, à garder à côté de l'appli
├── <nom>_<auteur>.zip           ← un mod = une archive
├── active_mods.json             ← la liste des mods actifs
├── mod_order.json               ← l'ordre d'affichage choisi (glisser-déposer)
└── _vanilla/                    ← sauvegardes des fichiers d'origine du jeu
    ├── levels/3.ngn
    └── screens/loading.ngn …
preferences.json                 ← langue, dossier du jeu
```

## 1.2 Le pattern MVC (Modèle – Vue – Contrôleur), expliqué par une métaphore

Imagine un restaurant :

| Couche | Dans le restaurant | Dans l'appli | Règle d'or |
|---|---|---|---|
| **Modèle** (`models/`) | **La cuisine** : on y fait la vraie cuisine (lire un zip, copier un fichier) | Les règles et les opérations sur les données | **Ne connaît rien de l'écran.** On pourrait l'utiliser dans un programme sans fenêtre (c'est exactement ce que font mes tests). |
| **Vue** (`views/`) | **La salle** : ce que voit le client (assiettes, décor) | Les fenêtres, boutons, listes | **Ne décide rien.** Elle affiche et transmet les clics. |
| **Contrôleur** (`controllers/`) | **Le serveur** : il prend la commande du client, la transmet à la cuisine, rapporte le plat | Reçoit « l'utilisateur a cliqué Activer », appelle le modèle, renvoie « OK » ou un message d'erreur | Traduit les erreurs en texte lisible. |

**Pourquoi cette séparation (et pourquoi c'était dans ta consigne de départ) ?**
1. **On peut modifier l'apparence sans risquer de casser la logique** (et inversement).
2. **On peut tester la logique sans fenêtre** — j'ai pu vérifier l'activation/désactivation sur des centaines de cas sans jamais ouvrir Tkinter.
3. **On s'y retrouve** : un bug d'affichage → `views/`. Un bug « le fichier n'a pas été copié » → `models/`.

> **Le piège à éviter :** mettre du code métier (copier un fichier, décider d'un conflit) dans un bouton. Dans ce
> projet, un bouton ne fait qu'appeler **une méthode du contrôleur**. Tu le verras dans chaque `_on_...` de `views/`.

## 1.3 Le bus d'événements (pattern « Observer »)

**Le problème :** quand on active un mod, plusieurs choses doivent se mettre à jour (la pastille de la liste, le texte du
bouton…) alors que le code qui active ne doit **pas** connaître ces éléments d'affichage. Et quand on change de langue,
tous les onglets doivent se reconstruire.

**La solution :** un **haut-parleur central** (`EventBus`). Les composants s'y **abonnent** (« préviens-moi quand
`MOD_STATE_CHANGED` arrive ») et d'autres **publient** (« j'annonce `MOD_STATE_CHANGED` »). Celui qui publie ne sait pas
qui écoute ; celui qui écoute ne sait pas qui a publié. C'est ce qu'on appelle le **couplage faible**.

Liste complète des événements (dans `event_bus.py`, classe `Events`) :

| Événement | Qui publie | Qui écoute | Pourquoi |
|---|---|---|---|
| `MODS_CHANGED` | contrôleurs (après création, import, suppression) | `ModListTab` | recharger la liste depuis le disque |
| `MOD_STATE_CHANGED` | `ModActivator` | `ModListTab` | repeindre les pastilles, mettre à jour le bouton |
| `GAME_PATH_CHANGED` | `GamePath_Manager` | `ModListTab`, `SettingsTab` | griser/dégriser « Activer », afficher « valide » |
| `MOD_DELETED` | `ModListController` | `CreateModController` | si on supprime le mod en cours d'édition, annuler l'édition |
| `LANGUAGE_CHANGED` | `LanguageManager` | `MainWindow`, `CreateModController` | reconstruire l'interface ; réinitialiser le formulaire |
| `EDIT_MOD_REQUESTED` | `ModListController` (clic sur le crayon) | `CreateModController` | précharger le formulaire avec le mod |
| `EDIT_STATE_CHANGED` | `CreateModController` | `CreateModTab`, `MainWindow` | remplir/vider les champs ; basculer sur l'onglet |

## 1.4 Les données sur disque et leurs formats

### 1.4.1 Une archive de mod (`mods/xxx.zip`)
Un fichier zip (qu'on peut ouvrir avec n'importe quel logiciel d'archives) contenant :
```
mod.json                     ← les métadonnées (voir ci-dessous)
i18n/fr_FR.json              ← nom / description / avertissement en français
i18n/en_GB.json              ← … en anglais (facultatif ; autant de langues qu'on veut)
images/photo1.png …          ← les images de la galerie (noms d'origine)
images/_logo.png             ← l'icône carrée du mod (facultative)
levels/level4.ngn            ← les NGN de niveaux (nommés levelN.ngn dans l'archive)
screens/loading.ngn          ← les écrans (et plus tard bgm/…, sfx/…, cutscenes/…)
```
`mod.json` :
```json
{
  "schema_version": 2,
  "default_language": "fr_FR",
  "author": "John Trent",
  "version": "1.0",
  "images": ["images/photo1.png", "images/photo2.png"],   // dans l'ORDRE d'affichage
  "logo": "images/_logo.png",                              // facultatif
  "levels": { "4": "levels/level4.ngn" },
  "resources": { "screens": { "loading": "screens/loading.ngn" } }   // facultatif
}
```
**Pourquoi un zip ?** Pour qu'un mod soit **un seul fichier** facile à partager (Discord…) et à importer.
**Pourquoi un `mod.json` ?** C'est la « fiche d'identité » du mod : l'appli n'a pas à deviner ce que contient l'archive.
**Pourquoi les textes sont dans `i18n/` et pas dans `mod.json` ?** Pour pouvoir **traduire** un mod sans toucher à ses données techniques.

### 1.4.2 La table des ressources (`assets/game_resources.json`)
Relie un **nom d'interface** à un **fichier du jeu**. Exemple : `"levels" → "3" → "data/level06/level.ngn"` signifie « le niveau 3 de
l'interface est le fichier `data/level06/level.ngn` du jeu » (les développeurs d'origine ont inversé 3 et 6, d'où cette table). Les objets
imbriqués sont des **dossiers** (`bgm` → `levels` → `1`), les textes finaux sont les **chemins** relatifs à la racine du jeu.

### 1.4.3 Les petits fichiers d'état
- `preferences.json` : `{"language": "fr_FR", "game_path": "C:/…/ToyStory2"}`.
- `mods/active_mods.json` : `{"active": ["mod-un_johntrent018", "mod-deux_alex"]}` — les **identifiants** des mods actifs.
- `mods/mod_order.json` : `{"order": ["id1", "id2", …]}` — l'ordre choisi par glisser-déposer.
- `mods/_vanilla/…` : les originaux sauvegardés (voir 3.x `mod_activator.py`).

### 1.4.4 L'identifiant d'un mod
`make_mod_id(nom, auteur)` = `slug(nom)_slug(auteur)` (ex. « Murs rouges » + « John Trent » → `murs-rouges_johntrent018`). C'est à la fois :
l'**identité** du mod (deux mods de même nom et même auteur = doublon), le **nom du fichier zip**, et la **clé** dans `active_mods.json`
et `mod_order.json`. Le *slug* = texte en minuscules, sans accents, avec des tirets (voir `slugify`).

## 1.5 Règles de dépendance (qui a le droit d'importer qui)

```
views  →  controllers  →  models
   ↘            ↘            ↘
        (event_bus, language_manager, preferences, game_path_manager, app_paths)
```
- Un **modèle** n'importe **jamais** une vue ni Tkinter (vérifie : `grep tkinter app/models` ne renvoie rien).
- Une **vue** peut importer des modèles *pour leurs types* (ex. `Mod` pour annoter) mais **n'appelle** que des contrôleurs pour agir.
- Les contrôleurs n'importent pas de vues.

## 1.6 Le dictionnaire des mots du projet

| Mot | Sens |
|---|---|
| **Mod** | Une archive zip + ses données (nom, auteur, ressources…) |
| **Ressource** | Un fichier du jeu remplaçable (un niveau, un écran, une musique…), identifié par `ResourceId(catégorie, clé)` |
| **Catégorie** | Un « dossier » du JSON de ressources : `levels`, `screens`, `bgm/levels`… |
| **Vanilla** | L'original, non modifié (« vanille » = nature) |
| **Slug** | Version « propre » d'un texte pour un nom de fichier |
| **Actif** | Les fichiers du mod sont actuellement installés dans le jeu |
| **Staging** | Étape où on copie sous un nom temporaire avant de mettre en place |
| **Payload** | Les données qui accompagnent un événement |
| **Callback** | Une fonction qu'on donne à quelqu'un pour qu'il l'appelle plus tard |

---

# PARTIE 2 — Le cycle de vie : ce qui se passe, dans l'ordre

## 2.1 Au démarrage (`python main.py`)

1. Python lance `main.py` et appelle `main()`.
2. `get_app_dir()` détermine **le dossier où l'appli range ses données** (à côté de `main.py`, ou à côté du `.exe`).
3. On crée les **services partagés** : `EventBus` (le haut-parleur), `Preferences` (lit `preferences.json`), `LanguageManager`
   (choisit la langue d'après les préférences, charge `lang/xx.json`), `GamePath_Manager` (connaît le dossier du jeu).
4. On crée les **modèles** : `ModRepository` (crée `mods/` et `mods/_vanilla/` s'ils n'existent pas, migre les anciennes sauvegardes),
   `ModActivator`.
5. On crée les **contrôleurs** en leur donnant ce dont ils ont besoin (c'est l'**injection de dépendances** : on leur *passe* le
   dépôt, le bus… au lieu qu'ils les fabriquent eux-mêmes ; ça rend tout testable et remplaçable).
   `ModListController` lit déjà la liste des mods. `CreateModController` s'abonne aux événements du bus.
6. On crée la fenêtre : `tk.Tk()`, on applique l'icône, on construit `MainWindow` (qui construit les 5 onglets).
7. `root.mainloop()` : la boucle d'événements démarre ; l'appli attend l'utilisateur.

## 2.2 Quand on clique « Activer » sur un mod

1. **Vue** (`ModListTab._on_toggle`) : récupère le mod sélectionné, appelle `controller.toggle(mod, self._confirm_conflicts)`.
   (On passe **une fonction** `_confirm_conflicts` pour que le contrôleur puisse demander « oui/non » à l'utilisateur sans connaître Tkinter.)
2. **Contrôleur** (`ModListController.toggle`) : le mod est-il déjà actif ? Si oui → `activator.deactivate`. Sinon : cherche les **conflits**
   (autres mods actifs touchant les mêmes ressources). S'il y en a, appelle la fonction de confirmation ; si « non », on s'arrête ;
   si « oui », on **désactive** ces mods. Puis `activator.activate(mod)`.
3. **Modèle** (`ModActivator`) : vérifie tout (`_preflight`), **sauvegarde** les originaux (`_backup_if_needed`), copie les fichiers du zip
   sous un nom **temporaire** à côté de leur destination (« staging »), puis **renomme** tous les temporaires d'un coup
   (`os.replace`), enfin met à jour `active_mods.json` et publie `MOD_STATE_CHANGED`.
4. **Vue** : reçoit `MOD_STATE_CHANGED` → repeint les pastilles (`_paint_rows`) et met à jour le libellé du bouton (`_refresh_toggle`).
5. En cas d'erreur à l'étape 3, le modèle lève `ModError(clé, paramètres)` ; le contrôleur l'attrape, **traduit** le message
   (`lang.t(clé, **paramètres)`) et le renvoie à la vue qui l'affiche dans une boîte d'erreur.

## 2.3 Quand on crée un mod

1. L'utilisateur remplit les champs (le contenu textuel reste dans les widgets de la vue ; **les fichiers choisis** sont dans le
   contrôleur : `_resources`, `_images`, `_logo`).
2. Clic sur « Créer le mod » → `CreateModTab._on_save` → `controller.save(textes affichés, auteur, version, fonction_de_confirmation)`.
3. Le contrôleur **valide** (nom de la langue par défaut obligatoire, auteur, au moins une ressource, pas de doublon), puis
   `repository.save_mod(...)` écrit l'archive : d'abord dans un fichier `.tmp`, puis renommage (jamais d'archive à moitié écrite).
4. Succès → `reset()` publie `EDIT_STATE_CHANGED(None)` (la vue vide le formulaire) puis `MODS_CHANGED` (la liste se recharge).

## 2.4 Quand on change de langue

1. Dans « Paramètres », choisir une langue → `SettingsTab._on_language_selected` → `controller.set_preferred_language(code)`.
2. `LanguageManager.set_preferred_language` : enregistre la préférence, **recharge le fichier de langue**, publie `LANGUAGE_CHANGED`.
3. `MainWindow` reçoit l'événement et **planifie** (`after_idle`) la **reconstruction** : il se désabonne des anciens onglets, détruit le
   carnet d'onglets et en rebâtit un nouveau, dont tous les textes sont lus dans la nouvelle langue. (Pourquoi reconstruire plutôt
   que « mettre à jour les textes » ? Voir 4.11.)

## 2.5 Quand on modifie un mod

Crayon → `controller.request_edit(mod)` → événement `EDIT_MOD_REQUESTED` → `CreateModController` précharge son état (ressources, images, logo,
brouillons de textes par langue) → publie `EDIT_STATE_CHANGED(mod)` → `CreateModTab` remplit ses champs et `MainWindow` bascule sur l'onglet.
À l'enregistrement, si le mod est **actif**, la nouvelle version est appliquée au jeu immédiatement (`replace_active`) et le mod reste actif.
Si l'on quitte l'onglet de création alors qu'une modification est en cours, une confirmation est demandée (`confirm_leave`).

---

# PARTIE 3 — Chaque fichier, bloc par bloc

> Pour chaque fichier : **rôle**, **le code expliqué**, **pourquoi ce choix**, et les **pièges** éventuels.

## 3.1 `main.py` — le point d'entrée

**Rôle :** assembler les composants et lancer la fenêtre. C'est le seul endroit où l'on « branche les fils ».

```python
from __future__ import annotations        # voir 0.2.2
import tkinter as tk                       # on importe Tkinter sous le nom court "tk"
from app.app_paths import get_app_dir
...
```
Les `import` en tête chargent les classes qu'on va instancier. L'ordre alphabétique est une convention de lisibilité.

```python
def main() -> None:
    app_dir = get_app_dir()
```
- Tout est dans une **fonction `main()`** et non au niveau du fichier. **Pourquoi ?** (1) Les variables créées restent locales (pas de pollution globale).
  (2) Le fichier peut être importé (par un test) sans lancer l'appli. `-> None` : la fonction ne renvoie rien.

```python
    bus = EventBus()
    preferences = Preferences(app_dir / "preferences.json")
    lang = LanguageManager(preferences, bus)
    game_path_manager = GamePath_Manager(preferences, bus)
```
- `app_dir / "preferences.json"` : opérateur `/` de `Path` (0.2.12) → le chemin du fichier de préférences.
- **L'ordre compte :** `LanguageManager` a besoin de `preferences` (pour lire la langue) et de `bus` (pour publier `LANGUAGE_CHANGED`) ;
  il faut donc les avoir créés avant. C'est le principe de l'**injection de dépendances** : on **donne** à chaque objet ses collaborateurs.
  **Avantage :** dans un test, on peut donner un faux bus ou un dossier temporaire ; l'objet n'a pas besoin de savoir d'où ça vient.

```python
    repository = ModRepository(app_dir / "mods")
    activator = ModActivator(repository, game_path_manager, bus)
    list_controller = ModListController(repository, activator, game_path_manager, bus, lang)
    create_controller = CreateModController(repository, activator, bus, lang)
    settings_controller = SettingsController(game_path_manager, lang)
```
Modèles puis contrôleurs : chacun reçoit **uniquement** ce dont il se sert (le `SettingsController` n'a pas besoin du dépôt de mods, il ne l'a donc pas).

```python
    root = tk.Tk()
    apply_app_icon(root)
    MainWindow(root, lang, bus, list_controller, create_controller, settings_controller)
    root.mainloop()
```
- `tk.Tk()` crée la **fenêtre racine** (il n'en faut qu'une). À partir de là, Tkinter est actif.
- `MainWindow(...)` construit tous les onglets **dans** `root`. On ne garde pas le résultat dans une variable : l'objet reste vivant parce que
  ses fonctions sont enregistrées auprès de Tkinter et du bus (qui gardent des références).
- `root.mainloop()` démarre la boucle d'événements (0.3.1). La ligne suivante ne s'exécute qu'à la **fermeture** de la fenêtre.

```python
if __name__ == "__main__":
    main()
```
Idiome Python classique : `__name__` vaut `"__main__"` **uniquement quand le fichier est lancé directement** (pas quand il est importé).
Ainsi `python main.py` lance l'appli, mais `import main` dans un test ne la lance pas.

---

## 3.2 `app/app_paths.py` — « où sont mes fichiers ? »

**Rôle :** deux fonctions qui répondent à deux questions **différentes** — et c'est LA subtilité de ce fichier.

```python
def resource_path(relative_path: str) -> Path:
    base = Path(getattr(sys, "_MEIPASS", Path(__file__).resolve().parent.parent))
    return base / relative_path
```
**Question 1 : où est un fichier EMBARQUÉ avec l'application (langues, curseurs, table de ressources) ?**
- `__file__` = chemin du fichier `app_paths.py`. `.resolve()` = chemin absolu propre. `.parent` = son dossier (`app/`). `.parent.parent` = la **racine du projet**.
- `getattr(sys, "_MEIPASS", valeur_par_defaut)` : « donne-moi l'attribut `_MEIPASS` de `sys` **s'il existe**, sinon cette valeur ».
- **Pourquoi `_MEIPASS` ?** Quand tu transformes l'appli en `.exe` avec **PyInstaller** (mode `--onefile`), l'exe contient tout dans une archive.
  Au lancement, PyInstaller **extrait** les fichiers embarqués dans un dossier temporaire, et met son chemin dans `sys._MEIPASS`. En développement
  (`python main.py`), cet attribut **n'existe pas** → on retombe sur la racine du projet. Une seule fonction fonctionne donc dans les deux modes.

```python
def get_app_dir() -> Path:
    if getattr(sys, "frozen", False):
        return Path(sys.executable).resolve().parent
    return Path(__file__).resolve().parent.parent
```
**Question 2 : où ÉCRIRE les données de l'utilisateur (mods, préférences) ?**
- `sys.frozen` est mis à `True` par PyInstaller quand on tourne depuis l'exe. Alors `sys.executable` = chemin de **l'exe** ; on range les données **à côté de l'exe**.
- **Pourquoi surtout pas le dossier `_MEIPASS` pour écrire ?** Il est **temporaire** : supprimé à chaque fermeture. Les mods y disparaîtraient !
- C'est pourquoi tu as demandé « garder le dossier `mods` à côté de l'application » : c'est ce que fait cette fonction.

**Pour retenir :** `resource_path` = lire ce qui est **dans** l'appli ; `get_app_dir` = écrire ce qui **appartient à l'utilisateur**.

---

## 3.3 `app/app_info.py` — des constantes

Cinq variables (`APP_VERSION`, `AUTHOR_NAME`, `AUTHOR_HANDLE`, `REPO_URL`, `DISCORD_URL`) en MAJUSCULES (convention : « constante, on ne la modifie pas
pendant l'exécution »). **Pourquoi un fichier à part ?** Pour que **tout ce qu'il y a à personnaliser** (tes pseudo, liens) soit au même endroit,
sans fouiller dans le code des onglets. Pour changer le nom de l'auteur : modifier une ligne ici.

---

## 3.4 `app/event_bus.py` — le haut-parleur

**Rôle :** permettre à des composants de se prévenir sans se connaître (1.3).

### La classe `Events`
```python
class Events:
    MODS_CHANGED = "mods_changed"
    ...
```
Une classe qui sert uniquement de **liste de noms** (des textes). **Pourquoi pas écrire directement `"mods_changed"` partout ?** Parce qu'une faute de
frappe (`"mod_changed"`) ne produirait **aucune erreur** : l'événement serait simplement publié dans le vide. Avec `Events.MODS_CHANGED`, l'éditeur
signale la faute immédiatement (nom inexistant).

### La classe `EventBus`
```python
def __init__(self) -> None:
    self._subscribers: dict[str, list[tuple[Callable[..., None], object]]] = defaultdict(list)
```
- C'est un **dictionnaire** : événement (texte) → liste de **paires** `(fonction à appeler, propriétaire)`.
- `defaultdict(list)` : un dictionnaire qui, quand on demande une clé **absente**, crée automatiquement une **liste vide**. Sans lui, il faudrait écrire
  « si l'événement n'existe pas encore, crée la liste » avant chaque ajout.

```python
def subscribe(self, event, callback, owner=None):
    self._subscribers[event].append((callback, owner))
```
S'abonner = ajouter la fonction à la liste de l'événement. **Pourquoi un `owner` (propriétaire) ?** Voir 4.11 : quand on **détruit** un onglet (changement de langue), ses
fonctions sont encore dans le bus ; si on ne les retirait pas, le bus essaierait de les appeler sur des widgets détruits → erreurs. `owner` permet de dire
« retire tout ce qui appartient à cet onglet » d'un seul coup.

```python
def unsubscribe_owner(self, owner):
    for event in self._subscribers:
        self._subscribers[event] = [(cb, o) for cb, o in self._subscribers[event] if o is not owner]
```
Pour chaque événement, on **reconstruit** la liste en gardant seulement les paires dont le propriétaire n'est **pas** `owner`. `is not` compare l'**identité**
(le même objet), pas l'égalité ; c'est le bon test ici.

```python
def publish(self, event, **payload):
    for callback, _owner in list(self._subscribers[event]):
        callback(**payload)
```
- `**payload` (0.2.9) : les données de l'événement, par exemple `mod_id="x"`.
- `list(...)` fait une **copie** de la liste avant de la parcourir. **Pourquoi ?** Un abonné pourrait, en réagissant, s'abonner ou se désabonner : modifier une liste **pendant** qu'on la
  parcourt est une source de bugs. Parcourir une copie est sûr.
- `callback(**payload)` : appelle la fonction avec les données en arguments **nommés**. **C'est pourquoi tous les gestionnaires d'événements ont une signature du
  type `def _on_state_changed(self, **_)`** : ils doivent accepter les arguments même s'ils les ignorent (`**_` = « tout, ignoré »). Oublier `**_` = `TypeError` à la publication.

---

## 3.5 `app/preferences.py` — un petit fichier clé → valeur

```python
class Preferences:
    def __init__(self, file_path: Path) -> None:
        self._file = file_path
        self._data: dict[str, Any] = {}
        self._load()
```
On garde le chemin et on charge immédiatement le contenu.

```python
def _load(self):
    try:
        data = json.loads(self._file.read_text(encoding="utf-8"))
        self._data = data if isinstance(data, dict) else {}
    except (OSError, json.JSONDecodeError):
        self._data = {}
```
- `read_text(encoding="utf-8")` : lit le fichier comme **texte** en UTF-8 (les accents sont corrects). **Toujours préciser l'encodage** : sous Windows, l'encodage par défaut
  peut être autre chose, ce qui abîme les accents.
- `json.loads(texte)` : transforme le texte JSON en objets Python (un `dict` ici).
- `isinstance(data, dict)` : vérifie que le JSON est bien un **objet** `{…}` et pas une liste ou un nombre ; si le fichier contient autre chose, on repart de zéro.
- `except (OSError, json.JSONDecodeError)` : deux cas d'échec, regroupés : fichier **absent** (premier lancement — c'est normal) ou **corrompu**. Dans les deux cas on
  démarre avec des préférences vides plutôt que de **planter** : une préférence cassée ne doit jamais empêcher d'ouvrir l'appli.

```python
def get(self, key, default=None):
    return self._data.get(key, default)
```
`dict.get(clé, défaut)` renvoie la valeur, **ou** `défaut` si la clé n'existe pas (contrairement à `dict[clé]` qui lèverait `KeyError`).

```python
def set(self, key, value):
    self._data[key] = value
    try:
        self._file.write_text(json.dumps(self._data, indent=2, ensure_ascii=False), encoding="utf-8")
    except OSError as err:
        print(f"Impossible de sauvegarder les préférences : {err}")
```
- On met à jour la mémoire **puis** on réécrit le fichier **à chaque changement** (les préférences changent rarement, donc c'est peu coûteux, et on ne perd rien en cas de plantage).
- `json.dumps(objet, indent=2, ensure_ascii=False)` : objet → texte JSON. `indent=2` = lisible (retours à la ligne). `ensure_ascii=False` = garder les accents tels quels au lieu
  de les écrire `\u00e9`.
- Si l'écriture échoue (disque protégé…), on **affiche** l'erreur dans la console mais on ne plante pas : le réglage reste valable pour la session.

---

## 3.6 `app/language_manager.py` — les traductions

**Rôle :** (1) retrouver un texte d'interface par sa **clé** (`"mod_list.enable"`) dans la langue courante ; (2) gérer la **langue préférée** ; (3) lister les langues
disponibles en regardant le dossier `lang/`.

### Les constantes du début
```python
DEFAULT_LANGUAGE = "en_GB"
LANGUAGE_CODE_RE = re.compile(r"^[A-Za-z]{2,3}_(?:[A-Za-z]{2,4}|[0-9]{3})$")
LANGUAGE_ALIASES = {"en_UK": "en_GB"}
```
- `DEFAULT_LANGUAGE` : la langue **avant tout choix** (ta demande : l'anglais) **et** la langue de **secours** pour une traduction manquante.
- `re.compile(...)` : une **expression régulière** (« regex ») = un motif de texte. Décomposition de celle-ci :
  - `^` début du texte, `$` fin du texte (le texte doit correspondre **en entier**, pas juste en partie) ;
  - `[A-Za-z]{2,3}` : 2 ou 3 lettres (la langue : `fr`, `en`, `zh`) ;
  - `_` : un tiret bas littéral ;
  - `(?:[A-Za-z]{2,4}|[0-9]{3})` : **soit** 2 à 4 lettres (le pays : `FR`, `GB`), **soit** exactement 3 chiffres (la région `419` pour l'espagnol d'Amérique latine). `(?: … )` = groupe sans capture, `|` = « ou ».
  - **Pourquoi un motif aussi strict ?** Le code de langue sert à fabriquer **un nom de fichier** (`lang/fr_FR.json`) et un nom **dans un zip** (`i18n/fr_FR.json`). Si on acceptait n'importe quel
    texte, un mod malveillant pourrait avoir `../../x` comme « code de langue » et viser un autre dossier (attaque dite de *traversée de chemin*). Le motif strict l'interdit.
- `LANGUAGE_ALIASES` : traduit l'ancien code `en_UK` (que tu avais choisi au début) vers le code standard `en_GB`, pour que **tes anciens mods restent valides**.

```python
def normalize_language_code(code): return LANGUAGE_ALIASES.get(code, code)
def base_language(code): return code.split("_")[0].lower()
```
- `dict.get(code, code)` : « la valeur associée, sinon le code lui-même » → remplace les alias, laisse les autres inchangés.
- `"es_419".split("_")` → `["es", "419"]` ; `[0]` → `"es"`. Sert à savoir que `es_419` et `es_ES` sont « la même langue » (pour le repli d'affichage d'un mod).

### La classe `LanguageManager`
```python
def __init__(self, preferences, bus):
    self._prefs = preferences
    self._bus = bus
    self._available = self._scan_languages()
    self._fallback = self._read_file(DEFAULT_LANGUAGE)
    self.language = self.preferred_language
    self._translations = self._read_file(self.language)
```
Ordre voulu : 1) on **scanne** les langues disponibles ; 2) on charge le fichier de **secours** (anglais) ; 3) on détermine la langue à utiliser (`preferred_language` valide ou défaut) ; 4) on charge ses textes.
`self.language` est la langue **actuellement affichée** ; `_translations` ses textes ; `_fallback` ceux de l'anglais.

```python
@staticmethod
def _read_file(code):
    try:
        with open(resource_path(f"lang/{code}.json"), encoding="utf-8") as file:
            data = json.load(file)
        return data if isinstance(data, dict) else {}
    except (OSError, ValueError):
        return {}
```
- `open(chemin, encoding="utf-8")` ouvre un fichier ; `json.load(file)` (sans `s`) lit **depuis un fichier ouvert** (alors que `json.loads` lit depuis un **texte**).
- `resource_path` car les fichiers de langue sont **embarqués** avec l'appli (3.2).
- `ValueError` couvre aussi `JSONDecodeError` (qui en hérite). Si le fichier manque ou est cassé → dictionnaire **vide** : l'appli utilisera le secours, elle ne plante pas.

```python
def _scan_languages(self):
    languages = {}
    for path in sorted(resource_path("lang").glob("*.json")):
        code = path.stem
        if not LANGUAGE_CODE_RE.match(code):
            continue
        meta = self._read_file(code).get("_meta", {})
        name = meta.get("language_name") if isinstance(meta, dict) else None
        languages[code] = str(name or code)
    return languages
```
- `.glob("*.json")` liste tous les `.json` du dossier `lang/`. `sorted` : ordre stable (alphabétique par chemin).
- `path.stem` = nom sans extension (`fr_FR`). `LANGUAGE_CODE_RE.match(code)` : vérifie le format ; `continue` saute à l'itération suivante si ce n'est pas un code valide (un fichier `notes.json` serait ignoré).
- On lit le bloc `_meta` du fichier pour le **nom affiché** (« Français (France) »). `str(name or code)` : si pas de nom, on affiche le code.
- **Conséquence pratique (très utile pour toi) :** *ajouter une langue = déposer un fichier dans `lang/`*. Aucun code à modifier : la liste déroulante des Paramètres et celle de « Créer un mod » se remplissent toutes seules.

```python
@property
def preferred_language(self):
    code = normalize_language_code(str(self._prefs.get(self.PREF_KEY, DEFAULT_LANGUAGE)))
    return code if code in self._available else DEFAULT_LANGUAGE
```
`@property` (0.2.5) : s'utilise comme un attribut (`lang.preferred_language`). Lit la préférence, normalise un éventuel ancien code, et **vérifie qu'elle existe encore** parmi les langues disponibles (si tu as supprimé `de_DE.json`, on retombe sur l'anglais au lieu de planter).

```python
def set_preferred_language(self, code):
    if code in self._available:
        self._prefs.set(self.PREF_KEY, code)
        self.language = code
        self._translations = self._read_file(code)
        self._bus.publish(Events.LANGUAGE_CHANGED)
```
Dans l'ordre : mémoriser dans `preferences.json` → changer la langue courante → recharger les textes → **prévenir** tout le monde (c'est ce `publish` qui déclenche la reconstruction de l'interface). Toujours dans cet ordre : il faut que les nouveaux textes soient chargés **avant** que quelqu'un réagisse à l'événement.

### La méthode `t()` — le cœur
```python
def t(self, key, **params):
    text = self._lookup(self._translations, key)
    if text is None:
        text = self._lookup(self._fallback, key)
    if text is None:
        return key
    return text.format(**params) if params else text
```
Trois niveaux de repli : la langue courante → l'**anglais** → la **clé elle-même**. Pourquoi renvoyer la clé plutôt que planter ? Une traduction manquante doit être **visible à l'écran** (tu vois `mod_list.xyz`) sans empêcher l'appli de fonctionner.
- *(Note : la phrase « texte français de secours » dans la docstring de cette fonction est un reste d'une ancienne version : le secours est bien l'**anglais**, `DEFAULT_LANGUAGE`.)*
- `text.format(**params)` : remplace les `{nom}` du texte par les valeurs. Exemple : texte `"par {author}"` + `t("mod_list.by_author", author="John Trent")` → `"par John Trent"`. Sans paramètres on n'appelle pas `format` : ça évite un problème si un texte contient
  des accolades littérales.

```python
@staticmethod
def _lookup(tree, key):
    node = tree
    for part in key.split("."):
        if isinstance(node, dict) and part in node:
            node = node[part]
        else:
            return None
    return node if isinstance(node, str) else None
```
La **notation à points** (`"mod_list.conflict.title"`) descend dans le JSON imbriqué : `tree["mod_list"]["conflict"]["title"]`. À chaque étape on vérifie que le niveau courant est bien un dictionnaire et contient la clé ; sinon → `None`
(clé introuvable). Le dernier test garantit qu'on renvoie bien un **texte** (et pas un sous-dictionnaire si on a donné une clé trop courte).
**Pourquoi des clés à points plutôt qu'un gros dictionnaire à plat ?** Lisibilité du fichier de langue (regroupé par zone) et noms de clés courts.

```python
def level_label(self, number):
    return f"{number}. {self.t(f'levels.{number}')}"
```
Fabrique « 4. Le chantier ». Les **f-strings imbriquées** utilisent des guillemets différents (`"` extérieur, `'` intérieur) car Python < 3.12 interdit de réutiliser les mêmes.

---

## 3.7 `app/game_path_manager.py` — où est le jeu ?

**Rôle :** mémoriser le dossier d'installation du jeu et **vérifier qu'il est valide**. Le nom de classe `GamePath_Manager` (avec un `_`) respecte celui que tu avais imposé au début, même s'il n'est pas dans la norme Python (PascalCase sans tiret bas).

```python
@staticmethod
def is_valid_game_folder(path):
    return path.is_dir() and (path / "data").is_dir()
```
**Définition d'un dossier de jeu valide** : c'est un dossier **et** il contient un sous-dossier `data`. (Ta consigne : « le parent direct du dossier data ».) `@staticmethod` : la fonction n'utilise pas `self`.

```python
def get_path(self):
    text = self.get_stored_text()
    if not text: return None
    path = Path(text)
    return path if self.is_valid_game_folder(path) else None
```
**Pourquoi re-vérifier à chaque appel, au lieu de stocker le résultat ?** Parce que le monde extérieur change : tu peux déplacer ou supprimer le dossier du jeu pendant que l'appli est ouverte. Vérifier à chaque fois évite de copier des fichiers dans un dossier qui n'existe plus. (Le coût est négligeable : deux tests de dossiers.)

```python
def set_path(self, text):
    path = Path(text.strip())
    if not self.is_valid_game_folder(path): return False
    self._prefs.set(self.PREF_KEY, str(path))
    self._bus.publish(Events.GAME_PATH_CHANGED)
    return True
```
- `text.strip()` enlève les espaces autour (un copier-coller peut en ajouter).
- **On n'enregistre que les chemins valides** : on ne mémorise jamais un dossier incorrect.
- Retourne `True/False` : le contrôleur décide du message à afficher. Cette classe **ne parle pas à l'utilisateur** (pas de boîte de dialogue) : c'est le travail de la vue.
- `publish(GAME_PATH_CHANGED)` : fait dégriser le bouton « Activer » et afficher « ✔ Dossier valide ».

---

## 3.8 `app/models/errors.py` — l'erreur « traduisible »

```python
class ModError(Exception):
    def __init__(self, key: str, **params: Any) -> None:
        super().__init__(key)
        self.key = key
        self.params = params
```
**Le problème résolu :** un modèle (la « cuisine ») détecte une erreur (« fichier introuvable ») mais **ne doit pas connaître la langue** ni l'écran. S'il écrivait directement
« Fichier introuvable » en français dans l'erreur, l'appli ne pourrait plus être traduite.

**La solution :** l'erreur transporte une **clé de traduction** (`"errors.vanilla_missing"`) et des **paramètres** (`file="levels/4.ngn"`). C'est le **contrôleur** qui fait ensuite
`lang.t(erreur.key, **erreur.params)` → « Le fichier d'origine « levels/4.ngn » est introuvable… » dans la langue courante.

- `class ModError(Exception)` : on **hérite** de `Exception` pour pouvoir faire `raise ModError(...)` / `except ModError`.
- `super().__init__(key)` : initialise la partie « Exception » avec la clé (pour qu'un `print(erreur)` affiche quelque chose d'utile).
- `**params` (0.2.9) : tous les arguments nommés (`file=..., member=...`) sont rangés dans un dictionnaire `params`.

**Pourquoi une classe d'erreur *à nous* plutôt que `Exception` ?** Pour distinguer nos erreurs « prévues et affichables » (`except ModError`) des vrais bugs (qu'on ne veut surtout pas avaler en silence).

---

## 3.9 `app/models/file_source.py` — « d'où vient ce fichier ? »

Dans le formulaire de création/modification, un fichier (NGN, image, logo) peut avoir **trois origines** :
1. un fichier que l'utilisateur vient de choisir **sur son disque** (`path`) ;
2. un fichier **déjà dans l'archive** du mod qu'on est en train de modifier (`member` = son chemin dans le zip) ;
3. un **contenu en mémoire** (`data`) — le logo qu'on vient de rogner n'existe sur aucun disque.

```python
@dataclass(frozen=True)
class FileSource:
    path: Path | None = None
    member: str | None = None
    data: bytes | None = None
    label: str = ""
```
- `@dataclass(frozen=True)` (0.2.5) : fabrique le constructeur et rend l'objet **immuable** ; c'est important car on compare des `FileSource` (`source not in self._images` pour éviter les doublons) et un objet figé se compare **par valeur** : deux `FileSource(path=X)` sont égaux.
- Chaque champ vaut `None`/vide par défaut, **un seul** est renseigné en pratique.
- `.name` (propriété) : le nom à afficher dans l'interface, quelle que soit l'origine.
- `.read(old_archive)` : renvoie le **contenu** (`bytes`). Selon l'origine : la mémoire, le disque (`path.read_bytes()`), ou l'ancienne archive (`old_archive.read(member)`).
  Le paramètre `old_archive` est l'archive **ouverte** du mod en cours de modification ; s'il manque alors qu'on en a besoin, on lève `KeyError`.

**Pourquoi cette classe ?** Quand on **modifie** un mod, ses fichiers existent encore **dans le vieux zip**, pas sur le disque. Au lieu de les extraire dans un dossier temporaire (lourd, à nettoyer), on garde juste leur nom interne et on les **recopie directement d'un zip à l'autre** au moment de l'enregistrement. Un même code (`source.read(...)`) gère les trois cas.

---

## 3.10 `app/models/resource_table.py` — la table des ressources

**Rôle :** transformer `assets/game_resources.json` en objets Python utilisables, et fournir les noms de fichiers associés.

### `ResourceId` — l'identifiant
```python
@dataclass(frozen=True, order=True)
class ResourceId:
    category: str   # "levels", "screens", "bgm/levels"
    key: str        # "3", "loading"
```
- Deux textes qui **identifient** une ressource. `frozen=True` → utilisable comme **clé de dictionnaire** et dans des ensembles (`set`) ; c'est ce qui permet `ResourceId("levels","3") in self._resources`.
- `order=True` → on peut **trier** des identifiants (`sorted(ids)`), ce qui donne un ordre stable.
- `top_category` : `"bgm/levels".split("/")[0]` → `"bgm"` ; sert à regrouper par **type** (Niveaux, Musiques…) dans l'affichage.
- **Pourquoi `category` est un texte `"bgm/levels"` et pas une liste ?** Une liste n'est pas « hashable » (non utilisable comme clé de dictionnaire) et le texte se sérialise tel quel.

### `Resource` — une ressource complète
```python
@dataclass(frozen=True)
class Resource:
    category: tuple[str, ...]
    key: str
    game_path: Path
```
`tuple[str, ...]` = tuple de longueur variable de textes (`("bgm","levels")`). Les **propriétés** calculent tout le reste :
- `id` : fabrique le `ResourceId` (`"/".join(category)` rejoint les morceaux par `/`).
- `extension` : `game_path.suffix.lower()` → `.ngn` ou `.bmp`. **C'est l'extension que doit avoir le fichier du mod** (on remplace un `.BMP` par un `.bmp`).
- `archive_member` : le nom du fichier **dans le zip** d'un mod. Les **niveaux** gardent `levels/level4.ngn` (compatibilité avec tous les mods déjà créés) ; les autres → `screens/loading.ngn`
  (`<catégorie>/<clé><extension>`).
- `vanilla_path` : le chemin de la **sauvegarde** dans `mods/_vanilla` : `Path(*self.category)` (`*` « déplie » le tuple en arguments : `Path("bgm","levels")`) `/ f"{clé}{extension d'origine}"`
  → `bgm/levels/3.wav`. On garde la **casse d'origine** de l'extension (`.BMP`) car c'est une copie fidèle.

### `ResourceTable` — la table
```python
def __init__(self, data):
    self._resources = {}
    self._walk(data, ())

def _walk(self, node, category):
    for key, value in node.items():
        if isinstance(value, dict):
            self._walk(value, category + (key,))
        elif isinstance(value, str):
            game_path = Path(value)
            if game_path.is_absolute() or ".." in game_path.parts:
                raise ValueError(...)
            self._resources[(category, key)] = Resource(category, key, game_path)
```
- **Récursion** : `_walk` s'appelle **elle-même** sur chaque sous-objet. C'est la façon naturelle de parcourir une arborescence de profondeur quelconque : pour `bgm → levels → 1`, on descend de deux niveaux en accumulant `("bgm","levels")`.
  `category + (key,)` : concaténation de tuples (la virgule fait de `(key,)` un tuple à un élément).
- Un **objet** JSON `{…}` = un dossier ; un **texte** = une ressource.
- **Sécurité** : un chemin **absolu** (`C:/…`) ou contenant `..` serait refusé : le JSON est ta donnée de confiance, mais si un jour il contenait une coquille de ce type, on **s'arrête net** plutôt que d'écrire hors du dossier du jeu.
- Le dictionnaire interne a pour clé `(catégorie, clé)`.

```python
@classmethod
def load(cls):
    with open(resource_path(RESOURCES_FILE), encoding="utf-8") as file:
        return cls(json.load(file))
```
`@classmethod` (0.2.5) : fabrique un objet à partir du fichier. `cls(...)` = `ResourceTable(...)`.

Méthodes de consultation : `get`, `by_id` (via un identifiant), `in_category` (les ressources d'une catégorie **dans l'ordre du JSON**, sauf pour `levels` triés par numéro **numérique** — sans `int()`, le tri
donnerait « 1, 10, 11, …, 2 »), `level_numbers`, `has_level`, `level`.
- `sorted(found, key=lambda r: int(r.key))` : `key=` dit selon quoi trier ; `lambda r: int(r.key)` (0.2.8) = « convertis la clé en entier ».

### `get_resources()` et `@lru_cache`
```python
@lru_cache(maxsize=1)
def get_resources() -> ResourceTable:
    return ResourceTable.load()
```
`functools.lru_cache` **mémorise** le résultat d'une fonction : le **premier** appel lit le JSON, les suivants renvoient **le même objet** sans relire le fichier (`maxsize=1` : on retient 1 résultat, suffisant car la fonction n'a pas d'argument).
**Pourquoi ?** Plein de fonctions ont besoin de la table ; sans cache, on relirait le fichier des dizaines de fois. C'est un **singleton** simple (un seul exemplaire partagé).

---

## 3.11 `app/models/mod.py` — le cœur : qu'est-ce qu'un mod ?

C'est le fichier le plus important du modèle de données. Il contient **trois choses** : des fonctions de nom (`slugify`, `make_mod_id`), la classe `ModTexts` (les textes dans une langue) et la classe `Mod`.

### Les constantes
`META_FILE = "mod.json"`, `I18N_DIR = "i18n"` : les noms **fixes** dans l'archive. `IMAGE_EXTENSIONS` : un **ensemble** (`set`, accolades sans paires clé-valeur) des extensions d'image acceptées ; un `set` rend le test `extension in IMAGE_EXTENSIONS`
très rapide et sans doublon. `SCHEMA_VERSION = 2` : le numéro de version du format de `mod.json` (utile si le format change un jour).

### `slugify(text)` — fabriquer un nom de fichier propre
```python
ascii_text = unicodedata.normalize("NFKD", text).encode("ascii", "ignore").decode("ascii")
return re.sub(r"[^a-z0-9]+", "-", ascii_text.lower()).strip("-")
```
Ligne par ligne :
1. `unicodedata.normalize("NFKD", text)` : **décompose** les caractères accentués en « lettre + accent séparé » (`é` → `e` + `´`). `NFKD` est une des formes standard de décomposition Unicode.
2. `.encode("ascii", "ignore")` : convertit en octets **ASCII** en **ignorant** (supprimant) ce qui n'est pas ASCII → les accents séparés disparaissent, il reste `e`.
3. `.decode("ascii")` : retransforme les octets en texte.
4. `.lower()` : minuscules.
5. `re.sub(motif, remplacement, texte)` : **remplace** tout ce qui correspond au motif. `[^a-z0-9]+` = « une ou plusieurs (`+`) caractères qui ne sont **pas** (`^` à l'intérieur des crochets = négation) une lettre minuscule ou un chiffre » → remplacés par un tiret.
6. `.strip("-")` : retire les tirets au début et à la fin.
Exemple : `"Ça glisse !"` → `"ca-glisse"`. **Pourquoi ?** Le nom devient un **nom de fichier** (`ca-glisse_johntrent018.zip`) : pas d'accents, pas d'espaces, pas de caractères interdits sous Windows (`: * ? " < > |`). C'est aussi ce qui fait que « Murs Rouges » et « murs-rouges » sont considérés comme **le même mod** (doublon).

### `make_mod_id(name, author)`
`f"{slugify(name)}_{slugify(author)}"` : l'**identifiant** (1.4.4). Le nom pris est celui de la **langue par défaut** du mod (pas une traduction), pour qu'un mod garde **la même identité** quelle que soit la langue d'affichage.

### `ModTexts` — les textes dans UNE langue
`@dataclass(frozen=True)` avec trois champs : `name`, `description`, `warning` (tous vides par défaut).
- `is_empty()` : `not (a.strip() or b.strip() or c.strip())`. `strip()` enlève espaces/retours à la ligne ; une chaîne vide est « fausse » en Python, donc `or` renvoie le premier champ non vide. `not (...)` → vrai si **tout est vide**. Sert à savoir si une traduction contient quelque chose (une langue vide n'est pas écrite dans l'archive).
- `stripped()` : copie nettoyée (on **ne modifie pas** l'objet figé, on en fabrique un nouveau).
- `from_dict(data)` (`@classmethod`) : construit depuis le contenu d'un `i18n/xx.json`. `data.get("name", "")` : valeur ou vide si la clé manque ; `str(...)` : force en texte (si quelqu'un met un nombre) ; si `data` n'est pas un dictionnaire on lève `ValueError`.
- `to_dict()` : l'opération inverse, pour écrire le JSON.

### La classe `Mod`
`@dataclass` (non figé : on pourrait modifier ses champs, mais en pratique on n'en a pas besoin). Champs :
- `mod_id`, `author`, `archive_path` (le chemin du zip), `default_language`, `texts` (dict `code de langue → ModTexts`),
- `version`, `images` (**liste de chemins internes, dans l'ordre d'affichage**), `logo` (chemin interne ou `None`),
- `levels` (`{numéro: chemin interne}`) et `resources` (**les autres** ressources : écrans…).
- `field(default_factory=list)` : pour les champs « liste/dict » on **ne peut pas** écrire `= []` comme valeur par défaut (tous les objets partageraient **la même liste** — piège classique de Python). `default_factory=list` signifie « fabrique une **nouvelle** liste pour chaque objet ».

**Pourquoi `levels` ET `resources` séparés ?** Historique : à l'origine il n'y avait que des niveaux. Pour ne pas casser les mods existants, `levels` garde son format ; les nouvelles catégories vont dans `resources`. La propriété `all_resources` les **fusionne** en une seule vue.

**Propriétés textes** (`name`, `description`, `warning`) : renvoient les textes de la **langue par défaut** du mod (`self.texts[self.default_language]`).
*Cas des anciens mods :* un mod du tout premier format a `default_language = ""` et ses textes sous la clé `""` ; ça marche de la même façon.

### `language_chain(language)` et `localized(language)` — afficher un mod dans la bonne langue
Question : l'interface est en hongrois, mais le mod n'a que du français et de l'anglais. Que montrer ? Ta règle : **anglais s'il existe, sinon la langue du mod**. Le code construit une **chaîne de recherche** (liste ordonnée de langues à essayer) :
```python
codes = list(self.texts)
chain = [language] if language in self.texts else []
chain += [c for c in codes if c not in chain and c and base_language(c) == base_language(language)]
chain += [c for c in (DEFAULT_LANGUAGE, "en_US") + tuple(c for c in codes if base_language(c) == "en") if c in self.texts and c not in chain]
if self.default_language not in chain:
    chain.append(self.default_language)
```
1. la langue demandée elle-même (si le mod la contient) ;
2. puis **les variantes de la même langue** (`es_419` demandé → on essaie `es_ES`) ;
3. puis **l'anglais** (`en_GB`, `en_US`, et toute autre variante d'anglais présente) ;
4. enfin la **langue par défaut du mod** (toujours présente : elle est obligatoire).
`+=` sur une liste = ajoute les éléments d'une autre liste. `c not in chain` évite les doublons. `base_language(c)` compare **la langue sans le pays**.

```python
def localized(self, language):
    chain = [self.texts[c] for c in self.language_chain(language)]
    def pick(field_name):
        return next((value for texts in chain if (value := getattr(texts, field_name))), "")
    return ModTexts(pick("name"), pick("description"), pick("warning"))
```
- **Champ par champ** : si la traduction anglaise a un nom mais pas de description, la description vient de la langue suivante dans la chaîne. Une traduction **partielle** est donc complétée.
- `getattr(objet, "nom")` : lit l'attribut dont le **nom est dans une variable** (`"description"`).
- `(value := …)` : l'opérateur **« morse »** `:=` (Python 3.8+) **affecte et teste en même temps** : on stocke la valeur dans `value` et on s'en sert comme condition (un texte vide est « faux » → on passe à la langue suivante).
- `next(générateur, "")` : renvoie le **premier** élément produit, ou `""` s'il n'y en a aucun.
- La fonction `pick` est définie **dans** `localized` (fonction interne) : elle a besoin de `chain` et n'a aucun intérêt ailleurs.

### `all_resources`, `resource_ids`, `level_numbers`
- `all_resources` fusionne `levels` (convertis en `ResourceId("levels","3")`) et `resources` dans un seul dictionnaire. `merged.update(autre)` ajoute les paires de `autre`.
- `resource_ids` : la liste **triée** des identifiants (`sorted` fonctionne car `ResourceId` est `order=True`).
- `level_numbers` : `sorted(self.levels)` (trie les **clés** du dict).

### `Mod.from_json(data, archive_path, translations)` — construire un mod depuis ses fichiers (« zero trust »)
**Principe « zero trust » (méfiance totale) :** on ne fait **aucune confiance** au contenu d'une archive (elle peut venir d'Internet, d'un autre outil, être abîmée). Toute donnée est **vérifiée**.
```python
try:
    author = str(data["author"]).strip()
    levels = {int(number): str(member) for number, member in data.get("levels", {}).items()}
    resources = {ResourceId(str(category), str(key)): str(member) for category, items in data.get("resources", {}).items() for key, member in items.items()}
    ...
except (KeyError, AttributeError, ValueError, TypeError) as err:
    raise ModError("errors.invalid_mod", file=file_name) from err
```
- Les **compréhensions de dictionnaire** convertissent chaque élément en type attendu (`int(...)`, `str(...)`). Si une donnée est inattendue (clé de niveau « abc », `levels` qui est une liste…), Python lève `ValueError/TypeError/AttributeError/KeyError` → on les **rattrape tous** et on lève **notre** `ModError("errors.invalid_mod")` : une seule erreur lisible pour l'utilisateur, au lieu d'un plantage.
- `raise … from err` : garde la cause réelle pour le diagnostic.
- **Format** : si `"default_language"` est présent → format actuel (les textes viennent des fichiers `i18n/`) ; il doit respecter `LANGUAGE_CODE_RE` (sécurité, voir 3.6). Sinon → **très ancien format** (textes directement dans `mod.json`) géré pour compatibilité.
- Vérifications finales : la langue par défaut a bien des textes ; **le nom n'est pas vide**, **l'auteur non plus**, **au moins une ressource**, tous les niveaux **existent dans la table** (`table.has_level(n)`), aucune ressource « fantôme » (`table.by_id(rid) is None`), et on **interdit** `levels` dans `resources` (une seule façon d'écrire un niveau).
- `all(...)` / `any(...)` (0.2.10) pour tester une condition sur **chaque** élément.

---

## 3.12 `app/models/logo.py` — l'icône carrée du mod

Rôle : transformer une image choisie + un **carré de rognage** en un PNG 256×256. La logique (maths) est ici, pas dans la fenêtre de rognage, pour pouvoir être **testée sans interface**.

```python
def load_image(path):
    try:
        with Image.open(path) as image:
            image.load()
            return ImageOps.exif_transpose(image)
    except (OSError, ValueError, Image.DecompressionBombError) as err:
        raise ModError("errors.image_unreadable", file=path.name) from err
```
- **Pillow** (`PIL`, la bibliothèque d'images) : `Image.open(path)` **ouvre** l'image mais sans la lire entièrement (« paresseux ») ; `image.load()` force la **lecture complète** tant que le fichier est ouvert (sinon, en sortant du `with`, le fichier se fermerait avant la lecture).
- `ImageOps.exif_transpose(image)` : beaucoup de photos de téléphone portent une information « EXIF » disant « affiche-moi pivotée de 90° ». Sans cet appel, l'image **s'afficherait correctement dans un navigateur mais pas ici** ; et surtout, le **carré choisi** dans la fenêtre de rognage (qui voit l'image pivotée) ne **correspondrait pas** à ce qu'on découpe. On applique donc la rotation **aux deux endroits** (fenêtre et découpe) via cette même fonction.
- `Image.DecompressionBombError` : Pillow lève cette erreur pour une image piégée (minuscule fichier qui se décompresse en gigapixels et sature la mémoire). On la traite comme « image illisible ».

```python
def fit_square_box(width, height, center_x, center_y, size):
    size = max(1, min(int(round(size)), width, height))
    left = int(round(min(max(center_x - size / 2, 0), width - size)))
    top  = int(round(min(max(center_y - size / 2, 0), height - size)))
    return left, top, left + size, top + size
```
**Le problème :** l'utilisateur déplace un carré avec la souris ; il ne doit **jamais sortir de l'image**. Explication :
- `size` : le côté, **borné** entre 1 et le plus petit côté de l'image (`min(..., width, height)`), arrondi (`round`) en entier.
- Pour `left` : on veut centrer le carré sur `center_x` → `center_x - size/2` ; `max(…, 0)` empêche de dépasser à **gauche** ; `min(…, width - size)` empêche de dépasser à **droite** (le bord droit du carré = `left + size` ≤ `width`). Même chose pour `top`.
- Retourne `(gauche, haut, droite, bas)` : c'est **le format attendu** par `image.crop(...)` de Pillow.
**On l'a isolée** en fonction pure (aucune dépendance à Tkinter) → testée avec des cas limites (carré dans un coin, carré plus grand que l'image).

```python
def build_logo_png(path, box):
    image = load_image(path)
    left, top, right, bottom = box
    if not (0 <= left < right <= image.width and 0 <= top < bottom <= image.height):
        raise ModError("errors.image_unreadable", file=path.name)
    cropped = image.crop(box).convert("RGBA").resize((LOGO_SIZE, LOGO_SIZE), Image.Resampling.LANCZOS)
    buffer = io.BytesIO()
    cropped.save(buffer, format="PNG")
    return buffer.getvalue()
```
- **Vérification de la boîte** : `0 <= left < right <= largeur` (les comparaisons s'enchaînent en Python). **Zero trust** même ici : la boîte vient de la vue.
- `.crop(box)` : découpe. `.convert("RGBA")` : force un format avec transparence (R, V, B, Alpha) → uniformité quel que soit le format d'origine (JPEG, GIF palette…). `.resize((256,256), LANCZOS)` : redimensionne avec le filtre **LANCZOS** (haute qualité pour la réduction).
- `io.BytesIO()` : un **faux fichier en mémoire**. `cropped.save(buffer, format="PNG")` « écrit » le PNG dedans ; `buffer.getvalue()` récupère les **octets**. On évite d'écrire un fichier temporaire sur le disque. Le résultat (des `bytes`) est stocké dans un `FileSource(data=...)` (3.9).

---

## 3.13 `app/models/mod_repository.py` — le « magasin » des archives

**Rôle :** tout ce qui touche aux **fichiers zip de mods** dans le dossier `mods/` : lister, lire, **valider**, créer, modifier, importer, exporter, supprimer, et gérer l'ordre d'affichage. (Le mot « repository » désigne en programmation un objet qui cache **où** et **comment** sont stockées des données.)

### Constantes de sécurité
```python
MAX_MEMBER_SIZE = 512 * 1024 * 1024   # 512 Mo
MAX_JSON_SIZE = 1024 * 1024           # 1 Mo
```
`1024 * 1024` = 1 Mo (1024 octets = 1 Ko, 1024 Ko = 1 Mo). **Pourquoi des plafonds ?** Un zip malveillant (« zip bomb ») peut annoncer un fichier de plusieurs gigaoctets qui saturerait la mémoire/le disque. On refuse ce qui dépasse. Le plafond de 512 Mo est large (les futures vidéos/musiques), celui du JSON est petit (un `mod.json` fait quelques centaines d'octets).

### `__init__` et `_migrate_legacy_vanilla`
```python
self.vanilla_dir.mkdir(parents=True, exist_ok=True)
self._migrate_legacy_vanilla()
```
- `mkdir(parents=True, exist_ok=True)` : crée `mods/_vanilla/` **et `mods/`** s'il manque, sans erreur s'ils existent. Ainsi l'appli démarre même à partir d'un dossier vide.
- `_migrate_legacy_vanilla` : dans les anciennes versions, les NGN d'origine étaient à plat (`_vanilla/level3.ngn`). Au démarrage, on les **déplace** vers la nouvelle structure (`_vanilla/levels/3.ngn`) avec `os.replace(ancien, nouveau)` (qui **renomme/déplace**). Conditions : `old.is_file() and not new.exists()` (on n'écrase jamais une sauvegarde existante). Si le déplacement échoue (`OSError`), on **ignore** (`pass`) et on réessaiera au prochain lancement : ce n'est pas assez grave pour empêcher d'ouvrir l'appli.

### `read_mod(archive_path)` — lire ET valider
```python
try:
    with zipfile.ZipFile(archive_path) as archive:
        if META_FILE not in archive.namelist():
            raise ModError("errors.no_metadata", file=name)
        data = self._read_json(archive, META_FILE, "errors.invalid_json", name)
        if not isinstance(data, dict):
            raise ModError("errors.invalid_mod", file=name)
        translations = self._read_translations(archive, name) if "default_language" in data else {}
        mod = Mod.from_json(data, archive_path, translations)
        self._check_members(archive, mod)
        return mod
except zipfile.BadZipFile as err:
    raise ModError("errors.not_zip", file=name) from err
except OSError as err:
    raise ModError("errors.read_failed", file=name, member=META_FILE) from err
```
- `zipfile.ZipFile(chemin)` ouvre l'archive **en lecture** ; `archive.namelist()` renvoie la **liste des noms de fichiers** qu'elle contient.
- Les étapes sont dans l'ordre logique de « zero trust » : mod.json existe → c'est un JSON valide → c'est un objet `{…}` → on lit les traductions → on construit le `Mod` (vérifie les champs) → on vérifie que **tous les fichiers déclarés existent vraiment** (`_check_members`).
- `except zipfile.BadZipFile` : le fichier n'est pas un zip. `except OSError` : problème d'accès. **Les `ModError` levés plus haut ne sont pas attrapés ici** (ce ne sont ni des `BadZipFile` ni des `OSError`) : ils remontent tels quels. C'est voulu.

### `_read_json`
```python
if archive.getinfo(member).file_size > MAX_JSON_SIZE:
    raise ModError(error_key, ...)
return json.loads(archive.read(member).decode("utf-8"))
```
- `archive.getinfo(nom)` : les **métadonnées** d'un fichier de l'archive (dont `file_size`, sa taille **décompressée annoncée**).
- `archive.read(nom)` : le contenu en **octets** ; `.decode("utf-8")` : octets → texte. Un fichier non-UTF-8 lèverait `UnicodeDecodeError`, qui **hérite de `ValueError`**, comme `JSONDecodeError` : un seul `except ValueError` couvre les deux.
- Le paramètre `error_key` permet à l'appelant de choisir **quelle erreur** lever (JSON de mod.json invalide ou fichier de traduction invalide).

### `_read_translations`
```python
folder, _, leaf = member.partition("/")
if folder != I18N_DIR or not leaf.endswith(".json"): continue
code = leaf[:-len(".json")]
```
- `"i18n/fr_FR.json".partition("/")` → `("i18n", "/", "fr_FR.json")` : coupe au **premier** `/`. On ignore le séparateur avec `_`.
- `leaf[:-len(".json")]` : **tranche** (slice) qui retire les 5 derniers caractères → `"fr_FR"`.
- Chaque code est vérifié par `LANGUAGE_CODE_RE` (3.6) ; un code invalide **fait échouer** l'import (zero trust).
- **Alias** (`en_UK` → `en_GB`) : on construit d'abord les traductions « normales », puis on ajoute les alias avec `setdefault` (« ajoute **seulement si absent** ») : si une archive contient *à la fois* `en_UK` et `en_GB`, c'est `en_GB` qui gagne.

### `_check_members` et `check_exists`
```python
def check_exists(member):
    try:
        info = archive.getinfo(member)
    except KeyError:
        raise ModError("errors.missing_member", ...) from None
    if info.is_dir() or info.file_size > MAX_MEMBER_SIZE:
        raise ModError("errors.bad_member", ...)
```
- Fonction **interne** (définie dans `_check_members`) : elle utilise `archive` et `file_name` sans qu'on les lui repasse.
- `getinfo` lève `KeyError` si le fichier n'existe pas dans le zip → on traduit en `missing_member` (« mod.json déclare X mais il est absent »). `from None` = « n'affiche pas l'erreur technique d'origine, elle n'apporte rien ».
- On refuse un **dossier** et un fichier **trop gros**.

La boucle principale :
```python
for resource_id, member in mod.all_resources.items():
    expected = table.by_id(resource_id).archive_member
    if member != expected: raise ModError("errors.bad_resource_path", ...)
    check_exists(member)
```
**Pourquoi exiger `member == expected` ?** Cas piégé : `mod.json` dit « le niveau 2 est `levels/level8.ngn` » et ce fichier existe bien (c'est le niveau 8). Sans cette règle, on **installerait le fichier du niveau 8 à la place du niveau 2** sans le savoir. En imposant le nom canonique, un mod ne peut pas « mentir ».

Puis les images et le logo : `_is_safe_image_member` impose `images/<nom>.<ext>` (un seul niveau de dossier, pas de `..`, pas de `\`, pas de caractère de contrôle `ord(c) < 32`, extension d'image connue, longueur ≤ 200). `ord(c)` = code numérique d'un caractère. **Pourquoi ?** On n'extrait jamais ces fichiers vers un chemin tiré de l'archive (on lit les octets seulement), mais on garde cette hygiène : *défense en profondeur*.

### `list_mods`
```python
mods = {}
for archive_path in sorted(self.mods_dir.glob("*.zip")):
    try: mod = self.read_mod(archive_path)
    except ModError as err: print(...); continue
    mods.setdefault(mod.mod_id, mod)
return sorted(mods.values(), key=lambda m: (m.name.lower(), m.author.lower()))
```
- **Une archive invalide est ignorée** (message dans la console) au lieu de planter : un zip bancal déposé à la main ne doit pas casser toute la liste.
- `setdefault(id, mod)` : garde **le premier** si deux archives ont la même identité (ex. `mod (1).zip` téléchargé deux fois).
- `sorted(..., key=lambda m: (nom, auteur))` : tri par **tuple** (d'abord le nom, puis l'auteur en cas d'égalité), sans tenir compte de la casse (`.lower()`).

### L'ordre d'affichage : `get_order`, `set_order`, `_rename_in_order`
`mod_order.json` = `{"order": [...]}`. `get_order` renvoie `[]` si le fichier est absent/illisible (aucun ordre choisi). `_rename_in_order` : quand un mod est **renommé** (son identifiant change), on remplace l'ancien identifiant par le nouveau **à la même position** pour qu'il ne saute pas à la fin de la liste ; si l'écriture échoue, on ignore (l'ordre est un confort, il ne doit pas faire échouer l'enregistrement du mod).

### `is_taken(name, author, replacing)` — détection de doublon
```python
mod_id = make_mod_id(name, author)
for mod in self.list_mods():
    if mod.mod_id == mod_id and not self._same_archive(mod, replacing): return True
target = self.mods_dir / f"{mod_id}.zip"
return target.exists() and not (replacing is not None and target == replacing.archive_path)
```
- Deux contrôles : (1) un mod **valide** a-t-il déjà cet identifiant ? (2) un **fichier** portant le nom cible existe-t-il déjà (même invalide) ? Dans ce cas on ne l'écrase pas.
- Le paramètre `replacing` : quand on **modifie** un mod, il ne doit pas être considéré comme **le doublon de lui-même**. Sans lui, impossible de ré-enregistrer un mod sans en changer le nom.

### `read_file(mod, chemin_interne)`
Ouvre le zip, `archive.read(chemin)` renvoie les octets **d'un seul fichier**. **On n'extrait jamais** l'archive sur le disque (`extractall` est dangereux : un nom comme `../../Windows/x` écrirait hors du dossier). Ici on **lit en mémoire** uniquement ce qu'on demande par un nom déjà validé.

### `save_mod(...)` — écrire une archive (création **et** modification)
C'est la fonction la plus longue du dépôt. Étapes :

1. **Vérifications** : le code de langue par défaut respecte le motif ; `name = texts[default_language].name` ; pas de doublon.
2. **Nom du fichier** : `archive_path = mods/<mod_id>.zip`.
3. **Préparer les noms internes** :
   - `members` : pour chaque ressource, son nom canonique dans le zip (`table.by_id(rid).archive_member`).
   - `levels` : les niveaux, au format historique `{numéro: chemin}` ; `other_resources` : les autres, regroupés par catégorie. `setdefault(catégorie, {})[clé] = membre` : « va chercher le dictionnaire de cette catégorie (ou crée-le vide), puis ajoute la paire ».
   - `images` : noms **d'origine** dédoublonnés par `_allocate_image_names` (voir plus bas), `reserved=[LOGO_NAME]` si un logo existe pour que `_logo.png` lui soit réservé.
4. **Construire `metadata`** (le contenu de `mod.json`). Les lignes `**({"logo": logo} if logo else {})` utilisent le **dépliage de dictionnaire** : `**{…}` insère les paires, `**{}` n'insère rien. C'est un moyen compact d'**ajouter une clé seulement si elle est utile**.
5. **Quelles langues écrire ?** `language_files` ne garde que la langue par défaut (toujours) + celles qui contiennent **quelque chose** (`not t.is_empty()`) ; chaque code est re-validé.
6. **Écriture sécurisée** :
   ```python
   temp_path = archive_path.with_name(archive_path.name + ".tmp")
   ```
   `with_name` remplace le nom du fichier : `mod.zip` → `mod.zip.tmp`. **On écrit d'abord dans ce fichier temporaire**, et seulement **à la fin** on le renomme en `mod.zip` avec `os.replace`. **Pourquoi ?** Si le programme plante, si le disque est plein, si on débranche… en plein milieu de l'écriture, on aurait sinon une archive **à moitié écrite** (corrompue) à la place d'un mod valide. Avec cette méthode, soit l'ancien fichier est intact, soit le nouveau est complet — **jamais entre les deux**.
   - `os.replace(a, b)` est **atomique** : c'est un seul geste du système de fichiers ; il écrase `b` s'il existe (contrairement à `os.rename` sous Windows qui refuse).
   - `zipfile.ZipFile(temp_path, "w", zipfile.ZIP_DEFLATED)` : crée un zip en **écriture** (`"w"`) avec **compression** (`ZIP_DEFLATED`, l'algorithme classique).
   - `archive.writestr(nom_dans_le_zip, contenu)` : écrit un fichier dont on fournit le **contenu en mémoire**. On l'utilise car les contenus viennent soit du disque, soit d'un autre zip, soit de la mémoire (`FileSource.read`, 3.9).
   - **L'ancienne archive reste ouverte** pendant l'écriture : si on modifie un mod, ses fichiers non modifiés sont **recopiés** depuis elle. Le `try … finally old_archive.close()` la referme **dans tous les cas, avant** `os.replace` : **sous Windows, on ne peut pas remplacer/supprimer un fichier encore ouvert**.
   - Si le nom/auteur a changé, l'ancien zip est supprimé (`unlink(missing_ok=True)`) et l'ordre d'affichage est mis à jour.
7. `except (OSError, KeyError, zipfile.BadZipFile)` → on **nettoie** le `.tmp` et on lève `ModError("errors.write_failed")`.
8. On **relit** l'archive qu'on vient d'écrire (`return self.read_mod(archive_path)`) : ça valide le résultat **avec le même code que pour n'importe quel zip** et renvoie un `Mod` frais, garantissant que ce qu'on affiche est ce qui est réellement sur le disque.

### `_allocate_image_names` — noms d'images uniques et sûrs
Règle demandée : garder les noms d'origine ; en cas de collision → `nom (1).png`, `nom (2).png` ; `_logo.png` est réservé au logo (une image qui s'appelle ainsi devient `_logo (1).png`).
```python
taken = {name.lower() for name in reserved}
for raw in names:
    leaf = Path(raw.replace("\\", "/")).name
    safe = "".join("_" if c in '<>:"/\\|?*' or ord(c) < 32 else c for c in leaf).strip(" .")
    path = Path(safe or "image.png")
    stem, suffix = path.stem[:100] or "image", path.suffix.lower()
    candidate, number = stem + suffix, 0
    while candidate.lower() in taken:
        number += 1
        candidate = f"{stem} ({number}){suffix}"
    taken.add(candidate.lower())
    result.append(candidate)
```
- `taken` : un **ensemble** des noms déjà utilisés, en **minuscules** (`.lower()`) car **Windows ne distingue pas `A.png` de `a.png`**.
- `raw.replace("\\", "/")` : normalise les `\` Windows en `/` pour que `Path(...).name` (le dernier morceau) marche quelle que soit l'origine (un chemin complet donne juste le nom de fichier).
- La compréhension `"".join("_" if … else c for c in leaf)` remplace chaque caractère **interdit sous Windows** (`< > : " / \ | ? *`) ou de **contrôle** par `_`. `.strip(" .")` : Windows interdit un nom finissant par un espace ou un point.
- `path.stem[:100]` : on **tronque** à 100 caractères (limite de longueur des chemins sous Windows). `or "image"` : si le nom devenait vide.
- `while candidate.lower() in taken` : **boucle** tant que le nom est pris, on incrémente le numéro. Résultat : `a.png`, `a (1).png`, `a (2).png`…

### `import_mod`, `export_mod`, `delete_mod`
- **`import_mod(source)`** : `self.read_mod(source)` **d'abord** (le zip est entièrement validé **avant** toute copie : un zip invalide n'entre jamais dans le dossier) ; puis `is_taken` ; puis copie `shutil.copyfile(source, temp)` + `os.replace(temp, destination)` (même technique « temporaire puis renommage ») avec le nom canonique `<mod_id>.zip` (**quel que soit le nom d'origine** du fichier). Enfin `read_mod(destination)` renvoie le `Mod`.
- **`export_mod`** : `shutil.copyfile(archive, destination)`. `shutil.copyfile` copie le **contenu** d'un fichier (par blocs, donc sans le charger entièrement en mémoire).
- **`delete_mod`** : `archive_path.unlink()`.
Chaque `OSError` est traduite en `ModError` (« write_failed », « delete_failed ») pour que le contrôleur puisse l'afficher.

---

## 3.14 `app/models/mod_activator.py` — activer / désactiver (le cœur du métier)

**Rôle :** copier les fichiers d'un mod **dans le jeu** (activer) ou **remettre les originaux** (désactiver), en tenant à jour la liste des mods actifs. C'est le fichier où une erreur serait la plus coûteuse (on touche aux fichiers de **ton jeu**), donc c'est aussi le plus « prudent ».

### Le principe général : trois idées
1. **Sauvegarde à la demande** (la refonte de la 1.5.3) : l'appli **ne livre aucune copie** des fichiers du jeu. Quand on active un mod, **avant d'écraser** un fichier du jeu, on le copie dans `mods/_vanilla/<catégorie>/<clé>.<ext>` — **mais seulement si cette sauvegarde n'existe pas déjà**. Une sauvegarde existante n'est **jamais écrasée** : c'est l'original, et si on la refaisait à partir d'un fichier déjà modifié, on perdrait l'original pour toujours.
2. **Désactiver = recopier la sauvegarde** dans le jeu. La sauvegarde **reste** ensuite (ça évite de la refaire et c'est ce que tu as demandé : `_vanilla` grossit au fil de l'usage).
3. **Écriture en deux temps** : on copie **tout** sous un nom temporaire (`xxx.ngn.tmp`) **à côté** de la destination ; **seulement si tout a réussi**, on renomme tous les temporaires d'un coup. Si une copie échoue au milieu (archive abîmée, disque plein), **le jeu n'a pas été touché**.

### L'état : `_load_active_ids`, `_save_active_ids`, `_set_active`, `is_active`
`active_mods.json` = `{"active": [ids…]}`.
- `_load_active_ids` : lit le fichier ; si absent/illisible → liste vide (« aucun mod actif »). `data.get("active", [])`.
- `_save_active_ids` : réécrit le fichier ; une `OSError` devient `ModError("errors.write_failed")`.
- `_set_active(mod_id, active)` : retire l'identifiant de la liste (`[i for i in ids if i != mod_id]`), le **rajoute** si `active`, sauvegarde, puis **publie** `MOD_STATE_CHANGED` (3.4) : c'est ce qui met à jour l'affichage.
- **Pourquoi relire le fichier à chaque fois (`is_active` appelle `_load_active_ids`) plutôt que garder la liste en mémoire ?** Simplicité et fiabilité : le fichier est l'**unique source de vérité**. Pour quelques mods, lire un petit JSON est instantané ; garder deux copies (mémoire + fichier) créerait un risque de désynchronisation.

### Les conflits : `get_conflicts` / `get_resource_conflicts`
```python
active_ids = set(self._load_active_ids())
wanted = set(resource_ids)
return [other for other in all_mods
        if other.mod_id != exclude_id and other.mod_id in active_ids and wanted & set(other.resource_ids)]
```
- Un **conflit** = un **autre mod actif** qui touche à **au moins une ressource en commun**. `set(...)` : ensemble ; `A & B` = **intersection** (éléments communs) ; un ensemble vide est « faux » → la condition est vraie seulement s'il y a une intersection non vide.
- `exclude_id` : on s'exclut soi-même (un mod n'est pas en conflit avec lui-même).
- **Conséquence importante :** deux mods actifs ne peuvent **pas** toucher la même ressource (sinon le dernier écraserait le premier et la désactivation du premier restaurerait l'original **sous** le second). D'où la règle : activer un mod en conflit **désactive complètement** les autres (décision que tu as validée).

### Les 4 opérations publiques
- `activate(mod)` : `self._apply(mod, install=set(mod.resource_ids), restore=set())` puis `_set_active(True)`.
- `deactivate(mod)` : `self._apply(None, install=set(), restore=set(mod.resource_ids))` puis `_set_active(False)`.
- `check_replace(old, nouvelles_ressources)` : exécute **seulement les vérifications** (`_preflight`) pour savoir si une mise à jour d'un mod actif **pourra** réussir — appelée **avant** d'enregistrer, pour ne pas enregistrer une archive qu'on ne pourrait pas appliquer.
- `replace_active(old, new)` : pour la modification d'un mod **actif** : installe les ressources de la nouvelle version, **restaure** celles qui ont été retirées (`removed = ancien - nouveau`, différence d'ensembles), et **remplace l'identifiant** dans la liste des actifs (il change si le nom/auteur change).
Les paramètres `install` et `restore` sont des **ensembles** (`set`) de `ResourceId` : « ce qu'il faut installer » et « ce qu'il faut remettre en original ». **Activer, désactiver et mettre à jour sont donc trois façons d'appeler le même moteur `_apply`.** C'est un choix de conception important : une seule routine délicate à fiabiliser, trois usages.

### `_preflight` — tout vérifier AVANT de toucher quoi que ce soit
```python
targets = {rid: self._game_file(game_path, rid) for rid in install | restore}
```
`install | restore` = **union** d'ensembles. `targets` : pour chaque ressource, le **fichier cible dans le jeu** (`game_path / chemin_du_json`).
Puis trois contrôles :
1. **Le dossier cible existe** (`target.parent.is_dir()`), sinon « Dossier introuvable dans le jeu » — c'est le signe d'un mauvais dossier de jeu *ou* d'une coquille dans `game_resources.json` (c'est exactement ce que tu as vu avec les niveaux 11–15).
2. **Pour restaurer** : la sauvegarde `_vanilla/…` doit exister (`vanilla_missing` sinon). Sans original, on ne désactive pas (on ne veut pas laisser le jeu dans un état incohérent).
3. **Pour installer** : il faut pouvoir **sauvegarder l'original** : soit la sauvegarde existe déjà, soit le fichier du jeu existe (pour le copier). Sinon `game_file_missing`.
Cette fonction **ne modifie rien** : on peut l'appeler sans risque. Tout ce qui peut échouer de façon prévisible est détecté **ici**, avant la phase dangereuse.

### `_apply` — le moteur (3 phases)
```python
game_path = self._require_game_path()
targets = self._preflight(game_path, install, restore)
staged = []     # liste de (fichier temporaire, destination)
try:
    # 1) sauvegardes
    for rid in install: self._backup_if_needed(rid, targets[rid])
    # 2) copies temporaires
    if install and mod is not None:
        with zipfile.ZipFile(mod.archive_path) as archive:
            for rid in sorted(install):
                temp = self._temp_name(targets[rid])
                staged.append((temp, targets[rid]))
                self._copy_from_archive(archive, mod, mod.all_resources[rid], temp)
    for rid in sorted(restore):
        temp = self._temp_name(targets[rid]); staged.append((temp, targets[rid]))
        self._copy_file(self._vanilla_file(rid), temp)
    # 3) mise en place
    for temp, target in staged: os.replace(temp, target)
except ModError: self._discard(staged); raise
except (zipfile.BadZipFile, zlib.error, EOFError) as err: ... ModError("errors.archive_corrupt")
except OSError as err: ... ModError("errors.write_failed")
```
- **Phase 1** : sauvegardes (`_backup_if_needed`). Elles sont **sans risque** pour le jeu (on **lit** le jeu, on écrit dans `_vanilla`). On les fait **avant** de toucher quoi que ce soit côté jeu.
- **Phase 2 (« staging »)** : chaque fichier est copié vers `<destination>.tmp`, **dans le même dossier que sa destination**. **Pourquoi à côté et pas dans un dossier temporaire ailleurs ?** `os.replace` n'est atomique que **sur le même disque/volume** ; entre deux disques différents, Python devrait copier + supprimer (non atomique). En restant dans le même dossier, on garantit le renommage instantané.
  `sorted(install)` : ordre déterministe. On note `(temp, target)` dans `staged` **avant** la copie : si la copie échoue, `_discard` saura quand même supprimer le temporaire à moitié écrit.
- **Phase 3** : `os.replace(temp, target)` pour chacun. Cette étape est **très rapide** (de simples renommages), donc la fenêtre de risque est minuscule.
- **Les trois `except`** (l'ordre compte : Python prend le **premier** qui correspond) :
  1. `ModError` (nos erreurs prévues) : on nettoie les temporaires et on **relance** telle quelle avec `raise` seul (sans argument = « relance l'exception courante »).
  2. `BadZipFile`, `zlib.error`, `EOFError` : **données de l'archive abîmées** (CRC faux, flux de compression corrompu, fin de fichier prématurée) → message dédié « l'archive est abîmée ». (`zlib` est la bibliothèque de compression que `zipfile` utilise ; ses erreurs ne sont **pas** des `OSError`, il faut donc les attraper à part. C'est un test réel qui nous l'a appris : une archive aux octets corrompus levait `zlib.error`.)
  3. `OSError` : écriture/lecture impossible (disque plein, accès refusé…).
  Dans les trois cas, `self._discard(staged)` supprime les `.tmp` : **aucun résidu**.

### `_backup_if_needed`
```python
vanilla = self._vanilla_file(rid)
if vanilla.is_file(): return
vanilla.parent.mkdir(parents=True, exist_ok=True)
temp = self._temp_name(vanilla)
try:
    self._copy_file(target, temp)
    os.replace(temp, vanilla)
except OSError as err:
    temp.unlink(missing_ok=True)
    raise ModError("errors.write_failed", ...) from err
```
- `if vanilla.is_file(): return` : la règle d'or (sauvegarde existante = intouchable).
- `mkdir(parents=True, exist_ok=True)` crée les sous-dossiers (`_vanilla/screens/`) au besoin.
- Même technique **temporaire + renommage** : une sauvegarde à moitié copiée serait **pire que pas de sauvegarde** (elle serait prise pour l'original). En passant par un `.tmp`, la sauvegarde est soit complète, soit absente.

### Les outils
- `_require_game_path()` : renvoie le dossier du jeu valide, ou lève `ModError("errors.game_path_missing")`.
- `_temp_name(target)` : `target.with_name(target.name + ".tmp")`.
- `_copy_file` : `shutil.copyfile(source, destination)` (copie par blocs).
- `_copy_from_archive(archive, mod, member, destination)` :
  ```python
  source = archive.open(member)
  with source, open(destination, "wb") as output:
      shutil.copyfileobj(source, output)
  ```
  `archive.open(nom)` renvoie un **objet fichier** sur le contenu **décompressé à la volée** ; `shutil.copyfileobj(source, sortie)` copie **par blocs** (64 Ko typiquement) d'un objet fichier à un autre ; `open(..., "wb")` = écriture **binaire** (`b`) — indispensable pour des fichiers qui ne sont pas du texte. `with a, b:` ouvre/ferme **deux** ressources en une instruction.
  **Pourquoi ne pas faire `archive.read(membre)` puis écrire ?** Parce que `read` **charge tout le fichier en mémoire**. Pour un NGN de 6 Mo c'est sans conséquence, mais pour une **vidéo ou une musique de plusieurs centaines de Mo** (tes ressources futures), ça saturerait la mémoire. Avec la copie par blocs, la mémoire utilisée reste **minuscule** quelle que soit la taille (mesuré : 0,3 Mo de pic pour un fichier de 30 Mo).
- `_discard(staged)` : supprime chaque `.tmp` (`missing_ok=True` : pas d'erreur s'il n'existe pas).

> **Limite connue (honnêteté) :** la phase 3 (les `os.replace` en série) n'est atomique **que fichier par fichier**. Si l'ordinateur s'éteint *pile* entre deux renommages d'un mod à plusieurs ressources, le jeu aurait une partie des fichiers mod et une partie d'originaux. La fenêtre est de quelques millisecondes ; la désactivation restaure l'état d'origine. C'est le meilleur compromis sans base de données transactionnelle.

---

## 3.15 Les contrôleurs — le rôle du « serveur »

Les trois contrôleurs partagent **une convention** (à retenir, elle explique la forme de beaucoup de fonctions) :

> **Une méthode qui peut échouer renvoie `None` si tout va bien, ou le message d'erreur déjà traduit (un `str`).** La vue n'a qu'à faire : `if erreur: afficher(erreur)`.

**Pourquoi ne pas simplement laisser les exceptions remonter jusqu'à la vue ?** Parce que (1) la vue n'a pas à connaître nos exceptions ni à traduire ; (2) c'est le contrôleur qui possède le `LanguageManager`. Le motif récurrent :
```python
try:
    ... appel du modèle ...
except ModError as err:
    return self._lang.t(err.key, **err.params)     # traduit la clé en texte lisible
return None
```
`**err.params` (0.2.9) : on « déplie » les paramètres de l'erreur en arguments nommés de `t(...)`.

### 3.15.1 `settings_controller.py`
Trois méthodes très fines qui **déléguent** à `GamePath_Manager` et `LanguageManager` : `game_path_text`, `is_game_path_valid`, `set_game_path` (renvoie `None` ou « Ce dossier ne contient pas de sous-dossier data »), et les trois méthodes de langue. **Pourquoi un contrôleur si fin ?** Pour que la vue (`SettingsTab`) ne parle **jamais** directement aux modèles : cette règle uniforme rend l'architecture prévisible (et la couche est prête à grossir : le jour où un réglage demandera une règle, elle ira ici).

### 3.15.2 `mod_list_controller.py`

**`ImportReport`** : un `@dataclass` avec deux listes (`imported`, `failed`) — le « bilan » d'un import multiple. `failed` contient des **paires** `(nom du fichier, raison)`.

**`__init__`** : reçoit tout par injection (3.1), garde la liste `_mods`, un **cache de logos** (voir plus bas) et appelle `reload()`.

**`reload()`**
```python
mods = sorted(self._repo.list_mods(), key=lambda m: (m.localized(language).name.lower(), m.author.lower()))
by_id = {mod.mod_id: mod for mod in mods}
ordered = [by_id.pop(mod_id) for mod_id in self._repo.get_order() if mod_id in by_id]
self._mods = ordered + list(by_id.values())
```
1. Tous les mods, triés **par nom dans la langue d'affichage** (le tri alphabétique par défaut).
2. `by_id` : dictionnaire `identifiant → mod`.
3. `ordered` : pour chaque identifiant de l'ordre **choisi par l'utilisateur** (`mod_order.json`), **s'il existe encore**, on le **retire** (`pop`) du dictionnaire et on l'ajoute. `dict.pop(clé)` renvoie la valeur *et* la supprime — il reste donc dans `by_id` **uniquement les mods nouveaux** (absents de l'ordre).
4. Résultat : mods ordonnés par l'utilisateur d'abord, **nouveaux mods à la fin** (triés par nom).
*Pourquoi tout ça ?* Pour que ton ordre manuel soit respecté, tout en gérant proprement les mods ajoutés/supprimés entre-temps.

**`mods`** (`@property`) : expose la liste. **`is_active`**, **`can_toggle`** : délèguent (le bouton « Activer » est grisé si `can_toggle()` est faux, c'est-à-dire si le dossier du jeu n'est pas valide).

**`get_image_bytes(mod, index)`** : lit une image **à la demande** du zip.

**`get_logo_bytes(mod)` + cache**
```python
key = (str(mod.archive_path), mod.archive_path.stat().st_mtime)
if key not in self._logo_cache:
    self._logo_cache[key] = self._repo.read_file(mod, mod.logo)   # (ou None si erreur)
return self._logo_cache[key]
```
- **Pourquoi un cache ?** Chaque changement de langue **reconstruit** l'interface, donc ré-affiche les icônes de tous les mods ; sans cache, on rouvrirait **chaque zip** à chaque fois (lent avec beaucoup de mods).
- **La clé du cache** = (chemin de l'archive, **date de dernière modification**). `Path.stat().st_mtime` : l'heure de modification (un nombre). **Si un mod est modifié, sa date change → la clé change → l'ancienne icône n'est plus utilisée** : le cache ne peut pas devenir « périmé ». C'est une technique classique d'**invalidation par date**.

**`set_order(mod_ids)`** : enregistre l'ordre (`repo.set_order`) puis met à jour `_mods` **en mémoire** sans relire le disque (`[by_id[i] for i in mod_ids if i in by_id]`).

**`toggle(mod, confirm_conflicts)`** — la méthode la plus importante de ce fichier :
```python
try:
    if self._activator.is_active(mod.mod_id):
        self._activator.deactivate(mod)
        return None
    conflicts = self._activator.get_conflicts(mod, self._mods)
    if conflicts:
        if not confirm_conflicts(conflicts):
            return None
        for other in conflicts:
            self._activator.deactivate(other)
    self._activator.activate(mod)
except ModError as err:
    return self._lang.t(err.key, **err.params)
return None
```
- Si le mod est actif → on le désactive, point.
- Sinon → on cherche les conflits. `confirm_conflicts` est **une fonction fournie par la vue** (le contrôleur ne peut pas afficher de fenêtre : il ne connaît pas Tkinter). On l'appelle avec la liste des mods en conflit ; elle renvoie `True` (l'utilisateur dit oui) ou `False`. C'est le principe de la **callback** (inversion de contrôle : le contrôleur **demande** à la vue, sans la connaître).
- Si oui : on **désactive complètement** chaque mod en conflit (même pour ses ressources qui n'étaient pas concernées — règle validée), puis on active le nouveau. Un `return None` sans message = « l'utilisateur a annulé » : ce n'est pas une erreur.

**`import_mods(file_texts)`** : boucle sur les fichiers ; **chaque import est dans son propre `try`** → un fichier invalide est ajouté à `report.failed` avec sa raison, **sans empêcher les suivants**. L'événement `MODS_CHANGED` n'est publié **qu'une fois** à la fin (et seulement s'il y a eu au moins un succès), pour ne recharger la liste qu'une fois.

**`export_mod`**, **`delete_mod`** : `delete_mod` **désactive d'abord** un mod actif (pour restaurer les originaux) ; **si cette désactivation échoue, rien n'est supprimé** : on évite d'avoir un mod « actif » dont l'archive n'existe plus (impossible à désactiver). Puis publie `MOD_DELETED` (le formulaire annule l'édition éventuelle) et `MODS_CHANGED`.

**`request_edit(mod)`** : publie `EDIT_MOD_REQUESTED` avec le mod en donnée. **Pourquoi par le bus et pas un appel direct vers `CreateModController` ?** Pour que les deux contrôleurs **ne se connaissent pas** (couplage faible, 1.3).

### 3.15.3 `create_mod_controller.py` — le plus riche des contrôleurs

**Rôle :** il **détient l'état** du formulaire de création/modification qui n'est pas du simple texte (les ressources choisies, les images, le logo, les brouillons de textes **par langue**, le mode « modification »), le **valide**, et **enregistre**. La vue (`CreateModTab`) garde seulement ce qui est dans ses champs de saisie.

**Pourquoi l'état est ici et pas dans la vue ?** (1) Les règles (« un seul fichier par ressource », « pas de doublon d'image ») sont de la **logique**, pas de l'affichage. (2) Quand l'interface est **reconstruite** (changement de langue), la vue est détruite et recréée : un état rangé dans la vue serait perdu. (3) On peut le tester sans fenêtre.

#### L'état (attributs)
| Attribut | Contenu |
|---|---|
| `_editing` | le `Mod` en cours de modification, ou `None` (= mode création) |
| `_resources` | `{ResourceId: FileSource}` — **un seul fichier par ressource** (un dict : une clé = une valeur, donc l'unicité est **structurelle**) |
| `_images` | liste de `FileSource`, **l'ordre de la liste = l'ordre de la galerie** |
| `_logo` | le logo (`FileSource` en mémoire ou dans l'ancienne archive) ou `None` |
| `_drafts` | `{code_de_langue: ModTexts}` — les textes saisis **dans chaque langue** |
| `_default_language` | la langue « par défaut » du mod en cours |
| `_form_language` | la langue **actuellement affichée** dans le formulaire |

Le constructeur s'**abonne** à trois événements avec `owner=self` (3.4).

#### Entrer dans / sortir du mode modification
- `_on_edit_requested(mod)` : appelée via le bus quand tu cliques sur le crayon. **Elle remplit l'état** : `_resources = {rid: FileSource(member=chemin) …}` (les fichiers *restent dans l'archive*, on note juste leur nom interne), `_images`, `_logo`, et les **brouillons de textes** à partir des traductions du mod (`{(code or langue_par_défaut): texts …}` : l'ancien format sans langue, clé `""`, est rattaché à la langue préférée). Puis elle **publie** `EDIT_STATE_CHANGED(mod=mod)` : la vue remplit ses champs et l'application bascule sur l'onglet.
- `reset()` : remet tout à zéro, repasse en mode création, `_default_language` = la **langue préférée actuelle**, et publie `EDIT_STATE_CHANGED(mod=None)` (la vue vide ses champs).
- `_on_mod_deleted(mod_id)` : si on supprime **le mod qu'on est en train d'éditer**, on annule l'édition.
- `_on_language_changed()` : si on change la langue **en dehors d'une modification**, on `reset()` pour que la **langue par défaut des nouveaux mods** suive la nouvelle langue.
- `**_: object` dans ces signatures : voir 3.4 (accepter les données de l'événement).

#### `is_dirty(current, author, version)` — « y a-t-il quelque chose à perdre ? »
En mode modification : **toujours oui** (ta demande : avertir à chaque fois). En création : oui si un champ, une ressource, une image ou un logo est renseigné — y compris des textes d'**autres** langues (`other_languages = any(…)`). `bool(a or b or c…)` : `or` renvoie le premier élément « vrai », `bool(…)` le convertit en vrai/faux. La vue s'en sert pour décider si elle doit afficher la confirmation en quittant l'onglet.

#### Les textes par langue (ta fonctionnalité « je change la liste déroulante et mes champs se vident »)
- `switch_language(current, new_language)` :
  ```python
  self._drafts[self._form_language] = current      # on met de côté ce qui est affiché
  self._form_language = new_language               # on change de langue
  return self._drafts.get(new_language, ModTexts())  # on rend le brouillon de la nouvelle langue (ou vide)
  ```
  La **vue** lui confie ce qui est dans ses champs (`current`) ; il le **range** dans `_drafts` et rend les textes de l'autre langue à afficher. Aller-retour FR → EN → FR : tout est restitué.
- `language_choices()` : les langues de l'appli **plus** celles déjà présentes dans le mod édité (`choices += [(code, code) for code in self._drafts if code not in known]`) : si un mod contient du `de_DE` alors que l'appli n'a pas de fichier allemand, ses textes allemands sont **conservés** à l'enregistrement et non perdus.

#### Les ressources (niveaux, écrans…)
- `available_resources(category)` : celles de la catégorie **pas encore ajoutées** (`r.id not in self._resources`). Alimente la liste déroulante.
- `selected_resources(category)` : celles **déjà ajoutées**, avec leur fichier, dans l'ordre du JSON.
- `_check_file(file_text, resource)` : vérifie que le fichier choisi a **l'extension attendue** (`path.suffix.lower() != resource.extension`) — pour `.bmp` ou `.ngn` — et qu'il **existe**. Renvoie un couple `(chemin ou None, message d'erreur ou None)`.
- `add_resource`, `change_resource_file`, `remove_resource` : mettent à jour `_resources`. `add_resource` refuse un identifiant déjà présent (« Cet élément a déjà un fichier »).

#### Les images
- `add_images(file_texts)` : pour chaque chemin, vérifie l'extension (`IMAGE_EXTENSIONS`) puis `FileSource(path=…)`. **Anti-doublon** : `if source not in self._images` — possible parce que `FileSource` est un `dataclass(frozen=True)` qui se **compare par valeur** (3.9).
- `move_image(index, new_index)` : `self._images.insert(new_index, self._images.pop(index))` — retire l'élément puis le **réinsère** à la nouvelle position. (Les deux bornes sont vérifiées.)
- `image_bytes(index)` : le **contenu** de l'image `index` pour fabriquer la miniature, quelle que soit l'origine (mémoire / disque / ancien zip) ; renvoie `None` si illisible.
- `remove_image(index)`.

#### Le logo
- `check_logo_source(path)` : l'image choisie est-elle lisible ? (appelée **avant** d'ouvrir la fenêtre de rognage, pour ne pas ouvrir une fenêtre inutile).
- `set_logo(image_path, box)` : appelle `build_logo_png` (3.12) et range le PNG **en mémoire** (`FileSource(data=png, label="_logo.png")`).
- `logo_bytes()` : pour l'aperçu ; le logo peut être en mémoire (`data`) ou **dans l'ancienne archive** (`member`) — dans ce cas on le lit via `repo.read_file`.
- `remove_logo()`.

#### `save(current, author, version, confirm_conflicts)` — l'enregistrement
Renvoie un **couple** `(mod, erreur)` : `(Mod, None)` succès ; `(None, "message")` erreur ; `(None, None)` « l'utilisateur a annulé » (il a répondu *non* à la fenêtre de conflit). Un tuple permet de renvoyer **deux informations** d'un coup.
Étapes :
1. `self._drafts[self._form_language] = current` : on range les textes affichés.
2. On **nettoie** auteur/version (`strip`) et chaque brouillon (`draft.stripped()`).
3. **Validations** (dans cet ordre, chacune renvoie un message) : nom **dans la langue par défaut** obligatoire (`default_name_required`) ; auteur ; **slug non vide** (`slugify(nom)` et `slugify(auteur)` doivent contenir au moins un caractère — un nom fait uniquement de symboles donnerait un identifiant vide) ; **au moins une ressource** ; **pas de doublon** (`repo.is_taken(nom, auteur, self._editing)`).
   *Pourquoi le nom obligatoire est celui de la **langue par défaut** ?* C'est lui qui sert d'identité du mod (3.11) ; les traductions sont facultatives.
4. Si le mod modifié est **actif** : `check_replace` (3.14) vérifie **avant** d'écrire que l'application au jeu réussira ; on cherche les **conflits** que les nouvelles ressources créeraient avec **d'autres** mods actifs ; si conflit : demander (`confirm_conflicts(conflits, nom)`) ; si oui, désactiver ces mods.
5. `repo.save_mod(...)` écrit l'archive (3.13).
6. Si le mod était actif : `activator.replace_active(old, new)` applique la nouvelle version **et le garde actif** (ta décision : le jeu charge le NGN au lancement du niveau, donc écraser pendant une partie est sans danger).
7. `except ModError` → message traduit.
8. Succès : `reset()` (la vue se vide) puis `MODS_CHANGED` (la liste se recharge).
*Pourquoi les vérifications « de doublon » et `check_replace` sont **avant** l'écriture ?* « **Échouer tôt** » : on ne doit jamais avoir modifié des choses avant de découvrir qu'on ne peut pas aller au bout.

---

## 3.16 `app/views/widgets.py` — la boîte à outils de composants

Tkinter ne fournit pas certains composants dont on a besoin (zone qui défile, infobulle, bouton-icône carré…). Ce fichier les **fabrique une fois**, pour les réutiliser partout.

### 3.16.1 `ScrollableFrame` — une zone qui défile

**Le problème :** Tkinter n'a **pas** de « cadre défilant ». Seuls `Canvas`, `Text` et `Listbox` savent défiler. Le montage classique (et obligatoire) :
> un `Canvas` (la fenêtre visible) contenant, via `create_window`, un `Frame` (le contenu, **plus grand** que la fenêtre), plus une `Scrollbar` reliée au canvas.

```python
self.canvas = tk.Canvas(self, highlightthickness=0, borderwidth=0, background=background)
self.inner = ttk.Frame(self.canvas)
self._window_id = self.canvas.create_window((0, 0), window=self.inner, anchor="nw")
```
- `highlightthickness=0, borderwidth=0` : supprime le liseré autour du canvas (il serait visible).
- `background = ttk.Style().lookup("TFrame", "background")` : on demande au thème la **couleur de fond** des cadres ttk pour peindre le canvas **de la même couleur** — sinon, on verrait un rectangle gris/blanc différent derrière le contenu.
- `create_window((0,0), window=self.inner, anchor="nw")` : place `inner` (le contenu) **dans** le canvas à la position (0,0), ancré en haut à gauche (`"nw"` = nord-ouest). **Les widgets qu'on veut faire défiler doivent être créés dans `.inner`**, jamais dans le canvas.

```python
scrollbar = ttk.Scrollbar(self, orient="vertical", command=self.canvas.yview)
self.canvas.configure(yscrollcommand=scrollbar.set)
```
Le double lien : la **barre commande le canvas** (`command=canvas.yview` : quand on la tire, le canvas défile) et le **canvas informe la barre** (`yscrollcommand=scrollbar.set` : quand le canvas défile, la barre bouge). L'orientation `"horizontal"` utilise `xview`/`xscrollcommand` de la même façon.

**La « zone défilable » (`scrollregion`) et son piège :**
```python
def _update_scrollregion(self):
    width = max(self.inner.winfo_reqwidth(), self.canvas.winfo_width())
    height = max(self.inner.winfo_reqheight(), self.canvas.winfo_height())
    self.canvas.configure(scrollregion=(0, 0, width, height))
    if not self._overflows():
        self.canvas.yview_moveto(0)
        self.canvas.xview_moveto(0)
```
- `scrollregion` = le rectangle total dans lequel le canvas peut défiler. **Le piège** (bug que tu as signalé : « je peux scroller alors qu'il n'y a que 3 mods ») : si la zone défilable est **plus petite que la fenêtre visible**, Tk laisse quand même « tirer » le contenu dans le vide. **Correction** : la zone n'est **jamais plus petite que la fenêtre** (`max(contenu, fenêtre)`).
- `_overflows()` : le contenu dépasse-t-il ? (`reqheight` = taille **demandée** par le contenu, comparée à la hauteur **actuelle** du canvas). Si non, on **remet le contenu en haut** (`yview_moveto(0)`) et la molette est ignorée.
- `<Configure>` : événement « la taille a changé ». On le lie au contenu (`_on_resized`) **et** au canvas (`_on_canvas_resized`) pour recalculer à chaque changement. En vertical, `itemconfigure(self._window_id, width=event.width)` force le contenu à **faire toute la largeur** de la fenêtre (sinon les lignes de la liste n'occuperaient que leur largeur naturelle). En horizontal, la **hauteur** du canvas est calée sur celle du contenu.

**La molette — une seule liaison globale pour toutes les zones :**
```python
_instances = weakref.WeakSet()
_wheel_bound = False
...
ScrollableFrame._instances.add(self)
if not ScrollableFrame._wheel_bound:
    for sequence in ("<MouseWheel>", "<Button-4>", "<Button-5>"):
        self.bind_all(sequence, ScrollableFrame._dispatch_wheel, add="+")
    ScrollableFrame._wheel_bound = True
```
- **Pourquoi `bind_all` (global) ?** La molette doit défiler **la zone sous la souris**, même si la souris est sur un bouton *à l'intérieur* de la zone (le bouton, pas la zone, reçoit l'événement). On lie donc l'événement **à toute l'application** une seule fois, et c'est `_dispatch_wheel` qui retrouve la bonne zone.
- **Pourquoi une seule fois (`_wheel_bound`) ?** Chaque reconstruction de l'interface (changement de langue) crée de nouvelles zones ; sans ce drapeau, on empilerait des liaisons identiques à chaque reconstruction (ralentissements, doubles défilements). Attributs **de classe** (`_instances`, `_wheel_bound`, partagés par toutes les instances) vs attributs **d'instance** (`self._vertical`).
- `weakref.WeakSet()` : un ensemble de **références faibles** : il ne **retient pas** les objets en vie. Quand une zone est détruite et plus référencée, elle **disparaît** automatiquement de l'ensemble ; un `set` normal la garderait indéfiniment (fuite mémoire).
- Trois séquences : Windows et macOS envoient `<MouseWheel>` (avec `event.delta` : positif = vers le haut, multiple de 120 sous Windows) ; **Linux** envoie `<Button-4>` (haut) et `<Button-5>` (bas). On gère les trois.
- `add="+"` : **ajoute** la liaison au lieu de **remplacer** celles qui existent.

```python
@staticmethod
def _dispatch_wheel(event):
    anchor = next((frame for frame in list(ScrollableFrame._instances) if frame.winfo_exists()), None)
    if anchor is None: return
    try:
        widget = anchor.winfo_containing(event.x_root, event.y_root)
    except (KeyError, tk.TclError):
        return
    while widget is not None:
        if isinstance(widget, ScrollableFrame):
            widget._scroll(event); return
        widget = getattr(widget, "master", None)
```
- **Pourquoi `anchor` ?** (Correction du bug de la console que tu as eu) Pour retrouver « quel widget est sous la souris », on appelle `winfo_containing(x, y)` **sur un widget valide**. J'avais écrit `event.widget.winfo_containing(…)` : mais pour certains popups (la liste déroulante d'une Combobox), Tkinter fournit comme `event.widget` un simple **nom (un `str`)**, pas un objet → `AttributeError: 'str' object has no attribute 'winfo_containing'`. La correction : s'appuyer sur **une zone défilante vivante** (`winfo_exists()` renvoie 1 si le widget existe encore).
- Le `try/except (KeyError, tk.TclError)` : autre bug connu de Tkinter avec ces popups (`winfo_containing` peut lever `KeyError`).
- **La boucle `while`** remonte la **hiérarchie des parents** (`widget.master` = le conteneur) depuis le widget sous la souris jusqu'à trouver un `ScrollableFrame` : « quelle est la zone défilante qui contient ce widget ? ». `isinstance(objet, Classe)` teste l'appartenance à une classe. `getattr(widget, "master", None)` : lit `master` **ou** `None` s'il n'existe pas (la racine n'en a pas) → la boucle s'arrête.
- `_scroll` : `step = -1 if event.delta > 0 else 1` — expression conditionnelle sur une ligne (« -1 si vrai, sinon 1 »). `yview_scroll(step, "units")` fait défiler d'**unités** (quelques pixels). En horizontal, `step * 3` pour aller plus vite.

### 3.16.2 `Tooltip` — l'infobulle
```python
widget.bind("<Enter>", self._schedule, add="+")
for sequence in ("<Leave>", "<ButtonPress>", "<Destroy>"):
    widget.bind(sequence, self._hide, add="+")
```
- On lie : la souris **entre** → on **programme** l'affichage ; elle **sort**, on clique, ou le widget est **détruit** → on **cache** (et on annule le programme en attente).
- `_schedule` : `self._widget.after(400, self._show)` — **400 ms de délai** pour ne pas afficher l'infobulle au simple passage de la souris. On garde l'identifiant renvoyé par `after` (`_after_id`) pour pouvoir **l'annuler** avec `after_cancel`.
- `_show` : crée un **`tk.Toplevel`** (une mini-fenêtre) avec `wm_overrideredirect(True)` = **sans barre de titre ni bordure** (c'est ce qui la fait ressembler à une infobulle), positionnée avec `wm_geometry(f"+{x}+{y}")` juste sous le widget (`winfo_rootx/rooty` = position à l'**écran**). Contenu : un `tk.Label` jaune pâle (`#ffffe0`) avec une bordure fine.
- `except tk.TclError` : si le widget a été **détruit** entre-temps (clic rapide, reconstruction), les appels échouent ; on l'ignore proprement. C'est un exemple du **risque permanent** en Tkinter : une action programmée (`after`) s'exécute **plus tard**, quand le monde a peut-être changé.

### 3.16.3 `IconButton` — bouton-icône cliquable
`class IconButton(tk.Label)` : **un `tk.Label` qui se comporte comme un bouton.** **Pourquoi pas un `ttk.Button` ?** Un `ttk.Button` a un fond de bouton ; ici on veut juste l'**icône** sur le fond de la ligne (qui change de couleur à la sélection), et on veut pouvoir la colorer au survol. Un `Label` accepte `background=` librement.
- Deux images pré-fabriquées : au repos (`color`) et au survol (`hover_color`) via `make_icon` (3.17). `<Enter>`/`<Leave>` échangent l'image ; `<Button-1>` appelle la commande. `cursor="hand2"` = main pointeur.
- Argument `background` : à passer pour que le fond corresponde à celui du conteneur.
- La référence aux images est gardée dans `self._normal_image` / `self._hover_image` (piège 0.3.6).

### 3.16.4 `Avatar` — l'icône d'un mod
Un `Canvas` carré. `show(logo_bytes, name)` : si on a des octets d'image → on les décode (`load_photo`, 3.19) et on les dessine (`create_image`) ; **sinon** (ou si le décodage échoue → `except Exception`) on dessine un **carré gris avec l'initiale** du nom (`name[:1].upper()` = première lettre). `self._photo = None` initial puis référence gardée (0.3.6). L'import de `load_photo` est **local** (dans la fonction) pour éviter un **import circulaire** (deux modules qui s'importent l'un l'autre → erreur au chargement).

### 3.16.5 `GripHandle` — la poignée « 6 points »
Un petit canvas qui dessine **2 colonnes × 3 lignes** de petits cercles (`create_oval`) : le motif universel de « glissable ».

### 3.16.6 `InsertionMarker` et `VerticalInsertionMarker` — les lignes d'insertion
**Le besoin :** pendant qu'on glisse un mod, montrer **où il atterrira**. Chaque marqueur est fait de **trois petits `tk.Frame` colorés** (un trait + deux embouts) positionnés avec `place` (position **exacte** en pixels, 0.3.3).
- **Pourquoi des `Frame` et pas un dessin sur un `Canvas` ?** Pour les poser **par-dessus** une liste de widgets existants sans redessiner la liste.
- **Pourquoi plusieurs petits cadres plutôt qu'une copie flottante de la ligne (ce que j'avais fait d'abord) ?** Déplacer une grosse copie (avec images et textes) à chaque mouvement de souris **laissait des traînées** à l'écran (comme sous Windows XP) : Tk n'arrivait pas à redessiner assez vite. Trois cadres vides sont **très légers** → aucune traînée (voir 4.9).
- `show(y)` : si la position n'a pas changé (`if y == self._last_y: return`), on **ne fait rien** (évite des redessins inutiles). Sinon `place(...)` puis `lift()` (**remonter** au premier plan, sinon les lignes de la liste les cacheraient).
- `place(x=6, y=y-2, relwidth=1, width=-12, height=4)` : `relwidth=1` = « 100 % de la largeur du parent », `width=-12` = « moins 12 pixels » (les deux se **combinent** : largeur = 100 % − 12 px) ; on laisse ainsi la place aux embouts.
- Version verticale : même principe pour une liste **horizontale** (la bande d'images).

### 3.16.7 `SquareButton` — un bouton carré qui ne s'étire pas
```python
super().__init__(parent, width=size, height=size)
self.pack_propagate(False)
button = ttk.Button(self, image=self._icon, command=command)
button.pack(fill="both", expand=True)
```
- C'est un `tk.Frame` de taille **imposée** (36×36) qui contient un `ttk.Button` le **remplissant entièrement**.
- `pack_propagate(False)` : **par défaut, un conteneur s'adapte à la taille de son contenu** (« propagation »). Ici on la **désactive** : le cadre garde **ses** dimensions quoi qu'il contienne.
- **Pourquoi ?** (Bug « les boutons ▲▼ deviennent énormes quand j'agrandis la fenêtre ») Un `ttk.Button` prend la taille que **son conteneur lui alloue** ; dans une grille qui s'étire, il s'étirait avec elle. En l'enfermant dans un cadre de taille fixe, il **ne peut plus grandir**. L'image d'un `ttk.Button` est **centrée par construction**, d'où des flèches toujours centrées (les caractères `▲▼` du début dépendaient de la police, d'où le décalage que tu voyais).

---

## 3.17 `app/views/icons.py` — des icônes **dessinées par du code**

**Le besoin :** des icônes (crayon, poubelle, flèches, avertissement…) de la **couleur voulue** (gris au repos, rouge au survol) et de **n'importe quelle taille**.
**Le choix :** au lieu de fichiers PNG (un fichier par couleur et par taille, à embarquer dans l'exe), **chaque icône est un petit programme de dessin** avec **Pillow** (`ImageDraw`). Zéro fichier à gérer ; la couleur est un **paramètre**.

### La grille 24×24 et le sur-échantillonnage
```python
_SUPERSAMPLING = 8
def render_icon(name, color, size=18):
    big = size * _SUPERSAMPLING
    image = Image.new("RGBA", (big, big), (0, 0, 0, 0))
    DRAWERS[name](ImageDraw.Draw(image), big / 24, color)
    return image.resize((size, size), Image.Resampling.LANCZOS)
```
- Chaque icône est conçue sur une **grille de 24×24 unités** (« comme une feuille quadrillée »). Le paramètre `u` = taille d'**une unité en pixels** (`big / 24`) : on écrit `(12 * u, 3 * u)` = « au milieu, en haut » **quelle que soit la taille réelle**.
- `Image.new("RGBA", (big, big), (0,0,0,0))` : image **transparente** (RGBA = Rouge, Vert, Bleu, **Alpha** ; alpha 0 = invisible).
- **Pourquoi dessiner 8 fois plus grand, puis réduire ?** C'est l'**anti-crénelage** (« anti-aliasing ») : Pillow dessine des formes **sans lissage** (bords en escalier). En dessinant en grand puis en **réduisant** avec un filtre de qualité (`LANCZOS`), les bords deviennent doux. C'est une technique classique appelée **supersampling**.
- `DRAWERS` : un **dictionnaire** `nom → fonction de dessin`. `DRAWERS["trash"](draw, u, color)` appelle `_draw_trash`. **Ajouter une icône** = écrire `_draw_xxx` et l'inscrire dans `DRAWERS`.

### Les primitives de dessin utilisées
`draw.polygon(points, fill=…)` (forme pleine), `draw.line(points, fill, width)`, `draw.rounded_rectangle(box, radius, fill)`, `draw.ellipse(box)`, `draw.arc(box, start, end)` (arc de cercle ; angles : 0° = « 3 heures », sens **horaire**). Les couleurs sont des textes `"#c62828"`.
- **Les « trous » transparents** : pour les fentes de la poubelle ou la gomme du crayon, on dessine en `(0, 0, 0, 0)` (transparent) : sur une image RGBA, Pillow **remplace** les pixels (il ne mélange pas), ce qui **découpe** la forme.
- `_draw_refresh` (la flèche circulaire horaire) utilise la **trigonométrie** : `math.radians(320)` convertit des degrés en radians ; `cos`/`sin` donnent la position sur le cercle ; la **tangente** `(-sin, cos)` est la direction de rotation horaire, la **normale** `(cos, sin)` la direction « vers l'extérieur » → on place la pointe de flèche au bout de l'arc, tournée dans le bon sens.
- `_round_line` : `draw.line` de Pillow a des extrémités **plates** ; on ajoute un petit cercle (`ellipse`) à chaque bout pour des **extrémités arrondies**, ce qui donne des flèches « douces » (`_draw_arrow_up/down` : une tige + un chevron « V »).

### `make_icon` — pour Tkinter
```python
_cache = {}
def make_icon(name, color, size=18):
    key = (name, color, size)
    if key not in _cache:
        _cache[key] = ImageTk.PhotoImage(render_icon(name, color, size))
    return _cache[key]
```
- `ImageTk.PhotoImage(image_pillow)` convertit une image Pillow en image **utilisable par Tkinter**.
- **Le cache** a deux rôles : (1) ne pas redessiner la même icône à chaque ligne de liste (40 mods = 40 poubelles identiques) ; (2) **garder une référence** vivante à chaque `PhotoImage` (piège 0.3.6) : tant que le dictionnaire les contient, elles ne disparaissent pas de l'écran. La clé `(nom, couleur, taille)` est un **tuple** (utilisable comme clé car immuable).
- Séparation `render_icon` (Pillow pur, testable sans fenêtre — j'ai pu vérifier visuellement les icônes en les sauvant en PNG) / `make_icon` (a besoin de Tk).

---

## 3.18 `app/views/cursors.py` et `app/views/app_icon.py` — les détails « Windows »

### `cursors.py` — les curseurs main ouverte / poing fermé
**Le problème :** Tk n'offre **pas** de curseur « main » sous Windows. Solution : charger des **fichiers `.cur`** (format de curseur Windows) avec la syntaxe `cursor="@chemin/fichier.cur"`.
**La difficulté (et la raison de la complexité de ce fichier) :** Tk interprète mal certains chemins (surtout avec des **espaces**, comme `...\Test prototype Claude Code\...`). Si Tk refuse le curseur, il lève `tk.TclError` ; on **essaie donc plusieurs écritures du même chemin** :
1. `@C:/chemin/fichier.cur` ; 2. avec des **accolades** `@{C:/chemin avec espaces/fichier.cur}` (en Tcl, les accolades regroupent un texte contenant des espaces) ; 3. le **nom court 8.3** (`GetShortPathNameW` via `ctypes`, ancien format Windows de noms sans espaces, ex. `TESTPR~1`) ; 4. une **copie dans le dossier temporaire** (`tempfile.gettempdir()`, chemin généralement sans espaces).
- `_candidate_paths` est un **générateur** (fonction avec `yield`) : il **produit les chemins un par un, à la demande** — la copie temporaire (étape 4, coûteuse) n'est donc faite que si les trois premières ont échoué.
- Pour **tester** si Tk accepte un curseur sans l'appliquer à un vrai widget, on crée un `tk.Label` jetable (`probe`), on tente `probe.configure(cursor=candidate)` ; en cas d'`TclError` on passe au suivant ; on **détruit** la sonde à la fin.
- Le **résultat est mis en cache** (`_cache`) : on ne refait pas ces tests à chaque appel.
- **Repli** : si rien ne marche → `"fleur"` (la « rose des vents », curseur standard « déplacer »), et la **raison de l'échec est écrite dans la console** (`print(..., file=sys.stderr)`) pour que tu puisses diagnostiquer.
- `sys.platform.startswith("win")` : on ne tente le `.cur` que sous Windows. `ctypes` (module standard pour appeler des fonctions de **DLL** Windows) n'est utilisé ici que pour le nom court.
- **Les fichiers `.cur`** de `assets/cursors/` sont **ceux que tu remplaceras** par les tiens (même noms : `grab.cur`, `grabbing.cur`).

### `app_icon.py` — l'icône de la fenêtre
```python
ctypes.windll.shell32.SetCurrentProcessExplicitAppUserModelID("ts2.modmanager")
```
Sous Windows, la barre des tâches **regroupe** les fenêtres par « application » ; pour un script Python, l'application est `python.exe`, donc elle affiche l'icône de **Python**. Cette ligne déclare **un identifiant d'application à nous** (`AppUserModelID`) : Windows affiche alors **ton** icône.
```python
root.iconbitmap(default=str(ico))
```
`iconbitmap` définit l'icône de la fenêtre depuis un `.ico` ; `default=` l'applique **aussi aux fenêtres secondaires** (boîtes de dialogue Tk). Si le `.ico` est refusé (`TclError`), on tente le **PNG** : `ImageTk.PhotoImage(Image.open(png))` puis `root.iconphoto(True, photo)` (le `True` = « pour toutes les fenêtres »). **La référence est gardée** (`root._app_icon = photo`) — encore le piège 0.3.6. Si **rien** n'existe : on ne touche à rien → l'icône **plume** par défaut de Tk reste (ton demande de repli). Aucun échec n'est bloquant.
*Rappel :* l'icône **de l'exe** (explorateur Windows) est un réglage distinct de **PyInstaller** (`--icon`).

---

## 3.19 Les petites vues utilitaires

### 3.19.1 `image_viewer.py` — `load_photo` et la fenêtre d'agrandissement
```python
def load_photo(data: bytes, max_size) -> ImageTk.PhotoImage:
    image = Image.open(io.BytesIO(data))
    if image.mode not in ("RGB", "RGBA"):
        image = image.convert("RGBA")
    image.thumbnail(max_size)
    return ImageTk.PhotoImage(image)
```
- `io.BytesIO(data)` : un faux fichier à partir d'octets (voir 3.12).
- **Pillow permet de lire JPG/WEBP/…** alors que Tkinter seul ne sait lire que PNG/GIF : voilà **pourquoi Pillow est une dépendance**.
- `image.mode` : le « mode couleur » (`P` = palette, `CMYK`, `I;16`…). `ImageTk` gère mal certains modes ; on convertit en `RGBA` pour être sûr.
- `image.thumbnail(max_size)` : **réduit l'image sur place** pour qu'elle **tienne** dans `max_size` en **gardant les proportions** (et n'agrandit jamais). Aussi optimisée pour les JPEG (décodage partiel).

`class ImageViewer(tk.Toplevel)` : une **fenêtre secondaire** (`Toplevel`) pour agrandir une image avec ◀ ▶ (clavier ou boutons), **modale** :
- `self.transient(fenêtre_parente)` : la fenêtre est « attachée » à la principale (reste au-dessus, pas d'entrée séparée dans la barre des tâches).
- `self.wait_visibility()` puis `self.grab_set()` : **`grab_set` rend la fenêtre modale** (tous les clics vont à elle ; l'appli derrière est bloquée jusqu'à fermeture). **Il faut attendre qu'elle soit visible** (`wait_visibility`), sinon `grab_set` échoue (« window not viewable » sous Linux).
- Les images sont **chargées à la demande** : le constructeur reçoit une **fonction** `load_image(index) → octets` et non toutes les images (économie de mémoire).
- `(self._index - 1) % self._count` : l'opérateur **modulo** `%` fait **boucler** (de la 1re image, « précédent » va à la dernière).
- Touches : `self.bind("<Left>", lambda _e: self.previous())`. `<Escape>` ferme (`destroy`).
- Taille maximale : 70 % de l'écran (`winfo_screenwidth() * 0.7`).
- `except Exception` autour du chargement : une image corrompue affiche un message au lieu de planter. (Ici on attrape **large** car les erreurs possibles sont variées : une **exception de garde-fou** d'affichage.)

### 3.19.2 `crop_dialog.py` — le rognage de l'icône
Une fenêtre modale : on **déplace un carré** (clic/glisser) sur l'image, on règle sa **taille** avec un curseur (`ttk.Scale`, de 10 à 100 % du plus petit côté).
- **Affichage sans transparence Tk :** Tk ne sait pas faire de zones semi-transparentes simplement. Astuce : on prépare **deux versions** de l'image — normale (`_base`) et **assombrie** (`_dim`, via `ImageEnhance.Brightness(...).enhance(0.4)` = 40 % de luminosité) — puis à chaque déplacement on **recompose** : `out = self._dim.copy()` ; `out.paste(self._base.crop(carré), position)` (on **recolle** la zone normale sur le fond sombre) ; on trace un liseré blanc (`ImageDraw.rectangle`). Résultat : tout est sombre **sauf** le carré. L'image est recréée à chaque mouvement (`ImageTk.PhotoImage(out)`) et la référence gardée dans `self._photo`.
- **Échelle** : l'image affichée est réduite (`scale = min(560/largeur, 420/hauteur, 1.0)` : jamais agrandie). Les coordonnées souris sont **converties** en pixels de l'image d'origine (`event.x / self._scale`), et inversement pour dessiner. **Le résultat final (`result`) est exprimé en pixels de l'image ORIGINALE**, pas de la réduite.
- `fit_square_box` (3.12) garantit que le carré reste dans l'image.
- `ask_crop_box(parent, lang, path)` : ouvre l'image (`load_image`, renvoie `None` si illisible), crée la fenêtre, **`dialog.wait_window()`** (**bloque** jusqu'à ce que la fenêtre soit fermée) puis renvoie `dialog.result` (le carré, ou `None` si annulé).

### 3.19.3 `resource_labels.py`
Deux fonctions pour afficher des ressources lisiblement :
- `resource_label(lang, rid)` : niveaux → `lang.level_label(n)` (« 4. Le chantier ») ; autres → la clé de langue construite depuis la catégorie : `f"{rid.category.replace('/', '.')}.{rid.key}"` → `"screens.loading"` → « Chargement ». **Ajouter une ressource = ajouter une clé de langue** `catégorie.clé`.
- `describe_resources(lang, ids)` : résumé groupé « Niveaux : 1. X, 2. Y ; Écrans : Chargement » (`", ".join(liste)` rejoint les éléments avec une virgule ; `CATEGORY_ORDER` impose l'ordre Niveaux, Musiques, Effets sonores, Écrans, Cinématiques).
- `sorted(groups, key=lambda top: CATEGORY_ORDER.index(top) if top in CATEGORY_ORDER else 99)` : trie les groupes selon leur **position dans la liste d'ordre** (`list.index(x)` = position), les inconnus à la fin (99).

---

## 3.20 `app/views/resource_panel.py` — le panneau d'une catégorie de ressources

**Rôle :** le contenu d'un sous-onglet de « Ressources modifiées » (Niveaux, Écrans). **Une seule classe sert pour toutes les catégories** : seul le paramètre `category` change. C'est ce qui permet d'ajouter les Musiques ou les Cinématiques plus tard en quelques lignes.

Structure (une grille à 3 lignes) :
1. **Ligne 0 :** une liste déroulante (`ttk.Combobox(state="readonly")` = on ne peut **pas** y taper, seulement choisir) des ressources **pas encore ajoutées** + un bouton « Choisir le fichier… ».
2. **Ligne 1 :** un texte d'aide (« Double-cliquez sur une ligne… »).
3. **Ligne 2 :** le tableau des ressources ajoutées, dans un `ScrollableFrame` (3.16.1).

### `refresh()` — reconstruire le tableau
```python
for child in grid.winfo_children(): child.destroy()
```
On **détruit tous les widgets** du tableau puis on les **recrée** à partir de l'état du contrôleur. **Pourquoi pas modifier les lignes une à une ?** C'est un **choix de simplicité** assumé : reconstruire tout est plus court, plus sûr (aucun état à synchroniser) et assez rapide pour quelques dizaines de lignes. On appelle `refresh()` après chaque action (ajout, retrait, changement de fichier).
- Pour chaque ressource ajoutée : un `ttk.Label` pour son nom, un pour le nom du fichier, un `IconButton` poubelle (`lambda r=resource: self._on_remove(r)` — la **valeur par défaut** fige `resource` : piège 0.2.8). Le **double-clic** sur les deux libellés (`<Double-Button-1>`) appelle `_on_change(resource)`.
- `self._combo.configure(values=[...])` remplit la liste déroulante avec les libellés ; `self._combo.current(0)` sélectionne le premier. S'il ne reste plus rien à ajouter, on met un texte (« tout a déjà été ajouté ») et on **désactive** le bouton : `self._add_button.state(["disabled"])` (les `ttk` utilisent `.state([...])` plutôt que `state=` ; `"!disabled"` = « pas désactivé »).
- `self._table.inner.columnconfigure(0, weight=1, uniform="cols")` : `uniform="cols"` force les colonnes du même groupe à avoir **la même largeur**.

### `_pick_file` — la boîte « Ouvrir un fichier »
`filedialog.askopenfilename(parent=self, title=…, filetypes=[...])` ouvre l'explorateur Windows et renvoie le chemin choisi, **ou une chaîne vide `""` si on annule** (d'où le `if not file_text: return` partout). `filetypes` = liste de paires `(libellé, motif)` : on construit **un filtre sur l'extension attendue** (`*.ngn` ou `*.bmp`, selon la ressource) + « Tous les fichiers ».

### `_on_add`, `_on_change`, `_on_remove`
Ils appellent le **contrôleur** (`add_resource`, `change_resource_file`, `remove_resource`) ; ce qui est renvoyé (message d'erreur ou `None`) passe par `_show_error` ; puis `refresh()`. **Aucune règle ici** : l'extension, l'unicité sont vérifiées dans le contrôleur (3.15.3).

---

## 3.21 `app/views/image_strip.py` — la bande de miniatures

Un composant **passif** : il ne connaît pas les images. On lui donne `(nom, miniature)` via `set_items(...)` ; il prévient via `on_move(ancien, nouveau)` quand l'utilisateur déplace une image. Le travail de décodage et le cache sont dans `CreateModTab`.

**Construction (`set_items`)** : pour chaque image, une **cellule** = un `tk.Frame` contenant la miniature (`tk.Label(image=photo)`) et le nom (tronqué à 16 caractères avec « … »). `highlightthickness=2` + `highlightbackground=COULEUR` : le **liseré** du `Frame` sert de **contour bleu de sélection** (c'est la manière la plus simple d'avoir un contour qui ne change pas la taille). `self._photos` garde les références (0.3.6).

**Glisser-déposer horizontal** — le même algorithme que pour la liste des mods (3.23) :
1. **`_on_press`** : mémorise l'élément et la position de départ ; sélectionne.
2. **`_on_motion`** : tant qu'on n'a pas bougé de `DRAG_THRESHOLD = 6` pixels, rien ne se passe (**c'est ce qui distingue un simple clic d'un glisser**, sinon chaque clic légèrement tremblant déclencherait un déplacement). Au-delà : `_begin_drag` (grise l'original, crée le marqueur, change le curseur) puis `_update_drag` à chaque mouvement.
3. **`_update_drag`** : calcule la **position d'insertion** :
   ```python
   others = [i for i in range(len(self._cells)) if i != self._drag_index]
   self._drop_index = sum(1 for i in others if self._cells[i].winfo_x() + self._cells[i].winfo_width() / 2 < pointer_x)
   ```
   « Parmi **les autres** miniatures, combien ont leur **milieu à gauche du pointeur** ? » → c'est le **nombre d'éléments avant** celui qu'on déplace, donc sa **nouvelle position**. (On exclut l'élément déplacé pour ne pas le compter.) `pointer_x = x_root - inner.winfo_rootx()` : position de la souris **dans la bande** (en tenant compte du défilement : `winfo_rootx` change quand la zone défile).
   Le marqueur est placé à gauche de la miniature qui suivra (`cells[others[drop_index]].winfo_x()`), ou tout à droite s'il n'y en a pas.
4. **Défilement automatique** : si la souris est près du bord gauche/droit (`AUTOSCROLL_EDGE = 30` px) on programme `_autoscroll` toutes les 60 ms (`after(60, …)`) qui fait `canvas.xview_scroll(±1)` **et** rappelle `_update_drag` ; une variable `_autoscroll_job` empêche d'empiler plusieurs programmations.
5. **`_on_release`** : retire marqueur et curseur ; si l'élément a changé de place (`_drop_index != dragged`), appelle `on_move(dragged, drop_index)` — la vue appelle alors `controller.move_image`, puis **réaffiche** (`set_items`).
Le **curseur** : pendant le glisser, `_set_cursor` règle le curseur de **toute la fenêtre** (`self.winfo_toplevel().configure(cursor=…)`) **et** de chaque cellule (qui ont leur propre curseur « main » et ne le « laisseraient » pas passer).

---

## 3.22 `app/views/create_mod_tab.py` — l'onglet « Créer un mod »

**Rôle :** le formulaire (création **et** modification). **Vue passive** : tout ce qui est règle est dans le contrôleur.

### Construction (`_build_ui`) — la disposition en grille
L'onglet est un `ttk.Frame` en **grille** (0.3.3) de 5 lignes : (0) langue + bandeau de modification ; (1) section « Informations » ; (2) « Ressources modifiées » ; (3) « Images » ; (4) pied de page (« * champs obligatoires » + boutons).
- **Une seule ligne s'étire avec la fenêtre : la 2** (`self.rowconfigure(2, weight=1)`). **Pourquoi ?** Si plusieurs lignes se partagent l'espace, les sections grandissent de façon imprévisible (ce qui causait le bug des boutons ▲▼).
- **« Informations »** : champs `Entry` liés à des `StringVar` (nom, auteur, version), `Text` pour description et avertissement ; **à droite**, l'aperçu d'icône (`Avatar`) avec « Choisir une icône… » / « Retirer l'icône ». Le bouton « Retirer » est grisé s'il n'y a pas d'icône (`_refresh_logo`).
- **Ligne du haut** : un bandeau bleu « Modification du mod X » (affiché seulement en modification : `grid()` / `grid_remove()` — `grid_remove` **mémorise** la position pour le ré-affichage) et la liste déroulante de **langue du contenu** à droite.
- **« Ressources modifiées »** : un `ttk.Notebook` (sous-onglets). `for category in CATEGORY_ORDER:` crée un onglet par type ; si la catégorie est dans `SUPPORTED_CATEGORIES = {"levels","screens"}` → un `ResourcePanel` (3.20), sinon un cadre avec « Bientôt disponible » (**c'est ici qu'on activera les Musiques, etc.** : voir recette 5.3).
- **« Images »** : la bande de miniatures + les boutons (Ajouter, Retirer, flèches carrées).

### `_refresh_all`, `_refresh_mode`, `_refresh_logo`
- `_refresh_all` : langue, mode, panneaux, images, logo — appelée au démarrage et à chaque `EDIT_STATE_CHANGED`.
- `_refresh_mode` : bascule texte du bouton principal (« Créer le mod » ↔ « Enregistrer les modifications »), bandeau, bouton « Annuler la modification ».

### Les textes multilingues côté vue
- `_current_texts()` lit les champs et fabrique un `ModTexts(nom, description, avertissement)`. `self._description.get("1.0", "end-1c")` : `Text.get(début, fin)` ; `"1.0"` = ligne 1, caractère 0 ; `"end-1c"` = fin **moins 1 caractère** (Tk ajoute toujours un retour à la ligne final invisible, qu'on retire).
- `_fill_texts(texts)` : écrit dans les champs. `_set_text` : `delete("1.0","end")` puis `insert("1.0", texte)`.
- `_on_language_selected` : quand on change la langue dans la liste déroulante → `controller.switch_language(textes_affichés, nouveau_code)` renvoie les textes de la nouvelle langue → `_fill_texts`. (`self._language_combo.current()` = **index** sélectionné ; on le traduit en code via `self._language_codes[index]`.)

### `_on_edit_state_changed(mod=None)`
Reçoit l'événement : remplit (ou vide) auteur et version, **vide le cache de miniatures** (`_thumb_cache.clear()`), remplit les textes via le contrôleur, puis `_refresh_all`.

### Les images
`_refresh_images(select)` construit la liste `(nom, miniature)` :
```python
key = (editing, str(source.path) if source.path is not None else source.member)
if key not in self._thumb_cache:
    data = self._controller.image_bytes(index)
    self._thumb_cache[key] = load_photo(data, THUMB_SIZE) if data else None
```
- **Le cache des miniatures** : décoder une grande photo (plusieurs Mo) est **lent** ; sans cache, chaque réordonnement ou ajout d'une image **re-décoderait toutes les images** (la fenêtre se figerait). Clé = (mod en cours d'édition, chemin) : le même nom de fichier dans deux mods différents donnerait sinon la même clé.
- `except Exception` : une image illisible → miniature `None` → la bande affiche un « ? ».
`_move_selected_image(delta)`, `_on_remove_images`, `_on_image_moved` : traduisent les actions en appels au contrôleur puis `_refresh_images(select=…)` pour **conserver la sélection**.

### Le logo
`_on_choose_logo` : (1) boîte de choix d'image ; (2) `controller.check_logo_source` (l'image est-elle lisible ?) ; (3) `ask_crop_box` (fenêtre de rognage) → `box` ; (4) `controller.set_logo(chemin, box)`. Si une étape renvoie une erreur → boîte d'erreur ; `_refresh_logo()` à la fin.

### `confirm_leave()` — « êtes-vous sûr de quitter ? »
Appelée par `MainWindow` quand on quitte cet onglet (3.28). `if not controller.is_dirty(...): return True` (rien à perdre). Sinon `messagebox.askyesno(titre, message, icon="warning", parent=self)` (boîte **Oui/Non**) ; si oui → `controller.reset()` (perd la saisie) et `True` ; sinon `False` (on reste). Deux messages différents selon qu'on **modifie** un mod ou qu'on en **crée** un.

### `_on_save` et `_confirm_conflicts`
`_on_save` : mémorise `was_editing`, appelle `controller.save(...)`, puis selon le résultat `(mod, erreur)` : affiche l'erreur, **ne fait rien** si `(None, None)` (annulé), ou un message de succès (« créé » / « enregistré »). Le **formulaire n'est pas vidé ici** : c'est `reset()` du contrôleur qui publie l'événement, et `_on_edit_state_changed` vide les champs (**un seul chemin** pour vider le formulaire = moins de bugs).
`_confirm_conflicts` : construit le texte de la fenêtre de conflit (liste des mods actifs concernés et de leurs ressources via `describe_resources`) et renvoie le booléen de `askyesno`. C'est **cette fonction** qu'on passe au contrôleur comme callback.

---

## 3.23 `app/views/mod_list_tab.py` — l'onglet « Liste des mods » (le plus gros fichier de vue)

### 3.23.1 Les constantes du début
Des **couleurs** (`DOT_ACTIVE`, `ROW_SELECTED`…), des **tailles** (`LIST_ICON_SIZE = 26`, `LIST_AVATAR_SIZE = 40`…), `DRAG_THRESHOLD = 6`, `AUTOSCROLL_EDGE = 28`, `ACTION_BUTTON_WIDTH = -16`. **Pourquoi des constantes nommées au lieu de nombres dans le code ?** Pour ajuster **l'apparence en un seul endroit** (« les icônes sont trop petites » → changer `LIST_ICON_SIZE`) et pour que le code se lise (`DOT_ACTIVE` plutôt que `"#2e9e44"`).
`ACTION_BUTTON_WIDTH = -16` : la **largeur d'un `ttk.Button`**, en caractères. **Un nombre négatif signifie « largeur MINIMALE »** (Tk : « si négatif, spécifie une largeur minimale ») : tous les gros boutons ont au moins 16 caractères de large, et s'élargissent si le texte est plus long (utile pour d'autres langues).

### 3.23.2 `_Row` — l'enregistrement d'une ligne
```python
@dataclass
class _Row:
    frame: tk.Frame; dot: tk.Canvas; dot_id: int; grip: tk.Canvas; paintable: list
```
Un `dataclass` qui regroupe **les widgets d'une ligne de la liste** : le cadre, le canvas de la pastille (+ l'identifiant de l'**ovale** dessiné dedans pour changer sa couleur), la poignée, et `paintable` = **la liste de tous les widgets dont la couleur de fond doit changer** quand la ligne est sélectionnée/grisée. Pourquoi ? Une ligne = ~10 widgets imbriqués ; pour la colorer, il faut tous les colorer (un `Frame` ne transmet pas sa couleur à ses enfants).

### 3.23.3 `__init__`
- **Polices** : `base = tkfont.nametofont("TkDefaultFont")` récupère la police par défaut du thème ; `.copy()` en fait **une copie modifiable** (`configure(weight="bold")`) sans toucher à la police de tout le programme. On garde les copies en attributs (sinon supprimées par le ramasse-miettes).
- `ttk.Style().configure("Action.TButton", padding=(14, 5))` : crée/modifie un **style** nommé `Action.TButton` (le suffixe `.TButton` = « dérivé de TButton »). Les trois gros boutons (Importer/Exporter/Activer) utilisent ce style : **mêmes marges** pour tous (réglage unique).
- **Abonnements** : `bus.subscribe(Events.X, self._on_..., owner=self)`. `owner=self` permet à `MainWindow` de **retirer d'un coup** tous les abonnements de cet onglet avant de le détruire (3.28, 4.11).
- Variables d'état : `_selected_id`, `_rows` (dict `mod_id → _Row`), `_order` (identifiants dans l'ordre affiché), variables du glisser (`_drag_id`, `_dragging`, `_drop_index`…), `_thumb_refs`.

### 3.23.4 `_build_ui` — la mise en page
- **`ttk.PanedWindow(orient="horizontal")`** : deux panneaux **séparés par une barre déplaçable** (tu peux tirer la séparation). `paned.add(left, weight=0)` : le panneau de gauche **ne s'étire pas** ; `add(right, weight=1)` : celui de droite prend tout l'espace en plus.
- **`left.pack_propagate(False)`** (voir 3.16.7) : le panneau de gauche **garde sa largeur de 340 px** au lieu de s'ajuster à son contenu.
- **Barre d'outils** : « Importer un mod » à gauche (`pack(side="left")`) et la flèche de rafraîchissement **à droite** (`pack(side="right")`) ; entre les deux, de l'espace libre.
- **Recherche** : un `Label`, une `Entry` liée à `self._search_var`. **`trace_add("write", lambda *_: self._apply_filter())`** : à **chaque** modification du texte (chaque frappe), on refiltre. `lambda *_:` accepte les trois arguments que Tk passe à une trace (on les ignore).
- **Liste** : un `ScrollableFrame` vertical.
- **Panneau de droite** : deux états : `self._placeholder` (message « Sélectionnez un mod ») et `self._details` (la fiche). Une **grille** en lignes : 0 en-tête, 1 message « dossier du jeu requis », 2 avertissement de l'auteur, 3 description (**s'étire**), 4 galerie, 5 ressources (**s'étire**).
- **En-tête** : icône du mod, nom (grande police) + « par X · Version Y », boutons Exporter / Activer à droite. La colonne 1 a `weight=1` : elle prend l'espace, ce qui **repousse les boutons contre le bord droit**.
- **L'avertissement de l'auteur** : un `tk.Frame` coloré (la couleur de la bordure) avec `padx=3, pady=3` : **le remplissage (padding) du cadre extérieur est la bordure** ; on y met un second cadre de fond normal (`inside`). C'est l'astuce classique pour avoir une **bordure de couleur et d'épaisseur choisies** (les `Frame` n'ont pas de bordure colorée simple). À l'intérieur : l'icône panneau 40 px, un titre en gras et le message en gras.
- **Description** : `tk.Text(state="disabled")` = zone de texte **non éditable** ; pour y écrire, on la passe en `"normal"`, on `delete`/`insert`, puis on la repasse en `"disabled"` (voir `_show_details`).
- **Ressources concernées** : un `tk.Listbox` + barre de défilement (reliée dans les deux sens, comme 3.16.1).

### 3.23.5 La liste de gauche : `_refresh_list`, `_create_row`
`_refresh_list` : détruit toutes les lignes, lit `self._controller.mods`, remplit `_order`, crée une ligne par mod (`_create_row`), prépare le label « aucun résultat », puis `_paint_rows`, `_show_details`, `_apply_filter`.

**`_create_row(mod)`** — une ligne = **un `tk.Frame` en grille de 4 colonnes** :
`[poignée] [icône] [nom + pastille / auteur] [crayon][poubelle]`
- La colonne 2 (texte) a `weight=1` : elle s'étire, les boutons restent à droite.
- Le **bloc texte** : un cadre `top_line` avec le nom (`tk.Label`, gras) et **la pastille à sa droite** (`tk.Canvas` de 12 px avec `create_oval` ; `dot_id` = identifiant de l'ovale pour **changer sa couleur** : `itemconfigure(id, fill=…)`), puis l'auteur en dessous.
- Les boutons crayon/poubelle sont **côte à côte** (`pack(side="left")`), colorés selon ta demande.
- **Les liaisons (`bind`) sur chaque widget de la zone gauche** :
  ```python
  for widget in (frame, grip, avatar, text_block, top_line, name, dot, author):
      widget.bind("<ButtonPress-1>",   lambda e, mod_id=mod.mod_id: self._on_press(e, mod_id))
      widget.bind("<B1-Motion>",       self._on_motion)
      widget.bind("<ButtonRelease-1>", self._on_release)
      widget.bind("<Double-Button-1>", lambda _e, mod_id=mod.mod_id: self._on_row_double_click(mod_id))
  ```
  **Pourquoi lier chaque widget et pas seulement le cadre de la ligne ?** En Tk, un événement est reçu **par le widget le plus bas sous la souris** (le `Label` du nom), **pas** par le cadre qui le contient (les événements ne « remontent » pas aux parents comme en HTML). Pour que **toute la zone** à gauche des boutons réagisse (ta demande), on lie **tous** ses widgets. Les **boutons crayon/poubelle ne sont pas dans la liste** : un clic dessus ne lance donc pas de glisser/sélection.
  Le `mod_id=mod.mod_id` fige la valeur (piège 0.2.8).
- Retourne un `_Row` regroupant tous les widgets.

### 3.23.6 `_paint_rows`, `_select`, `_current_mod`, `_texts`
- `_paint_rows` : pour chaque mod, fond = bleu clair si sélectionné sinon la couleur normale ; applique **à chaque widget de `paintable`** (`widget.configure(background=…)`) ; pastille verte si actif, rouge sinon (`self._controller.is_active(mod)`).
- `_select(mod_id)` : mémorise, repeint, `_show_details`.
- `_texts(mod)` : `mod.localized(self._lang.language)` — les textes **dans la langue d'affichage** (3.11).

### 3.23.7 La recherche : `_matches` et `_apply_filter`
```python
def _matches(self, mod, query):
    if query.startswith("by:"):       return query[3:].strip() in mod.author.casefold()
    if query.startswith("version:"):  return mod.version.casefold().startswith(query[8:].strip())
    return query in self._texts(mod).name.casefold()
```
- La requête est déjà **normalisée** : `_search_query()` = `self._search_var.get().strip().casefold()`. **`casefold()`** est une version « agressive » de `lower()` pour comparer sans tenir compte de la casse (gère mieux certains cas, comme `ß` allemand).
- `query[3:]` : **tranche** — « à partir du 4e caractère » (retire `by:`). `a in b` pour du texte = « `a` est une sous-chaîne de `b` ».
- Ordre des tests : on regarde d'abord si la requête commence par un préfixe spécial ; sinon on filtre sur le **nom affiché**. Une valeur vide (`by:`) donne `"" in …` = **toujours vrai** (donc n'élimine rien).
- `version:` utilise `startswith` : `1.3` trouve `1.3.4` mais pas `11.3`.
```python
def _apply_filter(self):
    if not self._rows: return
    visible = [mod_id for mod_id in self._order if not query or self._matches(by_id[mod_id], query)]
    for mod_id in self._order: self._rows[mod_id].frame.pack_forget()
    self._no_results.pack_forget()
    for mod_id in visible: self._rows[mod_id].frame.pack(fill="x")
    if query and not visible: self._no_results.pack(...)
```
**Cacher / réafficher** (`pack_forget` / `pack`) **plutôt que détruire/recréer** : c'est instantané et garde la sélection. On **retire toutes** les lignes puis on **remet les visibles dans l'ordre** (c'est ce qui conserve l'ordre).

### 3.23.8 Le glisser-déposer des mods — l'algorithme complet
Phases (états dans `_drag_id`, `_dragging`) :
1. **`_on_press`** : sélectionne la ligne, mémorise l'identifiant et la position de départ (`event.y_root`).
2. **`_on_motion`** : ignore si **recherche active** (pendant un filtre, la liste affichée n'est qu'**une partie** de l'ordre complet : réordonner serait ambigu) ; ignore tant que le déplacement < `DRAG_THRESHOLD` ; au franchissement → `_begin_drag`, puis `_update_drag` à chaque mouvement.
3. **`_begin_drag`** : `self._dragging = True` ; crée l'`InsertionMarker` (3.16.6) ; **grise la ligne d'origine** (`widget.configure(background=DRAG_DIM)` sur tous ses `paintable`) ; règle le **curseur** (poing fermé, 3.18).
4. **`_update_drag`** : calcule la **position d'insertion** (nombre d'autres lignes dont le milieu est au-dessus du pointeur), place le marqueur au-dessus de la ligne suivante (ou tout en bas), et lance le **défilement auto** près des bords haut/bas.
5. **`_on_release` → `_end_drag`** : détruit le marqueur, annule le défilement auto, restaure les curseurs et couleurs, puis calcule `new_order = others[:drop_index] + [drag_id] + others[drop_index:]` (**tranches de listes** : on découpe « les autres » en deux au point d'insertion et on glisse l'élément au milieu). **Si l'ordre a changé** : on **ré-empile** les lignes (`pack_forget` toutes puis `pack` dans le nouvel ordre) et on appelle `controller.set_order(new_order)` qui enregistre dans `mod_order.json`.
**Pourquoi l'ordre n'est modifié qu'au relâchement ?** Pendant le glisser on n'a besoin que d'un **indicateur visuel** ; réordonner réellement les widgets à chaque pixel serait lent et saccadé.
**Le curseur pendant le glisser** (`_set_drag_cursor`) : on règle le curseur de **la fenêtre entière** (`self.winfo_toplevel().configure(cursor=…)`) : tous les widgets **sans curseur propre** l'héritent. Les poignées (qui ont un curseur propre « main ouverte ») sont réglées à part.

### 3.23.9 `_show_details` — afficher la fiche du mod sélectionné
- Aucun mod sélectionné : on affiche le `_placeholder` (`pack`) et on cache `_details` (`pack_forget`).
- Sinon : met à jour l'icône, le titre, « par X · Version Y » (concaténation conditionnelle : `if mod.version: subtitle += " · " + …`), l'avertissement (`grid()` / `grid_remove()` selon qu'il y en a un), la description (voir 3.23.4), la galerie (`_fill_gallery`), les ressources (`_fill_resources`), le bouton (`_refresh_toggle`).
- `_fill_resources` : regroupe par type et insère d'abord un **titre de groupe en bleu** (`itemconfigure("end", foreground=…)`) puis les éléments précédés de 4 espaces (indentation).
- `_fill_gallery` : crée un `ttk.Label` par image, avec la miniature (`load_photo(octets, THUMB_SIZE)`), cliquable (`bind("<Button-1>", lambda … m=mod, i=index: self._open_viewer(m, i))`), et garde les références (`_thumb_refs`, piège 0.3.6). **En cas d'image illisible → un « ? »** (jamais de plantage).
- `_refresh_toggle` : le texte du bouton (« Activer » / « Désactiver ») ; **grisé** (`.state(["disabled"])`) **et message d'avertissement affiché** si `controller.can_toggle()` est faux.

### 3.23.10 Les actions
- `_on_toggle` → `controller.toggle(mod, self._confirm_conflicts)` ; erreur → `messagebox.showerror`.
- `_on_row_double_click(mod_id)` : **le double-clic = le bouton Activer/Désactiver** : si `can_toggle()` → `_select(mod_id)` puis `_on_toggle()` (le bouton de droite se met à jour via `MOD_STATE_CHANGED`). *Remarque technique :* un double-clic envoie **d'abord** un `<ButtonPress-1>` (premier clic) puis `<Double-Button-1>` (le deuxième) : Tk choisit le **liaison la plus spécifique** pour le 2ᵉ événement, d'où le fonctionnement sans conflit avec le début de glisser.
- `_on_import` : `filedialog.askopenfilenames(...)` (**avec un `s`** = plusieurs fichiers possibles) ; `_import_files(files)` : `controller.import_mods(...)`, **sélectionne le dernier mod importé**, et construit la **fenêtre de bilan** (liste des réussites puis des échecs avec leur raison) : `showinfo` si tout va bien, `showerror` si tout a échoué, `showwarning` sinon. **Un seul mod importé sans problème → pas de fenêtre** (la sélection suffit).
- `_on_export` : `filedialog.asksaveasfilename(initialfile=…, defaultextension=".zip")` (boîte « Enregistrer sous »).
- `_on_delete` : fenêtre de confirmation `askyesno` (avec un avertissement supplémentaire si le mod est actif), puis `controller.delete_mod`.
- `_confirm_conflicts` : texte de la fenêtre de conflit.

### 3.23.11 Les réactions aux événements
`_on_mods_changed` : `controller.reload()` puis `_refresh_list()` — **la vue ne lit jamais le disque elle-même** (c'est le contrôleur) ; `_on_state_changed` : `_paint_rows` + `_refresh_toggle` ; `_on_game_path_changed` : `_refresh_toggle`. Toutes ont `**_: object` (3.4).

---

## 3.24 `settings_tab.py`, `help_tab.py`, `about_tab.py`

### `settings_tab.py` — Paramètres
Deux `ttk.LabelFrame` (**cadres avec titre**) : (1) **Dossier du jeu** : un `ttk.Entry(state="readonly")` (affiche le chemin, **non éditable** : on passe par « Parcourir ») + bouton `filedialog.askdirectory(initialdir=…, mustexist=True)` (**sélecteur de DOSSIER**) ; le résultat va à `controller.set_game_path` ; si invalide → boîte d'erreur. Un libellé coloré dit **✔ valide / ✘ invalide** (`_refresh`, appelée aussi sur `GAME_PATH_CHANGED`). (2) **Langue préférée** : une `Combobox` remplie avec les **noms** des langues (« Français (France) ») mais qui traduit l'index choisi en **code** (`self._language_codes[index]`) ; `<<ComboboxSelected>>` → `set_preferred_language` → **changement immédiat** (3.6, 2.4).
- `self._path_var = tk.StringVar()` + `textvariable=` : la variable **alimente** l'`Entry` en lecture seule.

### `help_tab.py` — Aide
Contenu **provisoire** : une section « Informations » (3 puces) et une « FAQ » (3 questions/réponses) tirées de clés `help.info_1..3`, `help.q1..3`, `help.a1..3`. `ITEM_COUNT = 3` : en augmentant ce nombre et en ajoutant les clés dans les fichiers de langue, la page s'agrandit. Le tout est dans un `ScrollableFrame` pour pouvoir **grossir sans refaire la mise en page**. `wraplength=900` : largeur de retour à la ligne des textes.

### `about_tab.py` — À propos
Deux sections encadrées : **Crédits** et **Licence**.
- **Mots cliquables au milieu d'une phrase** : la phrase `"Application développée par {author} ({handle})."` est **découpée** avec une expression régulière : `re.split(r"(\{\w+\})", template)` coupe le texte **en gardant** les `{nom}` (grâce aux **parenthèses de capture**) → `["Application développée par ", "{author}", " (", "{handle}", ")."]`. Pour chaque morceau : si c'est un `{nom}` connu → un **lien** (`ttk.Label` bleu souligné, `cursor="hand2"`, qui ouvre `webbrowser.open(url)` au clic) ; sinon → un `Label` normal. Les morceaux sont **posés côte à côte** (`pack(side="left")`). **Ça marche dans toutes les langues**, même quand l'ordre des mots change (le modèle de phrase vient du fichier de langue).
  `re.fullmatch(r"\{(\w+)\}", part)` : le motif doit correspondre à **tout** le morceau ; `group(1)` = le contenu des parenthèses (le nom).
- **La remarque de licence** (long paragraphe) : un `Label` dont `wraplength` est **recalculé à chaque changement de largeur** : `licence.bind("<Configure>", lambda event: note.configure(wraplength=max(200, event.width - 40)))`.
- **Historique important (voir 4.12)** : j'avais d'abord utilisé un widget `Text` à hauteur automatique ; **il rendait le changement de langue lent** (jusqu'au « Ne répond pas ») → remplacé par cette version.

---

## 3.25 `app/views/main_window.py` — l'assemblage et la reconstruction

### `__init__`
Garde les références, règle la taille (`root.geometry("1150x800")`, `root.minsize(900, 760)`), appelle `_build()`, **s'abonne** à deux événements (`EDIT_STATE_CHANGED`, `LANGUAGE_CHANGED`) avec `owner=self` (cet objet **ne sera pas détruit**, c'est lui qui reconstruit).
- `root.minsize(900, 760)` : taille **minimale** de la fenêtre. 760 = la hauteur nécessaire pour que le formulaire de création **ne soit jamais rogné** (testé avec images ajoutées).

### `_build(selected_index=0)`
Crée le `ttk.Notebook` (**les onglets**) et les cinq onglets : `ModListTab`, `CreateModTab`, `SettingsTab`, `HelpTab`, `AboutTab`, les ajoute dans l'ordre (`notebook.add(widget, text=titre)`), sélectionne l'onglet voulu. Puis le **garde-fou de sortie** :
```python
self._previous_tab = self._notebook.nametowidget(self._notebook.select())
self._notebook.bind("<<NotebookTabChanged>>", self._on_tab_changed)
```
`notebook.select()` renvoie le **nom** (texte) de l'onglet actif ; `nametowidget(nom)` retrouve **l'objet widget** correspondant.

### `_on_tab_changed` — confirmer en quittant l'onglet de création
```python
selected = self._notebook.nametowidget(self._notebook.select())
if self._previous_tab is self._create_tab and selected is not self._create_tab:
    if not self._create_tab.confirm_leave():
        self._notebook.select(self._create_tab)    # on reste
        return
self._previous_tab = selected
```
**La difficulté :** un `ttk.Notebook` **n'a pas** d'événement « avant de changer d'onglet, veux-tu refuser ? ». L'événement `<<NotebookTabChanged>>` arrive **après** le changement. Notre astuce : **on laisse changer, puis on revient** (`select(self._create_tab)`) si l'utilisateur répond « non ». Le retour **redéclenche** l'événement, mais alors `selected is self._create_tab` → on mémorise simplement `_previous_tab` : pas de boucle. `is` / `is not` = comparaison d'**identité** (« le même objet »).

### `_on_edit_state_changed(mod=None)`
Si `mod is not None` (on démarre une modification) → `notebook.select(self._create_tab)` : bascule sur l'onglet du formulaire.

### Changement de langue : `_on_language_changed` et `_rebuild`
```python
def _on_language_changed(self, **_):
    self._root.after_idle(self._rebuild)

def _rebuild(self):
    selected_index = self._notebook.index(self._notebook.select())
    for tab in (self._list_tab, self._create_tab, self._settings_tab):
        self._bus.unsubscribe_owner(tab)
    self._notebook.destroy()
    self._build(selected_index)
```
- **`after_idle`** : on **reporte** la reconstruction à « dès que Tk est libre », car l'événement qui l'a déclenchée vient d'un clic **dans la liste déroulante des langues, qui fait partie d'un onglet qu'on va détruire**. Détruire un widget **pendant qu'il traite son propre événement** est dangereux (le code qui suit dans le même gestionnaire toucherait des widgets détruits).
- On retient le **numéro** de l'onglet actif (`notebook.index(...)`) pour **revenir sur le même onglet** après reconstruction (tu restes dans Paramètres).
- `unsubscribe_owner(tab)` **avant** de détruire (3.4, 4.11).
- `notebook.destroy()` détruit le carnet **et tous ses enfants** (onglets, boutons…), puis `_build` recrée tout avec la nouvelle langue.

---

## 3.26 Les fichiers qui ne sont pas du Python

### `lang/fr_FR.json`, `lang/en_GB.json` — les textes
Un JSON **imbriqué** : `{"mod_list": {"enable": "Activer", ...}, "errors": {...}, "levels": {"1": "La maison d'Andy", ...}}`.
- `"_meta": {"language_name": "Français (France)"}` : le nom qui s'affiche dans les listes de langues.
- Les `{nom}` dans les textes (`"par {author}"`) sont des **paramètres** remplacés par `t(clé, author=…)` (3.6). **Ils doivent exister à l'identique dans toutes les langues** (c'est la première chose à vérifier quand on traduit).
- Un `\n` dans un texte = retour à la ligne.
- Pour **ajouter un texte** : ajouter la clé dans **les deux fichiers** (une clé absente d'une langue retombe sur l'anglais, puis sur la clé brute).
- Familles de clés : `app_data.*` (titre, onglets), `common.*`, `mod_list.*`, `create_mod.*`, `settings.*`, `errors.*` (**toutes les erreurs du modèle**, avec leurs `{paramètres}`), `levels.1..15`, `screens.*`, `resource_types.*`, `resource_item.*`, `help.*`, `about.*`, `crop.*`, `image_viewer.*`.

### `assets/game_resources.json` — la table des ressources
Voir 1.4.2 et 3.10. C'est **toi** qui la maintiens : les erreurs de chemin y sont les plus faciles à faire (comme les niveaux 11–15) et les plus visibles (message « Dossier introuvable dans le jeu »).

### `requirements.txt`
`Pillow>=10.0` : la **seule** dépendance externe. À installer avec `pip install -r requirements.txt`. Tout le reste est fourni avec Python. (`tkinter` est inclus dans l'installateur officiel de Python pour Windows.)

---

# PARTIE 4 — Le catalogue des difficultés techniques

> Pour chaque point : **le symptôme**, **la cause**, **la solution retenue**, **pourquoi pas autrement**. C'est la partie qui répond à « pourquoi c'est codé de façon tordue ici ? ».

### 4.1 Les images qui disparaissent (Tkinter)
- **Symptôme :** une icône/miniature s'affiche puis devient vide, ou ne s'affiche jamais.
- **Cause :** Tk n'est pas « propriétaire » de l'image côté Python. Si le **dernier objet Python** qui la référence est détruit (ramasse-miettes), Tk perd l'image.
- **Solution :** toujours **conserver une référence** : cache d'icônes (3.17), `self._photo`, `self._thumb_refs`, `root._app_icon`.
- **Reconnaître le problème :** une image qui marche dans une fonction et pas ailleurs → une variable locale `photo` qui meurt à la fin de la fonction.

### 4.2 `lambda` dans une boucle (capture tardive)
Voir 0.2.8. **Symptôme :** tous les boutons d'une liste agissent sur le **dernier** élément. **Solution :** `lambda e, x=x: …` (valeur par défaut) partout dans les boucles qui créent des widgets.

### 4.3 Les zones qui défilent
Voir 3.16.1 : (a) **pas de cadre défilant natif** → montage Canvas + Frame ; (b) **`scrollregion` plus petite que la fenêtre** → contenu « tirable » dans le vide → corrigé par `max(contenu, fenêtre)` ; (c) la molette doit viser **la zone sous la souris** → un `bind_all` unique + recherche du parent ; (d) `event.widget` peut être un `str` (popups) → ancrage sur une zone vivante.

### 4.4 Un `ttk.Button` qui s'étire
Voir 3.16.7. **Règle générale à retenir :** en grille, un widget avec `sticky="nsew"` **s'étire** ; avec `sticky="n"` il garde sa taille. Et un conteneur **s'adapte à son contenu** (`pack_propagate`/`grid_propagate`) sauf si on le désactive. Une ligne de grille avec **`weight`** reçoit l'espace en trop ; **n'en mettre qu'à la ligne qui doit s'étirer**.

### 4.5 Les événements Tk ne « remontent » pas aux parents
Un clic est reçu par le widget **le plus profond** sous la souris. Pour qu'une ligne entière réagisse, on **lie chaque widget** de la ligne (3.23.5). Les boutons crayon/poubelle sont volontairement **exclus** de la liste.

### 4.6 Impossible de « refuser » un changement d'onglet
Voir 3.25 : on laisse changer puis on **revient** si l'utilisateur refuse.

### 4.7 Les particularités de Windows pour les fichiers
- **On ne peut pas remplacer/supprimer un fichier ouvert** → on ferme toujours (`with`, `old_archive.close()`) **avant** `os.replace`.
- **`os.rename` refuse d'écraser** une destination existante sous Windows ; **`os.replace` écrase** : c'est donc `os.replace` partout.
- **Noms insensibles à la casse** (`A.png` = `a.png`) → comparaisons en minuscules (3.13 `_allocate_image_names`).
- **Caractères interdits** dans un nom (`< > : " / \ | ? *`) et **noms finissant par un point/espace** → nettoyage (`slugify`, `_allocate_image_names`).
- **Chemins longs** (limite ~260 caractères) → on tronque les noms.
- **Retour à la ligne** : on lit/écrit toujours en **UTF-8** explicite (`encoding="utf-8"`), car l'encodage par défaut de Windows peut abîmer les accents.

### 4.8 Écrire sans jamais laisser un fichier à moitié écrit
Voir 3.13 (`save_mod`) et 3.14 (`_apply`) : **fichier temporaire + `os.replace`**, et pour l'activation **copie de tout en temporaire, puis renommages**. **Pourquoi pas écrire directement ?** Un plantage ou un disque plein laisserait un fichier tronqué (mod corrompu, NGN de jeu cassé).

### 4.9 Les « traînées » pendant le glisser-déposer
- **Symptôme (v5.1) :** en bougeant vite un mod, une trace restait derrière.
- **Cause :** je déplaçais une **copie flottante** (cadre complexe avec images et textes) avec `place` ; Tk redessinait trop lentement.
- **Solution :** ne déplacer que **trois cadres colorés vides** (la ligne d'insertion). Le reste ne bouge pas.
- **Leçon :** en Tk, **déplacer peu de pixels et peu de widgets** est la clé des animations fluides.

### 4.10 Les curseurs `.cur` et les chemins avec espaces
Voir 3.18. Tk lit mal certains chemins pour `cursor="@fichier.cur"`. On essaie plusieurs formes ; **repli sur « fleur »** et message console.

### 4.11 Reconstruire l'interface au changement de langue
- **Pourquoi reconstruire plutôt que « mettre à jour les textes » ?** Les textes sont fixés **à la création** de chaque widget (`text=t("…")`). Les mettre à jour demanderait de **garder une référence vers chaque widget textuel** (des centaines) et de les reprogrammer : lourd et fragile. Reconstruire (détruire + recréer) est **plus simple et plus sûr** — à condition que ce soit rapide (4.12).
- **Les pièges rencontrés :**
  1. Les anciens onglets étaient **détruits** mais restaient **abonnés** au bus → le bus appelait des fonctions sur des widgets morts → erreurs. **Solution :** `owner` + `unsubscribe_owner` (3.4).
  2. Détruire pendant le traitement de l'événement qui vient de l'onglet → `after_idle` (3.25).
  3. Chaque reconstruction **empilait** une liaison molette → liaison **globale unique** + `WeakSet` (3.16.1).
  4. L'état du formulaire était perdu → il vit **dans le contrôleur**, pas dans la vue (3.15.3).

### 4.12 La lenteur du changement de langue (« Ne répond pas »)
- **Symptôme (v5.1) :** changer de langue prenait plusieurs secondes, parfois « Ne répond pas ».
- **Méthode :** j'ai **mesuré**. J'ai obtenu une vraie version de Tk (sous Linux, avec un écran virtuel `xvfb`), lancé l'application avec des mods de test et utilisé le **profileur** de Python (`cProfile`) : il liste **où le temps passe**. 72 % du temps dans un seul appel : `Text.count(..., "displaylines")` de l'onglet « À propos » (mesure de la hauteur de texte avec retours à la ligne, très coûteuse).
- **Solution :** réécrire l'onglet avec des `Label` (3.24). Résultat : de ~220 ms à ~35 ms.
- **Leçons :** (1) **ne jamais deviner** une lenteur : mesurer ; (2) rappel : tout ce qui s'exécute dans un callback bloque la fenêtre (0.3.1).

### 4.13 La sécurité des archives (« zero trust »)
Une archive peut venir d'un inconnu. Mesures (toutes dans 3.11–3.13) : jamais d'`extractall` ; on **lit** uniquement des membres dont le **nom est vérifié** ; noms **canoniques** imposés (`levels/level4.ngn`) ; code de langue validé par **regex stricte** ; **plafonds de taille** (JSON 1 Mo, fichier 512 Mo) contre les « zip bombs » ; images : un seul niveau de dossier, pas de `..`, extensions connues ; `mod.json` doit être un **objet** avec des champs **typés** ; toute anomalie → `ModError` propre (jamais un plantage) ; l'archive **entière est validée avant** d'être copiée dans `mods/`.

### 4.14 Les gros fichiers (futures musiques/vidéos)
**Ne jamais charger un fichier entier en mémoire** : `shutil.copyfile`/`copyfileobj` copient par blocs (3.14). **Limite actuelle :** ces copies se font **dans le fil principal** de l'interface : copier **plusieurs centaines de Mo gèlerait la fenêtre** pendant quelques secondes. Pour la v6 avec de gros fichiers, il faudra déplacer la copie dans un **thread** (voir 6.5).

### 4.15 Pillow : pourquoi une dépendance
Tkinter ne lit que **PNG et GIF**. Pillow lit JPG/WEBP/…, **redimensionne** avec qualité, **corrige l'orientation EXIF**, **dessine** les icônes (3.17) et **rogne** (3.12). Piège : `ImageTk.PhotoImage` **a besoin d'une fenêtre Tk existante** → toute fonction qui crée un `PhotoImage` doit être appelée **après** `tk.Tk()`.

### 4.16 PyInstaller (fabriquer le `.exe`)
- Deux sortes de chemins : **embarqué** (`resource_path`) et **données utilisateur** (`get_app_dir`) — 3.2.
- Commande : `pyinstaller --noconsole --onefile --add-data "lang;lang" --add-data "assets;assets" main.py`. `--noconsole` : pas de fenêtre noire (⚠ les `print` de diagnostic ne seront alors **plus visibles** : pour déboguer, lance **sans** `--noconsole`). `--add-data "source;destination"` embarque un dossier (`;` sous Windows).
- `--icon assets/ts2_manager.ico` : l'icône de l'**exe** (différente de celle de la fenêtre, 3.18).

### 4.17 Pas de transparence partielle dans Tk
Pour assombrir tout sauf un carré (rognage) : **recomposer une image** avec Pillow à chaque déplacement (3.19.2). L'alternative (rectangles « stipple ») ne fonctionne pas partout.

### 4.18 Dictionnaires, ensembles et clés
`dict` : **clé hashable** (`str`, `int`, tuple, dataclass figée). Un `list` ne peut pas être une clé → `ResourceId` est un `dataclass(frozen=True)`. Piège des valeurs par défaut **mutables** (`= []`) → `field(default_factory=list)` (3.11).

### 4.19 Pourquoi des clés de traduction dans les erreurs
Les modèles ne connaissent pas la langue. Voir 3.8.

### 4.20 Histoire d'une fonctionnalité abandonnée : le glisser-déposer de fichiers zip
Tkinter **ne sait pas** recevoir de fichiers depuis l'explorateur. J'avais d'abord utilisé la bibliothèque `tkinterdnd2`, puis une version « maison » en appelant l'API Windows via `ctypes` (en **remplaçant la fonction de fenêtre** de Windows). Résultat : problèmes de compatibilité puis **plantage** → fonctionnalité **supprimée à ta demande**. Leçon : toucher à l'API Windows de bas niveau avec `ctypes` est **fragile** (une erreur de type ou d'architecture 32/64 bits plante tout le processus, sans message Python). **Ne le réintroduis pas à la légère.** (`ctypes` n'est plus utilisé que pour deux petites lectures sans risque : le nom court de fichier et l'identifiant d'application.)

---

# PARTIE 5 — Recettes : comment modifier l'application

> Chaque recette liste **les fichiers à toucher, dans l'ordre**. Procède par **petits pas** et **relance l'appli après chaque pas** : si ça casse, tu sais quelle modification est en cause.

## 5.1 Ajouter une langue
1. Copier `lang/en_GB.json` en `lang/xx_YY.json` (code **langue_PAYS** : `de_DE`, `es_419`…).
2. Modifier `_meta.language_name` (le nom affiché dans les listes).
3. Traduire **toutes les valeurs** (jamais les clés) ; **conserver les `{paramètres}`** tels quels ; garder les `\n`.
4. Relancer : la langue apparaît **toute seule** dans Paramètres et dans « Créer un mod » (3.6). Aucun code à modifier.
*Vérification utile :* un petit script qui compare les clés et les `{paramètres}` de ton fichier avec `en_GB.json` (c'est ce que j'ai fait pour les 16 langues d'avant).

## 5.2 Ajouter ou modifier un texte de l'interface
1. Ajouter la **clé** dans `fr_FR.json` **et** `en_GB.json`, par ex. `"mod_list": {"my_text": "Mon texte {nom}"}`.
2. Dans la vue : `self._lang.t("mod_list.my_text", nom="X")`. (Dans une vue, `t = self._lang.t` en début de méthode raccourcit l'écriture.)
3. **Piège :** un texte lu à la **création** d'un widget n'est pas mis à jour tout seul ; il l'est au prochain **changement de langue** (reconstruction, 4.11).

## 5.3 Activer une nouvelle catégorie de ressources (ex. les Musiques)
L'architecture a été pensée pour ça, mais **voici exactement ce qui reste à faire** (je te le dis clairement, c'est le chantier de la 1.6) :
1. **Le JSON** contient déjà `bgm.levels` et `bgm.others`.
2. **Textes** (fr + en) : `resource_item.bgm` (« Musique »), et **un nom par ressource** : `bgm.levels.1` … `bgm.levels.15`, `bgm.others.credits`, `bgm.others.menus`… (`resource_label` construit ces clés, 3.19.3). `resource_types.bgm` existe déjà.
3. ⚠️ **Catégories imbriquées.** `ResourceTable.in_category("bgm")` cherche les ressources dont la catégorie est **exactement** `("bgm",)` : or les musiques sont dans `("bgm","levels")` et `("bgm","others")`. Il faut une méthode qui prenne **tout ce qui commence par** `bgm` :
   ```python
   def in_group(self, top: str) -> list[Resource]:
       return [r for (cat, _key), r in self._resources.items() if cat[0] == top]
   ```
   et que `CreateModController.available_resources / selected_resources` l'utilisent pour les catégories de haut niveau. (Les niveaux et écrans, eux, sont à un seul étage : leur code actuel fonctionne.)
4. **Vue :** ajouter `"bgm"` à `CreateModTab.SUPPORTED_CATEGORIES`.
5. **Ce qui marche déjà sans rien changer :** le stockage dans l'archive (`bgm/levels/3.wav`), la validation, l'activation/désactivation, les sauvegardes `_vanilla/bgm/levels/3.wav`, les conflits, l'affichage dans la fiche.
6. ⚠️ **Gros fichiers :** voir 6.5 (copie dans un thread) avant de gérer des vidéos.

## 5.4 Ajouter un réglage utilisateur (ex. « confirmer avant suppression »)
1. **Stocker :** `prefs.get("confirm_delete", True)` / `prefs.set("confirm_delete", False)` (3.5). Mets-le derrière une méthode du **contrôleur** (`SettingsController`), pas dans la vue.
2. **Interface :** une `ttk.Checkbutton` dans `settings_tab.py` liée à une `tk.BooleanVar` ; au changement → appel du contrôleur.
3. **Utilisation :** dans le contrôleur qui en a besoin (ex. `ModListController.delete_mod` / la vue qui demande confirmation). Si plusieurs endroits doivent réagir **immédiatement**, publier un événement (5.6).
4. Textes : clés fr + en.

## 5.5 Ajouter une icône
1. `icons.py` : écrire `def _draw_xxx(draw, u, color)` sur la grille 24×24 (3.17) ; l'inscrire dans `DRAWERS`.
2. Utiliser : `IconButton(parent, "xxx", commande, tooltip=t(...), color="#555555", hover_color="#1a5fb4", size=18)`.
3. Pour **voir** le résultat sans lancer l'appli : un mini-script qui appelle `render_icon("xxx", "#000", 64).save("test.png")`.

## 5.6 Ajouter un événement
1. `event_bus.py` : une constante dans `Events` (`MY_EVENT = "my_event"`).
2. **Publier :** `self._bus.publish(Events.MY_EVENT, donnee=valeur)`.
3. **S'abonner** (dans une **vue** : toujours avec `owner=self`) : `bus.subscribe(Events.MY_EVENT, self._on_my_event, owner=self)` avec `def _on_my_event(self, donnee=None, **_): …` — **`**_` obligatoire** (3.4).
4. Si la vue est **reconstruite** à la langue : vérifier que son objet est bien dans la liste d'`unsubscribe_owner` de `MainWindow._rebuild` (3.25).

## 5.7 Ajouter un onglet
1. Créer `views/xxx_tab.py` : `class XxxTab(ttk.Frame)` avec `__init__(self, parent, lang)` (et les contrôleurs si besoin).
2. `main_window.py` → `_build` : l'instancier et `self._notebook.add(tab, text=t("app_data.tabs.xxx"))` ; clé de titre fr + en.
3. S'il s'abonne au bus, l'ajouter à la liste de `_rebuild`.

## 5.8 Ajouter un champ à un mod (ex. un site web)
1. `Mod` (3.11) : un champ avec valeur par défaut (`website: str = ""`) ; le lire dans `from_json` avec **`data.get("website", "")`** (les anciens mods qui ne l'ont pas **restent valides**).
2. `ModRepository.save_mod` : l'ajouter à `metadata`.
3. `CreateModController.save(...)` : le recevoir ; `CreateModTab` : un champ de saisie ; `_on_edit_state_changed` : le préremplir.
4. `ModListTab._show_details` : l'afficher. Textes fr + en.
5. Vérifier qu'une archive **sans** ce champ s'ouvre toujours (compatibilité).

## 5.9 Ajouter une ressource à une catégorie existante (ex. un nouvel écran)
**Uniquement** : (1) une ligne dans `assets/game_resources.json` ; (2) son **nom** dans les fichiers de langue (`screens.nouvel_ecran`). Tout le reste (liste déroulante, sauvegardes, conflits…) se met à jour tout seul.

## 5.10 Changer l'apparence
Les couleurs/tailles sont des **constantes en tête de fichier** (`mod_list_tab.py`, `image_strip.py`…). Les marges des gros boutons : `ttk.Style().configure("Action.TButton", padding=(14, 5))`.

---

# PARTIE 6 — Déboguer, tester, et la suite

## 6.1 Lire un message d'erreur Python (traceback)
Quand ça plante, la console affiche :
```
Exception in Tkinter callback
Traceback (most recent call last):
  File ".../app/views/mod_list_tab.py", line 252, in _on_press
    self._select(mod_id)
  File ".../app/views/mod_list_tab.py", line 213, in _select
    ...
AttributeError: 'NoneType' object has no attribute 'frame'
```
**Se lit de bas en haut :** la **dernière ligne** = l'erreur et son type ; les lignes au-dessus = la **chaîne d'appels** (qui a appelé qui), la plus récente en bas. Va au fichier et à la fonction **juste au-dessus** de l'erreur. **Lance toujours l'appli depuis un terminal** (`python main.py`, pas en double-cliquant) pour voir ces messages.

## 6.2 Les erreurs classiques et leur sens
| Message | Sens probable |
|---|---|
| `TclError: bad window path name ".!frame..."` | on utilise un **widget déjà détruit** (souvent une action programmée avec `after`, ou un abonnement non retiré : 4.11) |
| `TypeError: ... got an unexpected keyword argument 'mod_id'` | un gestionnaire d'**événement** sans `**_` (3.4) |
| `TypeError: ... missing 1 required positional argument` | une fonction appelée avec trop peu d'arguments (ex. `lambda` sans le paramètre `event`) |
| `AttributeError: 'NoneType' object has no attribute …` | une variable vaut `None` alors qu'on attendait un objet (ex. `self._marker` non créé) |
| `KeyError: '…'` | clé absente d'un dictionnaire (souvent une clé de langue ou un `ResourceId` inconnu) |
| `[curseur] … refusé par Tk` / `[icône] … illisible` | messages **volontaires** de diagnostic (3.18) |
| Une image reste blanche | référence perdue (4.1) |
| Un texte affiche `mod_list.xyz` | clé de traduction **manquante** (5.2) |
| `ModuleNotFoundError: No module named 'PIL'` | installer Pillow : `pip install Pillow` |

## 6.3 Mesurer la lenteur (profileur)
```python
import cProfile, pstats
profil = cProfile.Profile(); profil.enable()
# ... l'action lente ...
profil.disable()
pstats.Stats(profil).sort_stats("cumulative").print_stats(15)
```
Tri `"tottime"` = temps passé **dans la fonction elle-même** ; `"cumulative"` = en comptant les fonctions appelées. C'est ainsi qu'on a trouvé le problème du « À propos » (4.12).

## 6.4 Comment l'application a été testée (et ce qu'il faut garder)
Pendant le développement j'ai utilisé **trois sortes de tests**, qui vivaient **hors du projet** (dans un dossier temporaire) :
1. **Tests de logique, sans fenêtre** : ils créent un faux « jeu » et un dossier `mods` temporaires et vérifient : activation/désactivation, sauvegardes `_vanilla`, conflits, modification d'un mod actif, import de zip piégés (JSON cassé, fichier manquant, chemins `..`, code de langue piégé…), archives corrompues, gros fichiers (mémoire), ordre des mods, recherche. **Possibles grâce au MVC** (1.2).
2. **Tests d'interface réelle** : une vraie fenêtre Tk (sur un écran virtuel), des événements souris **simulés** (`event_generate`), des mesures de taille de widgets, des captures d'écran, des chronométrages.
3. **Vérifications de traductions** : mêmes clés et mêmes `{paramètres}` dans toutes les langues.
> **Recommandation forte pour la 1.6 :** ajouter un dossier `tests/` **dans le projet** avec ces scripts (on peut utiliser `unittest`, fourni avec Python), pour te permettre de **vérifier toi-même qu'une modification n'a rien cassé**. Je peux les rassembler proprement quand tu veux.

Exemple minimal de test (sans fenêtre) :
```python
import tempfile, unittest
from pathlib import Path
from app.models.mod import slugify

class TestSlug(unittest.TestCase):
    def test_accents(self):
        self.assertEqual(slugify("Ça glisse !"), "ca-glisse")

if __name__ == "__main__":
    unittest.main()
```
(`self.assertEqual(attendu_ou_obtenu, …)` vérifie l'égalité ; en cas d'échec, `unittest` affiche les deux valeurs.)

## 6.5 La limite à connaître avant la 1.6 : le fil principal
Tkinter est **mono-fil** : tout (affichage, clics, et **donc nos copies de fichiers**) s'exécute dans **le même fil**. Un `shutil.copyfile` de 500 Mo **gèle la fenêtre** pendant la copie. Pour les vidéos/musiques :
- Faire la copie dans un **fil secondaire** (`threading.Thread`) ;
- ⚠️ **Un fil secondaire ne doit jamais toucher aux widgets Tk** (Tkinter n'est pas thread-safe) ;
- Il communique via une `queue.Queue` ; l'interface la **lit périodiquement** avec `after(100, fonction)` pour mettre à jour une barre de progression (`ttk.Progressbar`) et recevoir « terminé »/« erreur » ;
- Les modèles actuels (`ModActivator._apply`) sont **déjà sans Tkinter**, donc faciles à lancer dans un thread.

## 6.6 Petites incohérences connues (par honnêteté)
- Dans `mod_activator.py`, quelques **annotations de type** sont restées « `int` » alors que ce sont des `ResourceId` (`_backup_if_needed(self, rid: int, …)`) : sans effet à l'exécution, à corriger par propreté.
- La docstring de `LanguageManager.t` parle d'un secours « français » : le secours est l'**anglais** (3.6).
- `Mod.levels` et `Mod.resources` coexistent (historique de compatibilité, 3.11). Si un jour tu abandonnes la compatibilité avec les tout premiers mods, on pourra tout unifier dans `resources`.
- Quelques fonctions utilisent `except Exception` large pour **ne jamais planter à l'affichage** d'une image (3.19.1, 3.23.9) : voulu, mais à utiliser **avec parcimonie** (un `except` trop large peut cacher de vrais bugs).

## 6.7 Comment progresser avec ce code
**Ordre de lecture conseillé :** 3.4 (bus) → 3.11 (Mod) → 3.14 (activation) → 3.15 (contrôleurs) → 3.23 (liste) → 3.22 (création).
**Exercices sûrs pour t'approprier le code :**
1. Changer une couleur (`DOT_ACTIVE`) et relancer.
2. Ajouter un texte dans les deux langues et l'afficher dans « Aide » (5.2).
3. Ajouter un écran fictif au JSON (5.9).
4. Ajouter un `print("…")` au début de `ModActivator._apply` et observer, console ouverte, ce qui se passe quand tu actives un mod.
5. Écrire un test `unittest` pour `slugify` ou `make_mod_id` (6.4).
**Règle de survie :** une seule modification à la fois, un test après chaque modification, et **une copie du dossier avant** toute grosse modification (ou utilise Git : un « commit » avant chaque étape te permet de revenir en arrière en une commande).

---

# ANNEXE — Aide-mémoire : fonctions et notions rencontrées

| Élément | Sens (une ligne) |
|---|---|
| `after(ms, f)` / `after_idle(f)` / `after_cancel(id)` | exécuter `f` plus tard / dès que libre / annuler |
| `all(...)`, `any(...)` | tous / au moins un éléments vérifient la condition |
| `bind(seq, f)` / `bind_all` | lier un événement à une fonction (au widget / à toute l'appli) |
| `casefold()` | comparaison de texte insensible à la casse |
| `cProfile` | mesure du temps par fonction |
| `dataclass` | classe de données générée automatiquement |
| `defaultdict(list)` | dict qui crée une liste vide pour une clé absente |
| `destroy()` | détruire un widget |
| `enumerate(l, start=1)` | (numéro, élément) |
| `getattr(o, "nom", défaut)` | lire un attribut dont le nom est dans une variable |
| `grid` / `pack` / `place` | placement des widgets |
| `grab_set()` | rendre une fenêtre modale |
| `io.BytesIO` | faux fichier en mémoire |
| `isinstance(o, C)` | `o` est-il une instance de `C` ? |
| `json.loads/load/dumps` | texte/fichier ↔ objets Python |
| `lambda` | mini-fonction anonyme |
| `lru_cache` | mémoriser le résultat d'une fonction |
| `mainloop()` | boucle d'événements de Tk |
| `next(it, défaut)` | premier élément d'un itérateur |
| `os.replace(a, b)` | renommer/écraser de façon atomique |
| `partition(sep)` | couper un texte en trois au premier séparateur |
| `pack_propagate(False)` | un conteneur garde sa taille |
| `Path`, `/`, `.glob`, `.stem`, `.suffix`, `.parent`, `.mkdir`, `.unlink` | manipulation de chemins |
| `re.compile/match/sub/split/fullmatch` | expressions régulières |
| `sorted(l, key=…)` | tri |
| `set`, `&`, `|`, `-` | ensemble, intersection, union, différence |
| `shutil.copyfile/copyfileobj` | copie de fichiers (par blocs) |
| `slice` `x[a:b]`, `x[:-5]` | tranche d'une liste ou d'un texte |
| `StringVar` / `trace_add` | variable Tk liée à un widget / réaction à sa modification |
| `super().__init__()` | appeler le constructeur de la classe mère |
| `try/except/finally/raise ... from` | gestion d'erreurs |
| `unicodedata.normalize` | décomposer les accents |
| `weakref.WeakSet` | ensemble qui n'empêche pas la destruction de ses éléments |
| `winfo_*` | tailles et positions des widgets |
| `with` | ouvrir/fermer proprement une ressource |
| `yield` | fonction « générateur » : produit des valeurs une par une |
| `zipfile.ZipFile` (`namelist`, `getinfo`, `read`, `open`, `writestr`) | lire/écrire des archives |
| `:=` | affecter et tester en même temps |
| `**dict` / `*tuple` | déplier un dictionnaire / un tuple en arguments |