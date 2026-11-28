<p align="center">
  <img src="images/logo.png" alt="Logo de Genesis" width="96" height="96">
</p>

<h1 align="center">Genesis</h1>

<p align="center">
  <b>La matière, calculée sous vos yeux.</b><br>
  Un simulateur gratuit de physique et de chimie quantiques pour Windows, macOS et Linux : construisez des atomes et des molécules, dessinez des mécanismes réactionnels sur papier et faites-les calculer, faites fusionner deux noyaux, descendez jusqu'aux quarks.
</p>

<p align="center">
  <a href="https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0.exe"><b>Télécharger pour Windows</b></a>
  ·
  <a href="https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-linux-x64.deb"><b>Télécharger pour Linux</b></a>
  ·
  <a href="https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-macos-arm64.dmg"><b>Télécharger pour macOS</b></a>
  ·
  <a href="https://genesis.gemmi-e.com">Site web</a>
  ·
  <a href="README.md">Read in English</a>
</p>

<p align="center">
  <img src="images/atom.jpg" alt="L'écran de l'atome : un atome d'uranium qui se désintègre en thorium, avec son nuage d'électrons, son noyau et la chaîne de désintégration jusqu'au plomb">
</p>

Dans Genesis, rien n'est scénarisé. Un moteur physique écrit en Python fait avancer le temps et applique les lois de la physique ; chaque événement arrive au moment où la loi le décide, avec le calcul qui le justifie. Les chiffres viennent de données de référence : NIST, NUBASE2020, AME2020, PDG, CODATA, REACLIB.

## Quatre domaines à explorer

### L'atome

Choisissez l'un des 118 éléments, puis ajoutez ou retirez protons, neutrons et électrons. L'atome réagit : un électron excité redescend en émettant un photon, un noyau instable se désintègre au moment tiré par sa demi-vie.

- Le nuage électronique en 3D, couche par couche
- Un laser réglable : le photon est absorbé, traverse ou arrache un électron
- La chaîne de désintégration, de l'uranium au plomb, avec le temps qui accélère
- Le noyau vu comme une goutte qui vibre

### La fusion nucléaire

<img src="images/fusion.jpg" alt="La chambre de collision : un carbone 12 et un oxygène 16 qui se soudent, avec la force forte et la chaleur de la soudure affichées en direct">

Choisissez n'importe quels deux noyaux et l'énergie du choc. Le moteur calcule l'approche, la répulsion électrique, l'effet tunnel, puis ce qui reste : une fusion, un rebond ou une fission.

- La collision à son échelle réelle, puis au plus près du contact
- Les champs et les forces qui agissent à chaque instant
- Un bilan détaillé : produits, énergie libérée, probabilités

### Le laboratoire moléculaire

<img src="images/molecules.jpg" alt="La caféine dans le laboratoire moléculaire : son halo de polarisation coloré par les charges calculées, les signes δ+ et δ−, et le bilan d'énergie de ce qui lie la molécule">

Dessinez des schémas réactionnels en plusieurs étapes, importez des structures avec RDKit, comparez les profils énergétiques calculés et rejouez les changements de liaisons. Le laboratoire propose 25 solvants implicites. Un nouvel accueil et des guides intégrés facilitent l’accès aux laboratoires.

Posez des atomes sur l'établi ou partez d'une molécule proposée. Le modèle semi-empirique GFN1-xTB calcule l'état électronique, l'énergie et les forces pendant que la structure se relaxe ou évolue.

- Des structures moléculaires : eau, benzène, agrégats d'or et autres exemples
- Halo de polarisation, densité de déformation et orbitales moléculaires en 3D
- Paires d'électrons localisées et liaisons à deux ou plusieurs centres
- Température, dynamique, modes de vibration et choix des isotopes
- Bilan d'énergie détaillé et comparaison avec des mesures de référence
- Un assembleur 2D : dessiner une molécule, la faire vérifier par le calcul, puis la simuler en 3D
- Un réacteur à piston : la pression mesurée sur la paroi, ou imposée de 100 à 20 000 atm

### Les mécanismes réactionnels, dessinés et calculés

<img src="images/scheme.jpg" alt="L'éditeur de schémas : une synthèse en quatre étapes dessinée en formules squelettiques, calculée en direct par GFN1-xTB, avec le profil d'énergie et le verdict de chaque étape">

Dessinez une synthèse comme sur papier — formules squelettiques, réactifs au-dessus des flèches, solvant au-dessous, flèches courbes si vous voulez — ou collez-la depuis ChemDraw ou MarvinSketch (MOL, SDF, RXN, CDXML, MRV, SMILES). Genesis trouve quel atome devient quel atome, déduit les sous-produits, puis calcule chaque étape : réactifs et produits relaxés seuls, et un chemin entre eux, les liaisons tirées dans les deux sens.

<img src="images/path.jpg" alt="Le rejeu d'une étape de Diels–Alder : les deux nouvelles liaisons C–C qui s'allument en se formant, leur longueur et leur indice de Mayer, et l'énergie le long du chemin">

- Chaque étape rejouée image par image : les liaisons qui se forment et se rompent, leurs longueurs et leurs indices, les charges
- Le profil d'énergie de chaque étape et de tout le schéma, avec la barrière et ΔE
- La barrière lue en temps (Eyring), l'entropie estimée quand des molécules partent, et les limites du modèle dites
- Chaque étape reliée à la suivante : les mêmes atomes gardent les mêmes numéros du début à la fin
- 25 solvants implicites, relief en anaglyphe rouge-cyan ou côte à côte

### Le monde subatomique

<img src="images/subatomic.jpg" alt="Un électron lancé sur un proton à 2 GeV, raconté étape par étape en 3D avec la probabilité de chaque issue">

