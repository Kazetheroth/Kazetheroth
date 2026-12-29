<div align="center">

**Français** · [English](https://github.com/Kazetheroth/Kazetheroth/blob/main/README.en.md)

# Medhi FOULGOC

**Développeur · Fondateur de [@forgesoftware-fs](https://github.com/forgesoftware-fs) & [@HeoliaGG](https://github.com/HeoliaGG)**

Ingénieur développement chez Sopra Steria · Orsay, France 🇫🇷

[![Forgesoftware](https://img.shields.io/badge/forgesoftware.fr-blog-0077B5?style=for-the-badge&logo=hashnode&logoColor=white)](https://www.forgesoftware.fr/)
[![GitHub](https://img.shields.io/badge/46_repos_publics-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kazetheroth?tab=repositories)

</div>

---

## 🚀 À propos de moi

Je conçois des applications web et des jeux, du prototype à la mise en production :
**TypeScript/Node.js**, **PHP/Laravel**, **Python** et **Three.js**, avec des environnements
reproductibles via **Docker Compose**. Curieux des LLM appliqués au développement,
j'expérimente régulièrement ce que les modèles peuvent construire de leur propre chef.

## 🛠️ Stack technique

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

## 🖥️ Homelab

- **Serveur** : Dell PowerEdge T620
- **GPU** : 2× NVIDIA RTX A5000 (24 Go) · 1× NVIDIA RTX A4000 (16 Go) · 1× NVIDIA RTX 3080 Ti (12 Go)
- **VRAM totale** : 76 Go, pour l'inférence de modèles et les expérimentations IA en local

### ⚡ Benchmarks LLM locaux sur 1× RTX A5000

Vitesses de génération mesurées à cache chaud, une requête à la fois, sauf mention contraire.

#### Qwen4-35B-A3B

| Profil | Standard | Abliterated |
| :--- | :--- | :--- |
| Base | **~90 tok/s** | 62 à 82 tok/s |
| `-1M` | 62 à 68 tok/s | 54 à 66 tok/s |
| `-code` (code) | **128 à 139 tok/s** | **122 à 129 tok/s** |
| `-code` (texte libre) | 95 tok/s | 97 tok/s |
| `-vision` | 85 à 94 tok/s | 79 à 87 tok/s |
| `-vision-1M` | 55 à 61 tok/s | 46 à 58 tok/s |
| `-vision-code` (code) | 93 à 136 tok/s | 123 à 128 tok/s |
| `-vision-code` (texte libre) | 63 tok/s | 95 tok/s |

**Contexte long** (version standard) : 45,5 tok/s avec 457k tokens de contexte rempli sur le profil
de base (512k), 44 tok/s avec 178k tokens sur le profil `-1M`.

**Modèles** : [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) en `UD-IQ4_XS` ·
[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) en `Mix-33G`.
Les profils `-vision` utilisent tous l'encodeur d'images `mmproj-BF16.gguf` d'unsloth.

#### Muse Glimmer 1.5 30B

| Profil | Code | Prose |
| :--- | :--- | :--- |
| Base (DFlash `n-max 7`) | ~100 tok/s | **~60 tok/s** |
| `-code` (DFlash `n-max 15`) | **~145 tok/s** | ~51 tok/s |

**Configuration** : décodage spéculatif avec drafter DFlash, vision activée, contexte de 512k tokens
partagé entre 2 sessions simultanées, le tout dans ~23,7 Go de VRAM.

**Modèle** : [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) en `UD-Q4_K_XL`,
avec `mmproj` en `Q8_0` et drafter DFlash en `Q4_K_M`.

#### NemoChonk-Nano-95B-A7B

| Scénario | Génération |
| :--- | :--- |
| Une requête, cache chaud | **50 à 57 tok/s** (max. 61,7) |
| Profil `-vision` | 43 à 49 tok/s |
| Prompt de 13k tokens | 39,6 tok/s (lecture du prompt : 883 tok/s, soit 15 s) |
| Deux requêtes simultanées | 35 à 40 tok/s chacune |
| Juste après chargement | 9 à 15 tok/s au début |

**Modèle** : [AtomicChat/NemoChonk-Nano-95B-A7B-GGUF](https://huggingface.co/AtomicChat/NemoChonk-Nano-95B-A7B-GGUF) en `Q3_K_M`.
Le profil `-vision` ajoute l'encodeur d'images `mmproj` en BF16.

---

## 🌟 Projets en vedette

### 🎮 Ascension — Autels & Sortilèges 🔒

> *Dépôt privé — accès sur demande.*

Jeu web **1v1 autoritaire** : migration d'un prototype hotseat vers une vraie plateforme online.
Monorepo **TypeScript** (game-server, game UI) adossé à une plateforme **Laravel/MariaDB**
(identité, catalogue, collections, decks, lobby, tickets, historiques de parties).
Développement 100 % conteneurisé via Docker Compose, staging déployé automatiquement.

`TypeScript` `PHP` `Laravel` `Docker` `MariaDB`

### 🎲 Heolia — gestion de personnages pour JDR 🔒

> *Dépôt privé — accès sur demande.*

Application **Laravel** pour gérer un univers de jeu de rôle : personnages, races, ethnies,
fiches, inventaires et équipements, administration du catalogue, imports CSV de compétences
et de sorts, salons de jeu et composants de séance en ligne. Environnement Docker complet
(PHP 8.4, MySQL, Vite, phpMyAdmin).

`PHP` `Laravel` `Blade` `MySQL`

### 🤖 Lilith — assistante IA 3D de bureau 🔒

> *Dépôt privé — accès sur demande.*

Une assistante en 3D qui vit sur le bureau de **Windows** : on dit « Hé Lilith », elle apparaît
dans une fenêtre transparente et répond à voix haute, en français. Un orchestrateur **Python**
relie l'avatar (**Electron**, three-vrm), l'écoute (Whisper) et la voix (Pocket TTS), qui tournent
toutes deux en local, et les modèles de langage, **en ligne ou en local** au choix.

- **Agir** : recherche web, navigation, mails Gmail et Outlook, documents, rappels, dépannage du PC
- **Garder le contrôle** : un « oui » est demandé avant d'acheter, d'envoyer, de publier ou de
  supprimer, et elle ne remplit jamais un mot de passe
- **Vivre sa vie** : elle garde des souvenirs et choisit elle-même ses gestes et ses tenues

`Python` `JavaScript` `Electron` `Three.js` `Go` `LLM`

### 🧱 [MineCraft Web — clone voxel jouable](https://github.com/Kazetheroth/qwen4-minecraft-clone)

Clone jouable de Minecraft tenant dans **un seul fichier `index.html`** (~1 260 lignes),
sans build ni serveur — seule dépendance : Three.js via CDN. Monde voxel procédural infini,
textures 100 % dessinées sur canvas, physique FPS complète, physique de l'eau façon Minecraft,
cycle jour/nuit, sauvegarde `localStorage`.
Projet mené comme **benchmark du modèle Qwen4 35B A3B** : jeu intégralement généré par le modèle,
itéré au gameplay puis validé par 34 tests de régression.

**▶ [Jouer en ligne](https://kazetheroth.github.io/qwen4-minecraft-clone/)** · `HTML` `Three.js` `JavaScript`

### 📄 [PDF Interleave](https://github.com/Kazetheroth/pdf-interleave)

Outil Python d'interclassement de PDF : **CLI** (interleave ascendant/descendant, plages
personnalisées, concaténation de N PDF, conversion images → PDF avec auto-orientation EXIF)
et **version web RAM-only** (traitement 100 % en mémoire, liens de téléchargement éphémères,
extraction de screenshots vidéo). Sous licence MIT.

`Python` `FastAPI` `CLI` `MIT`

### 🕵️ [Bail Out](https://ldjam.com/events/ludum-dare/58/bail-out) — Ludum Dare 58 🔒

> *Dépôt privé (Ludum-Dare-58) — accès sur demande.*

Vous n'êtes pas un voleur… techniquement. Incarnez un **huissier de justice** chargé de
récupérer des objets saisis dans la maison de **Johnny Kash**, vieux ronchon qui déteste
les visiteurs. Discrétion avant tout : ramassez un maximum d'objets de valeur tout en
surveillant sa **jauge de colère**. Un objet pris dans son champ de vision et il s'énerve ;
poussez la chose trop loin et il vous chase. À 100 % de rage, filez à votre voiture avant
qu'il ne vous rattrape ! Un mélange d'**infiltration**, de **tension** et de **comédie
absurde**, où la cupidité croise le mauvais caractère.

**Crédits** — Dev : [Pierre-marie](https://github.com/pim103), Kazetheroth,
[Lastuck](https://github.com/lastuck) · 3D Art : Lastuck · 2D Art : Kazetheroth, Lastuck ·
Voix : Johnny (Kazetheroth), l'huissier (Pierre-Marie)

**▶ [Jouer en ligne](https://play.unity.com/en/games/60996ec1-5f51-43bc-9255-739137d69a77/bail-out)** · **🎮 [Page Ludum Dare 58](https://ldjam.com/events/ludum-dare/58/bail-out)** · `Unity` `C#` `Game jam`

---

## 📊 Stats GitHub

<div align="center">

![Stats GitHub de Kazetheroth](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Kazetheroth&theme=github_dark)
![Langages les plus utilisés](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Kazetheroth&theme=github_dark)

![Série de contributions](https://streak-stats.demolab.com?user=Kazetheroth&theme=github-dark-blue&hide_border=true)

</div>

---

<div align="center">

*Dépôts depuis novembre 2015 · [Forgesoftware](https://www.forgesoftware.fr/) · [@HeoliaGG](https://github.com/HeoliaGG)*

</div>