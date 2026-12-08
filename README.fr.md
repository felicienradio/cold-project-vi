<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:ff5fa2,50:ffc371,100:5f6dff&text=Julia's%20Launcher&fontColor=ffffff&fontSize=56&fontAlignY=36&desc=GTA%20VI%20sur%20ton%20PC%20%E2%80%94%20une%20fen%C3%AAtre%2C%20un%20bouton&descAlignY=58&animation=fadeIn" alt="Julia's Launcher" width="100%"/>

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-222?style=for-the-badge" alt="English"/></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-ff5fa2?style=for-the-badge" alt="Français"/></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-222?style=for-the-badge" alt="Español"/></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-222?style=for-the-badge" alt="Deutsch"/></a>
</p>

<p>
  <a href="https://github.com/felicienradio/cold-project-vi/releases/latest"><img src="https://img.shields.io/github/v/release/felicienradio/cold-project-vi?style=for-the-badge&label=t%C3%A9l%C3%A9charger&color=ff5fa2" alt="Télécharger"/></a>
  <a href="https://vi.felicien.xyz"><img src="https://img.shields.io/badge/communaut%C3%A9-vi.felicien.xyz-ffc371?style=for-the-badge" alt="Communauté"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows" alt="Windows"/>
  <img src="https://img.shields.io/badge/Linux-Proton%20%7C%20Steam%20Deck-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel-76B900?style=flat-square" alt="GPU"/>
  <img src="https://img.shields.io/badge/mises%20%C3%A0%20jour-sign%C3%A9es%20%26%20automatiques-845ec2?style=flat-square" alt="Mises à jour signées"/>
</p>

</div>

**Julia's Launcher** installe et lance GTA VI sur PC à partir de **ta propre copie du jeu, obtenue légalement**. Il
choisit le meilleur moteur et les bons réglages pour ton PC, lance le jeu proprement, se met à jour tout seul et
réunit les joueurs : screens et sauvegardes partagés, un chat en direct, et Discord.

> [!IMPORTANT]
> **Aucun fichier du jeu ici.** Il te faut ta propre copie du jeu. Ce projet n'est ni affilié ni approuvé par
> Rockstar Games ou Take-Two Interactive. Ce dépôt contient seulement les versions publiées ; le launcher est
> développé dans un dépôt privé.

## Sommaire

