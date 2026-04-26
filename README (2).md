# UMBRA 🌑
### *La Lumière Est Dangereuse / The Light Is Dangerous*

> *"Dans l'ombre, tu survivras." / "In the shadows, you will survive."*

---

## 🇫🇷 Description

**UMBRA** est un jeu FPS stealth 3D développé en 36 heures dans le cadre de la compétition **UJAM**, sur le thème *"La Lumière Est Dangereuse"*.

Tu incarnes **SHADE**, un agent de la résistance équipé d'une combinaison photons-absorbante. Dans un futur dystopique, le gouvernement a militarisé la lumière. Les zones éclairées sont mortelles. Infiltre les installations ennemies en restant dans l'obscurité, résous des puzzles de lumière, et découvre la vérité.

## 🇬🇧 Description

**UMBRA** is a 3D stealth FPS game developed in 36 hours for the **UJAM** game jam, on the theme *"The Light Is Dangerous"*.

You play as **SHADE**, a resistance agent wearing a photon-absorbing suit. In a dystopian future, the government has weaponized light. Illuminated zones are lethal. Infiltrate enemy facilities by staying in the shadows, solve light puzzles, and uncover the truth.

---

## 🎮 Gameplay

| 🇫🇷 | 🇬🇧 |
|---|---|
| Évitez les zones de lumière — elles vous tuent | Avoid light zones — they kill you |
| Gérez votre **jauge d'exposition** | Manage your **exposure gauge** |
| Déplacez des miroirs pour dévier les rayons | Move mirrors to redirect light beams |
| Éteignez les lumières via les interrupteurs | Turn off lights using switches |
| Évitez les gardes et leurs lampes torches | Avoid guards and their flashlights |
| Collectez des fragments narratifs | Collect narrative fragments |

---

## 👾 Ennemis / Enemies

| Ennemi / Enemy | Description FR | Description EN |
|---|---|---|
| **Garde Standard** | Patrouille fixe, lampe torche | Fixed patrol, flashlight |
| **Garde Lourd** | Large cône lumineux, blindé | Wide light cone, armored |
| **Technicien** | Active les projecteurs à distance | Remotely activates spotlights |
| **Drone Photonique** | Surveillance aérienne, détecte dans l'ombre | Aerial surveillance, detects in shadows |

---

## 🔦 Dangers Lumineux / Light Hazards

| Type | FR | EN |
|---|---|---|
| **Projecteur Fixe** | Zone de lumière mortelle | Lethal light zone |
| **Rayon Photonique** | Faisceau instantané mortel | Instant lethal beam |
| **Grille de Lumière** | Barrières lumineuses | Light barrier grid |
| **Lumière Intensifiée** | S'amplifie avec le temps | Intensifies over time |

---

## 🛠 Stack Technique / Tech Stack

- **Moteur / Engine :** [Godot Engine 4.6.2](https://godotengine.org)
- **Langage / Language :** GDScript
- **Rendu / Renderer :** Compatibilité (OpenGL)
- **Plateforme / Platform :** Windows / Linux / macOS

---

## 📁 Structure du Projet / Project Structure

```
UMBRA/
├── scenes/
│   ├── player.tscn          # Joueur FPS / FPS Player
│   ├── guard.tscn           # Garde ennemi / Enemy guard
│   ├── level_1.tscn         # L'Éveil / The Awakening
│   ├── level_2.tscn         # La Grille / The Grid
│   ├── level_3.tscn         # Les Sentinelles / The Sentinels
│   ├── level_4.tscn         # Le Labyrinthe / The Labyrinth
│   ├── level_5.tscn         # La Vérité / The Truth (Boss)
│   └── main_menu.tscn       # Menu principal / Main menu
├── scripts/
│   ├── player.gd            # Mouvement + détection lumière
│   ├── guard.gd             # IA des gardes / Guard AI
│   ├── light_detector.gd    # Système détection lumière
│   ├── mirror.gd            # Interaction miroir / Mirror interaction
│   └── game_manager.gd      # Gestion globale / Global manager
├── assets/
│   ├── sounds/              # SFX + musique / Music
│   └── fonts/               # Polices / Fonts
├── .gitignore
└── project.godot
```

---

## 🚀 Installation & Lancement / Setup & Run

```bash
# 1. Cloner le repo / Clone the repo
git clone https://github.com/TON_USERNAME/UMBRA.git

# 2. Ouvrir dans Godot 4.6.2 / Open in Godot 4.6.2
#    File > Import > Sélectionner project.godot

# 3. Lancer / Run
#    Appuyer sur F5 / Press F5
```

---

## 🎨 Palette de Couleurs / Color Palette

| Rôle / Role | Hex |
|---|---|
| Fond / Background | `#0a0a0c` |
| Ombre / Shadow | `#13141a` |
| Béton / Concrete | `#2a2d35` |
| Gris / Grey | `#3a3d47` |
| Gris bleuté / Blue-grey | `#404550` |
| **Danger** | `#c0392b` |

---

## 🎵 Crédits Audio / Audio Credits

- Musique / Music : [OpenGameArt.org](https://opengameart.org) — Licence CC0
- SFX : [Freesound.org](https://freesound.org) — Licence CC0

---

## .gitignore recommandé

> Ajoute ce fichier `.gitignore` à la racine de ton projet Godot :

```gitignore
# Godot
.godot/
*.import
export_presets.cfg

# Builds
builds/

# OS
.DS_Store
Thumbs.db
```

---

## 📜 Licence / License

Projet réalisé dans le cadre de UJAM — compétition universitaire de développement de jeux vidéo en 36h.  
*Project made for UJAM — university 36h game development competition.*

---

<p align="center">
  <strong>UMBRA</strong> — UJAM 2026 &nbsp;|&nbsp; Godot 4.6.2 &nbsp;|&nbsp; FPS Stealth 3D
  <br>
  <em>"Dans l'ombre, tu survivras."</em>
</p>
