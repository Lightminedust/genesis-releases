<p align="center">
  <img src="images/logo.png" alt="Genesis logo" width="96" height="96">
</p>

<h1 align="center">Genesis</h1>

<p align="center">
  <b>Matter, computed before your eyes.</b><br>
  A free quantum physics &amp; chemistry simulator for Windows, macOS and Linux: build atoms and molecules, draw reaction mechanisms on paper and have them computed, fuse two nuclei, go all the way down to quarks.
</p>

<p align="center">
  <a href="https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0.exe"><b>Download for Windows</b></a>
  ·
  <a href="https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-linux-x64.deb"><b>Download for Linux</b></a>
  ·
  <a href="https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-macos-arm64.dmg"><b>Download for macOS</b></a>
  ·
  <a href="https://genesis.gemmi-e.com">Website</a>
  ·
  <a href="README.fr.md">Lire en français</a>
</p>

<p align="center">
  <img src="images/atom.jpg" alt="The atom screen: a uranium atom decaying into thorium, with its electron cloud, its nucleus and the decay chain down to lead">
</p>

Nothing in Genesis is scripted. A Python physics engine moves time forward and applies the laws of physics; every event happens at the moment the law decides, and comes with the calculation behind it. The numbers come from reference data: NIST, NUBASE2020, AME2020, PDG, CODATA, REACLIB.

## Four areas to explore

### The atom

Pick any of the 118 elements, then add or remove protons, neutrons and electrons. The atom responds: an excited electron falls back and emits a photon, an unstable nucleus decays at the moment drawn from its half-life.

- The electron cloud in 3D, shell by shell
- A tunable laser: the photon is absorbed, passes through, or knocks an electron out
- The decay chain from uranium to lead, with time you can speed up
- The nucleus seen as a vibrating drop

### Nuclear fusion

<img src="images/fusion.jpg" alt="The collision chamber: carbon-12 and oxygen-16 merging, with the strong force and the heat of the weld shown live">

Choose any two nuclei and the collision energy. The engine computes the approach, the electric repulsion, quantum tunnelling, then what is left: a fusion, a bounce or a fission.

- The collision at its true scale, then up close at contact
- The fields and forces at work at every instant
- A detailed report: products, energy released, probabilities

### The molecular laboratory

<img src="images/molecules.jpg" alt="Caffeine in the molecular laboratory: its polarization halo coloured by the computed charges, δ+ and δ− signs, and the energy balance of what binds the molecule">

Draw multi-step reaction schemes, import structures with RDKit, compare computed energy profiles and replay how bonds change. The laboratory supports 25 implicit solvents. A new home screen and in-lab guides make it easier to find and use each lab.

Place atoms on the bench or start from a ready-made molecule. The semi-empirical GFN1-xTB model computes the electronic state, energy and forces as the structure relaxes or moves.

- Molecular structures, including water, benzene and gold clusters
- Polarization halos, deformation density and molecular orbitals in 3D
- Localized electron pairs and two-centre or multicentre bonds
- Temperature, dynamics, normal modes and isotope selection
- Detailed energy terms and comparisons with reference measurements
- A 2D assembler: draw a molecule, have it checked by the calculation, then simulate it in 3D
- A reactor piston: the pressure measured on the wall, or imposed from 100 to 20,000 atm

### Reaction mechanisms, drawn and computed

<img src="images/scheme.jpg" alt="The reaction-scheme editor: a four-step synthesis drawn as skeletal formulas, computed by GFN1-xTB live, with the energy profile and each step's verdict">

Draw a synthesis the way you would on paper — skeletal formulas, reagents above the arrows, the solvent below, curly arrows if you like — or paste it from ChemDraw or MarvinSketch (MOL, SDF, RXN, CDXML, MRV, SMILES). Genesis works out which atom becomes which, deduces the by-products, then computes every step: reactants and products relaxed alone, and a path between them with the bonds pulled both ways.

<img src="images/path.jpg" alt="The replay of a Diels–Alder step: the two new C–C bonds glowing as they form, their length and Mayer bond order, and the energy along the path">

- Each step replayed image by image: the bonds that form and break, their lengths and bond orders, the charges
- The energy profile of each step and of the whole scheme, with the barrier and ΔE
- The barrier read as a time (Eyring), an entropy estimate when molecules leave, and the model's limits stated
- Every step joined to the next: the same atoms keep the same numbers from start to finish
- 25 implicit solvents, red-cyan anaglyph or side-by-side relief

### The subatomic world

<img src="images/subatomic.jpg" alt="An electron fired at a proton at 2 GeV, shown step by step in 3D with the probability of each outcome">