[Télécharger](#télécharger) · [Premier lancement](#premier-lancement) · [Jouer](#jouer) · [Accueil](#accueil) ·
[Communauté](#communauté) · [Discord](#discord) · [Réglages](#réglages) · [Moteurs](#moteurs) ·
[Touches en jeu](#touches-en-jeu) · [Manette](#manette) · [Sauvegardes](#sauvegardes) · [Signaler](#signaler-et-aide) ·
[Mises à jour](#mises-à-jour-et-sécurité) · [Linux](#linux-et-steam-deck) · [Vie privée](#vie-privée) ·
[Problèmes](#problèmes-courants) · [Licence](#licence)

## Télécharger

1. Ouvre la **[dernière version](https://github.com/felicienradio/cold-project-vi/releases/latest)**.
2. Prends **`VI-Setup-<version>.exe`** (installateur Windows), ou `Julias-Launcher.exe` seul.
   Linux et Steam Deck : `VIctory-Linux-<version>.AppImage` (ou le `.zip` / `.tar.gz`).
3. Lance-le.

**Ce qu'il te faut :** Windows 10 ou 11 (64 bits), une carte graphique DirectX 12 (NVIDIA, AMD ou Intel ; 6 Go de
mémoire vidéo ou plus c'est mieux, 4 Go marchent sur le mode le plus léger), 16 Go de RAM (8 Go sur le mode le plus
léger), et le dossier de ton jeu.

## Premier lancement

Le launcher te guide une fois dans **Installation** :

- **Dossier du jeu** : indique ta copie du jeu. Il vérifie que les fichiers nécessaires sont là et nomme ceux qui
  manquent.
- **Moteur** : il télécharge le moteur adapté à ta carte et le vérifie (fichiers signés, SHA-256).
- **Ton PC** : un test de 3 secondes de ton processeur et de ta carte choisit un préréglage adapté. Tu peux tout
  changer ensuite.
- **Shaders** : la première partie prépare les shaders du jeu ; ce premier lancement est plus lent, les suivants sont
  rapides.

## Jouer

1. Appuie sur **JOUER** dans l'Accueil.
2. Le launcher utilise le **bon moteur pour ta carte** (larp-amd sur Radeon, le moteur edupode sur NVIDIA et Intel),
   sauf si tu en as choisi un.
3. Il applique tes réglages (préréglage, résolution, limite de FPS, génération d'images) et lance le jeu
   **discrètement** : pas de fenêtre de console, rien à taper.
4. Le jeu s'ouvre dans une fenêtre appelée **GTA VI**, et ton Discord affiche **Joue à GTA VI · En jeu**.
5. Après la partie, le launcher garde son journal : si quelque chose s'est mal passé, un clic l'envoie (voir
   [Signaler](#signaler-et-aide)).

## Accueil

- Un grand bouton **JOUER** avec l'état de ton installation (« Prêt », ou la prochaine étape à faire).
- Un **diaporama d'images de GTA VI** avec zoom lent et fondus, choisies par l'équipe du portail.
- **Combien de joueurs sont en ligne** en ce moment et combien sont en jeu, et les annonces du portail.
- Les **bandes-annonces officielles**, les nouveautés de cette version et un résumé de ton PC.

## Communauté

La page **Communauté** (l'icône de personnes dans la barre) et le site **[vi.felicien.xyz](https://vi.felicien.xyz)** :

- **Screens** : partage tes captures de GTA VI (choisis une image, donne-lui un titre), parcours celles de tout le
  monde par date ou par nombre de « j'aime », ouvre-les en grand, aime-les, enregistre-les.
- **Sauvegardes** : partage ta sauvegarde avec un titre et une note ; **importe celle d'un autre en un clic**. Le jeu
  doit être fermé, et tes propres sauvegardes sont copiées avant, donc « Restaurer une copie » les remet toujours.
- **Chat** : un chat en direct avec les autres joueurs ; les nouveaux messages arrivent en moins d'une seconde.
- **Compte** : connecte-toi avec **Discord** pour partager, aimer et écrire. Lire ne demande aucun compte.
  Déconnexion à tout moment.
- **Modération** : chaque screen et sauvegarde a un bouton **Signaler**. Un post signalé par trois joueurs est caché
  jusqu'à ce qu'un modérateur le regarde. Tu peux supprimer tes propres posts.

## Discord

- **Rich Presence** : launcher ouvert, Discord affiche « Dans le launcher » ; en partie, **Joue à GTA VI · En jeu**,
  le moteur et depuis combien de temps tu joues, avec un bouton vers la communauté.
- La fenêtre du jeu s'appelle **GTA VI** (et plus « Americas ») : barre des tâches, Alt+Tab et Discord affichent le
  bon nom.
- Le bouton **Discord** en bas de la barre ouvre notre serveur.

## Réglages

Tous les réglages sont dans **Réglages**, en onglets. Aucun fichier à modifier.

| Onglet | Contenu |
|---|---|
| **Graphismes** | L'image de larp-amd : préréglage rapide, profil console (Series X plus net / Series S plus rapide), AMD FSR et sa qualité, génération d'images, limite de FPS, textures, anti-freeze, souris et clavier. |
| **Jeu et préréglages** | Les modes, chacun en deux versions (1 : le plus de FPS, 2 : plus fluide) : **Fastest, Ultra Low, Modest PC, Beefy PC mode, Sharp, Classic cgbj, Custom** ; la résolution (1080p à 4K, 8K expérimental) ; 60 FPS ; réglages avancés (piétons et circulation, options du moteur, chacune expliquée). |
| **Performances** | Génération d'images (Automatique, NVIDIA Smooth Motion, DLSS Frame Generation, AMD FSR 3, génération VIctory, AMD Fluid Motion Frames, Lossless Scaling), limite de FPS, détails du jeu allégés. |
| **Moteur et matériel** | Le moteur, ta carte et la vérification du pilote, ton identifiant matériel, les FPS moyens des joueurs par carte, l'éditeur de sauvegardes. |
| **Shaders** | Préparer les shaders, le cache des shaders (les anciens sont nettoyés tout seuls). |
| **Installation** | Dossier du jeu, téléchargement du moteur, vérifications. |

La barre a aussi **Manette**, **Mises à jour** et **Aide**, et en bas **Discord**, **Signaler**, **Langue**
(English, Português, Français, Español, Deutsch, Italiano, Русский) et **Thème** (Leonida, Plum, Midnight, Vice,
Graphite, Daylight, Console).

## Moteurs

| Moteur | Pour | Notes |
|---|---|---|
| **Moteur edupode** | NVIDIA et Intel (par défaut) | Notre moteur, basé sur VIctory. DLSS, génération d'images, le menu F1, les cheats F8 et les mods. |
| **larp-amd** (par iceboerg00) | Radeon RX 6000 / 7000 / 9000 (par défaut) | FSR et génération d'images ; menu graphique F10, FPS F9. Téléchargé depuis sa version officielle (vérifiée). |
| **Moteur de Belobug** | Alternative | Gardé pour les joueurs qui le choisissent. |

Le launcher choisit le meilleur pour ta carte. Si tu en choisis un dans les Réglages, il garde ton choix.

## Touches en jeu

| Touche | Moteur edupode | larp-amd |
|---|---|---|
| **F1** | Menu des réglages (appliqués au prochain JOUER) | |
| **F2** | Liste des contrôles | |
| **F3** | Panneau de stats (FPS, graphiques, CPU, mémoire) | |
| **F4** | Libérer la souris (pour les menus) | |
| **F5 / F6** | Aide aux contrôles / FAQ | |
| **F7** | Cacher ou afficher la liste des touches | |
| **F8** | Menu des cheats (Xbox Game Trainer par edupode) | |
| **F9 / F10** | | FPS / menu graphique |
| **Pavé num. 1-9** (ou Alt + 1-9) | Marquer un problème et prendre une image pour ton rapport | |

Conduire au clavier : active **Verr. Maj**.

## Manette

Les manettes Xbox et PlayStation (PS4 / PS5) marchent directement, avec les bonnes icônes de boutons. Souris et
clavier aussi, en QWERTY et en AZERTY. La page **Manette** montre toutes les commandes.

## Sauvegardes

- **Bibliothèque de sauvegardes** : tes sauvegardes avec une copie avant chaque changement, et « Restaurer une copie ».
- **Éditeur de sauvegardes** (Moteur et matériel > Modifier les sauvegardes, Xbox Game Trainer par edupode) : argent,
  personnages, armes, voitures, progression, et chaque valeur d'une sauvegarde expliquée, en six langues.
- **Partager ma sauvegarde** / **importer une sauvegarde partagée** depuis la [Communauté](#communauté).

## Signaler et aide

- **Signaler** (en bas de la barre) : envoie à l'équipe les journaux de tes dernières parties, tes marques
  (pavé num. 1-9) et jusqu'à 3 images.
- **Aide** : les réponses aux problèmes courants, et un lien vers notre Discord.

## Mises à jour et sécurité

- Le launcher **se met à jour tout seul** dans les 5 minutes qui suivent une nouvelle version, jeu fermé. Les mises à
  jour remplacent tous les fichiers d'un coup et reviennent en arrière si quelque chose échoue.
- Chaque mise à jour est **signée** : le launcher refuse tout fichier dont la signature ou le SHA-256 ne correspond
  pas (`SHA256SUMS.txt` dans chaque version). Les programmes sont construits par GitHub Actions.
  Plus d'infos : [docs/SAFETY.md](docs/SAFETY.md).

## Linux et Steam Deck

Le paquet Linux (AppImage, zip ou tar.gz) contient Julia's Launcher pour Linux, qui trouve **Proton** (celui de
Steam, GE, CachyOS) ou **Wine**, garde son propre préfixe et lance le même moteur avec le mode choisi.

## Vie privée

Le launcher parle à notre propre serveur, **vi.felicien.xyz** :

- une fois par minute, qu'il est ouvert et si une partie tourne (pour compter les joueurs en ligne), avec un
  identifiant d'installation au hasard ;
- les rapports, seulement quand tu appuies sur Signaler ;
- ton matériel et tes FPS, seulement si le partage du matériel est activé (pour les moyennes des joueurs).

**Aucun nom et aucune adresse IP ne sont gardés.** La connexion Discord sert seulement à afficher ton nom et ton
avatar sur ce que tu partages, et s'enlève en te déconnectant.

## Problèmes courants

- **Windows Defender dit que c'est une menace (Wacatac)** : une fausse alerte sur les nouveaux programmes non signés.
  Sécurité Windows > Historique de protection > Autoriser sur l'appareil.
- **« Un fichier du jeu manque »** : le launcher le nomme ; le dossier de ton jeu est incomplet.
- **Le premier lancement est lent** : les shaders se préparent ; les suivants sont rapides.
- **Z (ou W) ne fait pas avancer la voiture** : active Verr. Maj. **F5** en jeu aide pour les contrôles.
- Autre chose : **Signaler** dans la barre, et dis-le-nous sur Discord.

## Licence

Julia's Launcher et le moteur sont sous **GPL-3.0-or-later** ([LICENSE](LICENSE)) ; le code du launcher est dans
chaque version (`launcher-source.zip`). Mentions légales : [LEGAL.md](LEGAL.md). Merci à edupode, aux auteurs de
VIctory et à tous ceux dont le travail sert de base au moteur.
