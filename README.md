# NUMLED : joue avec la LED de ta NumWorks

**NUMLED garde le menu d'origine de la NumWorks (n0110, n0115 ou n0120) et
réveille la petite LED RGB au-dessus de l'écran** : une nouvelle appli
**LED** apparaît dans le menu, et le menu lui-même allume la LED de la
couleur de l'appli choisie.

![Aperçu de NUMLED](docs/apercu.png)

## Ce que fait NUMLED

### Le menu lumineux

Le menu d'Epsilon ne change pas, mais la LED suit ta sélection : orange sur
Calculs, vert sur Grapheur, bleu sur Python, violet sur Statistiques… Elle
**respire** doucement tant que tu es dans le menu, puis reste allumée de la
couleur de l'appli que tu ouvres. Sur l'appli LED, elle passe par toutes
les couleurs de l'arc-en-ciel. Tes jeux `.nwa` ont aussi chacun leur
couleur.

### L'appli LED

À gauche, la liste des effets ; à droite, un aperçu en direct de la LED.
**Un effet choisi continue dans toutes les applis**, même quand tu quittes
l'appli LED.

| Effet | | Réglage (◀ ▶) |
| --- | --- | --- |
| **Menu lumineux** | la couleur de l'appli choisie (par défaut) | qui respire / fixe |
| **Couleur fixe** | une couleur toujours allumée | 13 couleurs |
| **Arc-en-ciel** | toutes les couleurs l'une après l'autre | 5 vitesses |
| **Respiration** | une couleur qui s'allume et s'éteint doucement | 13 couleurs |
| **Gyrophare** | les gyrophares des secours | police, pompiers, ambulance |
| **Feu** | une flamme qui danse | bougie, feu de camp, incendie |
| **Disco** | une couleur au hasard à chaque temps | 5 vitesses |
| **Morse** | un message en code Morse (la lettre envoyée s'affiche en jaune) | SOS, NUMWORKS, BAC, HELLO, 42 |
| **Éteinte** | la LED redevient celle d'origine (voyant de charge) | |

**+** et **−** règlent la luminosité (5 niveaux).

### Deux jeux avec la LED

- **Simon** : la LED montre une suite de couleurs (rouge, vert, bleu,
  jaune), tu la refais avec les touches **1 à 4**. Une couleur de plus à
  chaque manche, de plus en plus vite. Le record est gardé.
- **Réflexes** : la LED est rouge… puis passe au vert à un moment au hasard :
  appuie sur **OK** le plus vite possible. L'écran ne te dit rien, il faut
  regarder la LED. Trop tôt ? Raté.

## Images

| | | |
| --- | --- | --- |
| ![Le menu](docs/accueil.png) | ![Menu lumineux](docs/menu_lumineux.png) | ![Couleur fixe](docs/couleur_fixe.png) |
| ![Arc-en-ciel](docs/arc_en_ciel.png) | ![Gyrophare](docs/gyrophare.png) | ![Feu](docs/feu.png) |
| ![Morse](docs/morse.png) | ![Simon](docs/simon.png) | ![Simon en jeu](docs/simon_jeu.png) |
| ![Réflexes](docs/reflexes.png) | ![Trop tôt](docs/trop_tot.png) | ![Éteinte](docs/eteinte.png) |

## Touches (appli LED)

| Touche | Action |
| --- | --- |
| ▲ ▼ | choisir un effet (il démarre tout de suite) ou un jeu |
| ◀ ▶ | régler l'effet (couleur, vitesse, message…) |
| + − | luminosité |
| OK ou EXE | jouer (Simon, Réflexes), répondre au jeu Réflexes |
| 1 2 3 4 | les couleurs du Simon |
| Home | revenir au menu (l'effet continue) |

## Installation

### 1. Obtenir NUMLED

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. NUMLED ne publie donc **aucun code ni aucun firmware de
NumWorks** : seulement un **patch** (`patches/numled-epsilon.patch`) et son
propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*).
3. Dans ta copie : onglet **Actions** > **Build NUMLED** > **Run workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **NUMLED-Mac** ou **NUMLED-Windows** et
   décompresse-le (deux fois pour la version Mac : GitHub met le zip dans un
   zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/numled.git && cd numled
./scripts/build-firmware.sh
```

### 2. Installer sur la calculatrice

**Sur Mac** : `brew install libusb dfu-util` une seule fois, puis
double-clique sur **`Installer NUMLED.command`** (la première fois : clic
droit > **Ouvrir**). La page de l'installateur s'ouvre
(http://127.0.0.1:8784).

**Sur Windows** : décompresse **NUMLED-Windows** et double-clique sur
**`Installer NUMLED.exe`** (rien à installer).

**Ensuite** : branche la calculatrice en USB, appuie sur **Reset** au dos,
attends que le voyant passe au vert et clique sur **Installer NUMLED**.
Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4** dans le slot A.
- **Charge** : quand tu branches le câble, Epsilon remet la LED en voyant de
  charge ; NUMLED reprend aussitôt ton effet. Choisis **Éteinte** pour
  retrouver le voyant de charge d'origine.
- **Batterie** : une LED allumée en permanence consomme un peu ; baisse la
  luminosité ou choisis **Éteinte**.
- **Mode examen** : la LED appartient au mode examen, NUMLED n'y touche
  pas.
- **Python et jeux** : pendant un script Python ou un jeu `.nwa`, la LED
  garde la couleur du moment (les effets animés reprennent ensuite).
- **Réglages** : l'effet choisi, la luminosité et les records restent tant
  que la calculatrice ne redémarre pas.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris.
- **Un seul système dans le slot B** : NUMLED remplace TEL AVIV OS,
  AERO-OS… (et inversement).

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/led/engine.cpp` | le moteur : calcule la couleur de chaque effet à partir de l'heure et l'envoie à la LED (`Ion::LED::setColor`) |
| `apps/led/controller.cpp` | l'appli LED : liste des effets, aperçu de la LED, jeux Simon et Réflexes |
| `apps/led/gen_icon.py` | dessine l'icône de l'appli dans le style des icônes officielles |
| `apps/apps_container.cpp` | fait tourner les effets dans toutes les applis, reprend la LED après la charge, couleur de l'appli ouverte |
| `apps/home/controller.cpp` | la LED suit l'appli choisie dans le menu |
| `escher/src/run_loop.cpp` | animations : une image toutes les 30 à 40 ms quand un effet bouge |

## Licence

Le code de NUMLED est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
