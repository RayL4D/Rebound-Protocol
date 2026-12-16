# Rebound Protocol

<p align="center">
  <img src="rebound_protocol_logo.png" alt="Logo Rebound Protocol" width="420">
</p>

Jeu d'action 3D en vue du dessus (roguelite), développé avec **Godot 4.6** et **GDScript**, jouable sur **PC et Android**, en solo ou en **coopération en ligne de 2 à 4 joueurs**.

Le joueur incarne un robot équipé d'un bouclier : au lieu de tirer, il **pare et renvoie les projectiles ennemis**. Une parade au bon moment déclenche un renvoi critique.

> Projet réalisé pendant un stage de 8 semaines (avril – juin 2026), en équipe de deux, sous le nom de studio **L-Trois Studio**.

---

## Fonctionnalités

- **Combat basé sur la parade** : bouclier orienté à la souris (ou au joystick), trois états de renvoi (absorbé, standard, critique), dash et saut offensifs, invincibilité courte après un coup.
- **11 types d'ennemis** aux comportements distincts (tir simple, rafale, shotgun, mortier, sniper, mines, mêlée, bouclier…) et un **boss en deux phases** (charges, invocations, rugissement).
- **Progression** : pièces, boutique d'améliorations permanentes, système d'XP et de compétences avec tirage de rareté, coffres, checkpoints.
- **Sauvegarde multi-slots chiffrée** (5 emplacements) avec contrôle d'intégrité anti-triche.
- **Coopération en ligne 2 à 4 joueurs**, PC et mobile mélangés, via un code de salon.
- **Version Android** : joysticks virtuels, visée automatique, interface adaptée.
- Audio en trois couches (musique avec fondu enchaîné, ambiance, effets), traduction FR / EN / ES, menu paramètres.

## Stack technique

| Domaine | Outils |
| --- | --- |
| Moteur / langage | Godot 4.6 (Forward+), GDScript |
| Réseau | WebRTC (GDExtension `webrtc-native`), serveurs STUN, serveur relais Python hébergé sur Render |
| Mobile | Export Android, addon `virtual_joystick` |
| Assets | Modèles low-poly Kenney, Blender, musiques itch.io, effets sonores générés |
| Organisation | Git / GitHub (branches `master`, `Alpha`, features, pull requests), Trello, Game Design Document |

## Architecture

```
scripts/
├── autoloads/     # Singletons globaux : réseau, musique, ambiance, XP, score
├── player/        # Joueur, bouclier, timing de parade
├── enemies/
│   ├── Enemy.gd   # Classe de base commune à tous les ennemis
│   ├── types/     # PetDog, PetCat, PetMonkey… + BossLion (héritent de Enemy)
│   └── components/# Armes réutilisables : WeaponBullet, WeaponMortar, WeaponBurst…
├── projectiles/   # Balles, balles renvoyées, obus de mortier, mines
├── levels/        # Arènes, vagues d'ennemis, checkpoints, tutoriel
├── coop/          # Arène et écran de mort en mode coopératif
├── save/          # Sauvegarde chiffrée et catalogue de la boutique
├── skills/        # Catalogue des compétences
└── ui/            # HUD, menus, contrôles mobiles
relay/             # Serveur relais / signalisation WebRTC (Python, sans dépendance)
```

### Héritage et composition pour les ennemis

- **Héritage** : `Enemy.gd` regroupe ce que tous les ennemis ont en commun (points de vie, gravité, poursuite du joueur, dégâts, mort, animations). Chaque type (`PetDog`, `PetMonkey`…) l'étend et ne redéfinit que son déplacement et ses comportements spéciaux.
- **Composition** : les armes sont des nœuds enfants indépendants (`WeaponBullet`, `WeaponMortar`, `WeaponShotgun`, `WeaponTrap`…). L'ennemi délègue le tir à son arme.

> L'héritage définit ce que l'ennemi **est**, la composition définit ce qu'il **a**. Ajouter un ennemi ne demande de toucher à aucun autre.

### Mode coopératif en ligne

1. L'hôte crée un salon : le **serveur relais** (`relay/server.py`) génère un code aléatoire de 6 caractères.
2. Les autres joueurs rejoignent avec ce code ; le relais sert de **serveur de signalisation** (échange des offres / réponses WebRTC).
3. Les joueurs se connectent ensuite en **pair-à-pair via WebRTC**, avec des serveurs STUN pour traverser les box sans ouvrir de ports.
4. L'hôte fait autorité sur les ennemis, les vagues et les gains ; positions, tirs, pièces et XP sont synchronisés pour tous.

En résumé : HTTP/TCP pour se trouver et se connecter, WebRTC pour jouer en temps réel. Un mode LAN (WebSocket) existe aussi.

### Sauvegarde sécurisée

- Fichier chiffré en **AES-256** (`FileAccess.open_encrypted_with_pass`).
- Contenu signé en **HMAC-SHA256** avec un sel : une sauvegarde modifiée à la main est détectée et rejetée.
- Limite connue : la clé est embarquée dans le client. Une protection complète demanderait de stocker la clé (ou la sauvegarde) côté serveur.

## Lancer le projet

### Le jeu

1. Installer [Godot 4.6](https://godotengine.org/download).
2. Cloner le dépôt puis ouvrir `project.godot` dans Godot.
3. Lancer avec **F5** (la scène de départ est l'écran de démarrage).

Un export Android est disponible à la racine : `Rebound Protocol.apk`.

### Le serveur relais (optionnel, pour la coop en ligne)

Le jeu utilise par défaut le relais hébergé sur Render. Pour le lancer en local :

```bash
cd relay
python server.py
```

Aucune dépendance externe : uniquement la bibliothèque standard Python.

## Commandes (PC)

| Action | Touche |
| --- | --- |
| Se déplacer | W A S D ou flèches |
| Viser | Souris |
| Parer / renvoyer | Clic gauche ou droit |
| Sauter | Espace |
| Dash | Maj |
| Tourner la caméra | Q / E, ou clic maintenu + glisser |
| Interagir (coffres, boutique) | F |
| Pause | Échap |

## Documentation

- `gdd-rebound-protocol.docx` : Game Design Document
- `Scénario Rebound Protocol.docx` : histoire et univers
- `Documentation Coop.docx` : fonctionnement du mode coopératif
- `charte-graphique.html` : palette et charte graphique
- `Rapport de stage - Rebound Protocol - Rayan LADRAIT.docx`

## Équipe

- **Rayan Ladrait** ([@RayL4D](https://github.com/RayL4D)) : gameplay, architecture des ennemis et du boss, mode coopératif en ligne, sauvegarde, version mobile, audio
- **Kevin** ([@KevinSIDER](https://github.com/KevinSIDER)) : cartes et niveaux, arène coop, clé du boss et portail, scénario
- **Sacha** : cartes du deuxième niveau (fin de projet)