Fire an electron at a nucleon and watch what happens, assemble your own hadrons from quarks, and look inside the proton at different resolutions.

- Collisions told step by step
- A workshop to build hadrons and check whether they hold together
- The Standard Model table, every line computed or measured
- The sea of partons that appears as you look closer

## New in 0.7.0

Open **Archives** from the home screen (**A**), the lab toolbar or settings. Browse the methods, datasets and references behind Genesis calculations, with formulas, limitations and links to the source code. [Release notes](RELEASE_NOTES.md)

![Archives](images/archives.png)

## Download — version 0.7.0

| File | Use |
| --- | --- |
| [**Genesis-0.7.0.exe**](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0.exe) | Windows installer: adds Genesis to the Start menu and the desktop |
| [Genesis-0.7.0-portable.zip](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-portable.zip) | Windows portable: extract the whole archive, then run `Genesis/Genesis.exe` |
| [**Genesis-0.7.0-linux-x64.deb**](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-linux-x64.deb) | Debian/Ubuntu x86-64 installer: adds Genesis to the applications menu |
| [Genesis-0.7.0-linux-x64.tar.gz](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-linux-x64.tar.gz) | Linux portable: extract, then run `Genesis/bin/Genesis` |
| [**Genesis-0.7.0-macos-arm64.dmg**](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-macos-arm64.dmg) | macOS Apple Silicon disk image: open, then drag Genesis to Applications |
| [Genesis-0.7.0-macos-arm64.zip](https://github.com/Lightminedust/genesis-releases/releases/download/v0.7.0/Genesis-0.7.0-macos-arm64.zip) | macOS Apple Silicon portable: extract, then open `Genesis.app` |

Java and the Python engine are bundled: no separate Java or Python installation is required. All calculations run on your computer, with no account. Genesis sends usage statistics (no name, no e-mail) to guide its development; they can be turned off in ⚙, see the [privacy notice](docs/PRIVACY.md). English is the default; French is available from the language menu. All versions are on the [Releases page](https://github.com/Lightminedust/genesis-releases/releases).

**First launch.** The engine loads its data, which can take several dozen seconds. A loading screen stays up until it is ready.

**Windows warning.** This version is not digitally signed yet. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**. You can check that your download is intact against the SHA-256 checksums in [CHECKSUMS-SHA256.txt](CHECKSUMS-SHA256.txt):

```powershell
Get-FileHash .\Genesis-0.7.0.exe -Algorithm SHA256
```

**Linux.** On Debian/Ubuntu, install the downloaded package with `sudo apt install ./Genesis-0.7.0-linux-x64.deb`. For the portable archive, run `tar -xzf Genesis-0.7.0-linux-x64.tar.gz` and then `./Genesis/bin/Genesis`. A desktop with GTK 3 is required. The Linux engine log is at `${XDG_STATE_HOME:-~/.local/state}/genesis/logs/engine.log`.

**macOS.** Apple Silicon (arm64) only. Open the `.dmg` and drag Genesis to Applications, or extract the `.zip` and open `Genesis.app`. The package is not notarized: if macOS blocks the first launch, right-click the app, choose **Open**, then confirm. You can also clear the quarantine flag with `xattr -dr com.apple.quarantine /Applications/Genesis.app`. The engine log is at `~/Library/Logs/Genesis/engine.log`.

**If the engine does not start**, its log is at `%LOCALAPPDATA%\Genesis\logs\engine.log` on Windows, `${XDG_STATE_HOME:-~/.local/state}/genesis/logs/engine.log` on Linux, or `~/Library/Logs/Genesis/engine.log` on macOS. Send it through the [contact page](https://gemmi-e.com/contact), along with your operating system version.

## Support the project

Genesis is designed and built independently. If you enjoy it:

- ⭐ **Star this repository.** It is the simplest way to help, and it shows me people are using it.
- 👀 **Watch → Custom → Releases** to be notified of new versions.
- Tell people about it, and send ideas or bugs through the [contact page](https://gemmi-e.com/contact).

## License

Genesis is free to install and use, for personal or professional purposes, on as many computers as you own. It is proprietary software: you may not sell, redistribute or modify it. See the full [end-user license agreement](EULA.txt). This repository contains the official downloads; the [source repository](https://github.com/Lightminedust/genesis) is maintained separately.

---

<p align="center">
  © 2026 Gemmie · <a href="https://genesis.gemmi-e.com">genesis.gemmi-e.com</a> · <a href="https://gemmi-e.com/contact">Portfolio &amp; contact</a> · <a href="https://github.com/Lightminedust">GitHub</a>
</p>