Envoyez un électron sur un nucléon et regardez ce qui arrive, assemblez vos propres hadrons à partir de quarks, explorez l'intérieur du proton à différentes résolutions.

- Des collisions racontées étape par étape
- Un atelier pour assembler des hadrons et voir s'ils tiennent
- Le tableau du Modèle Standard, chaque ligne calculée ou mesurée
- La mer de partons qui apparaît quand on regarde de plus près

## Nouveautés de la 0.7.0

Ouvrez les **Archives** depuis l’accueil (**A**), la barre des laboratoires ou les paramètres. Retrouvez les méthodes, données et références des calculs de Genesis, avec les formules, les limites et les liens vers le code source. [Notes de version](RELEASE_NOTES.md)

![Archives](images/archives.png)

## Télécharger — version 0.7.0

| Fichier | Usage |
| --- | --- |
| [**Genesis-0.7.0.exe**](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0.exe) | Installateur Windows : ajoute Genesis au menu Démarrer et au bureau |
| [Genesis-0.7.0-portable.zip](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-portable.zip) | Windows portable : extraire toute l'archive, puis lancer `Genesis/Genesis.exe` |
| [**Genesis-0.7.0-linux-x64.deb**](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-linux-x64.deb) | Installateur Debian/Ubuntu x86-64 : ajoute Genesis au menu des applications |
| [Genesis-0.7.0-linux-x64.tar.gz](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-linux-x64.tar.gz) | Linux portable : extraire, puis lancer `Genesis/bin/Genesis` |
| [**Genesis-0.7.0-macos-arm64.dmg**](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-macos-arm64.dmg) | Image disque macOS Apple Silicon : ouvrir, puis glisser Genesis vers Applications |
| [Genesis-0.7.0-macos-arm64.zip](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-macos-arm64.zip) | macOS Apple Silicon portable : extraire, puis ouvrir `Genesis.app` |

Java et le moteur Python sont inclus : aucune installation séparée de Java ou Python n'est requise. Les calculs se font entièrement sur votre ordinateur, sans compte. Genesis envoie des statistiques d'utilisation (sans nom ni e-mail) pour guider son évolution ; elles se coupent dans ⚙, voir la [notice de confidentialité](docs/PRIVACY.md). L'anglais est la langue initiale ; le français se choisit dans le menu des langues. Toutes les versions sont sur la [page des Releases](https://github.com/Lightminedust/genesis-releases/releases).

**Premier lancement.** Le moteur charge ses données, ce qui peut prendre plusieurs dizaines de secondes. Un écran de chargement reste affiché jusqu'à ce qu'il soit prêt.

**Avertissement de Windows.** Cette version n'est pas encore signée numériquement. Si Windows SmartScreen affiche un avertissement, cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Vous pouvez vérifier que votre téléchargement est intact avec les empreintes SHA-256 de [CHECKSUMS-SHA256.txt](CHECKSUMS-SHA256.txt) :

```powershell
Get-FileHash .\Genesis-0.7.0.exe -Algorithm SHA256
```

**Linux.** Sous Debian/Ubuntu, installer le fichier téléchargé avec `sudo apt install ./Genesis-0.7.0-linux-x64.deb`. Pour l'archive portable : `tar -xzf Genesis-0.7.0-linux-x64.tar.gz`, puis `./Genesis/bin/Genesis`. Un bureau avec GTK 3 est nécessaire. Le journal du moteur Linux est dans `${XDG_STATE_HOME:-~/.local/state}/genesis/logs/engine.log`.

**macOS.** Apple Silicon (arm64) uniquement. Ouvrir le `.dmg` et glisser Genesis vers Applications, ou extraire le `.zip` et ouvrir `Genesis.app`. Le paquet n'est pas notarié : si macOS bloque le premier lancement, clic droit sur l'application, **Ouvrir**, puis confirmer. Vous pouvez aussi lever la quarantaine avec `xattr -dr com.apple.quarantine /Applications/Genesis.app`. Le journal du moteur est dans `~/Library/Logs/Genesis/engine.log`.

**Si le moteur ne démarre pas**, son journal se trouve dans `%LOCALAPPDATA%\Genesis\logs\engine.log` sous Windows, `${XDG_STATE_HOME:-~/.local/state}/genesis/logs/engine.log` sous Linux, ou `~/Library/Logs/Genesis/engine.log` sous macOS. Envoyez-le via la [page de contact](https://gemmi-e.com/contact), avec votre version du système.

## Soutenir le projet

Genesis est conçu et développé en indépendant. S'il vous plaît :

- ⭐ **Mettez une étoile à ce dépôt.** C'est le geste le plus simple, et il me montre que Genesis est utilisé.
- 👀 **Watch → Custom → Releases** pour être prévenu des nouvelles versions.
- Parlez-en autour de vous, et envoyez vos idées ou vos bugs via la [page de contact](https://gemmi-e.com/contact).

## Licence

Genesis est gratuit à installer et à utiliser, pour un usage personnel ou professionnel, sur tous les ordinateurs que vous possédez. C'est un logiciel propriétaire : il est interdit de le vendre, de le redistribuer ou de le modifier. Voir la [licence d'utilisation](EULA.txt) complète. Ce dépôt contient les téléchargements officiels ; le [dépôt du code source](https://github.com/Lightminedust/genesis) est maintenu séparément.

---

<p align="center">
  © 2026 Gemmie · <a href="https://genesis.gemmi-e.com">genesis.gemmi-e.com</a> · <a href="https://gemmi-e.com/contact">Portfolio et contact</a> · <a href="https://github.com/Lightminedust">GitHub</a>
</p>
