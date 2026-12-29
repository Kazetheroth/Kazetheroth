<div align="center">

[Français](https://github.com/Kazetheroth/Kazetheroth/blob/main/README.md) · **English**

# Medhi FOULGOC

**Developer · Founder of [@forgesoftware-fs](https://github.com/forgesoftware-fs) & [@HeoliaGG](https://github.com/HeoliaGG)**

Software engineer at Sopra Steria · Orsay, France 🇫🇷

[![Forgesoftware](https://img.shields.io/badge/forgesoftware.fr-blog-0077B5?style=for-the-badge&logo=hashnode&logoColor=white)](https://www.forgesoftware.fr/)
[![GitHub](https://img.shields.io/badge/46_public_repos-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kazetheroth?tab=repositories)

</div>

---

## 🚀 About me

I design web applications and games, from prototype to production:
**TypeScript/Node.js**, **PHP/Laravel**, **Python** and **Three.js**, with reproducible
environments built on **Docker Compose**. Curious about LLMs applied to software development,
I regularly experiment with what models can build on their own.

## 🛠️ Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

## 🖥️ Homelab

- **Server**: Dell PowerEdge T620
- **GPUs**: 2× NVIDIA RTX A5000 (24 GB) · 1× NVIDIA RTX A4000 (16 GB) · 1× NVIDIA RTX 3080 Ti (12 GB)
- **Total VRAM**: 76 GB, for local model inference and AI experiments

### ⚡ Local LLM benchmarks on 1× RTX A5000

Generation speeds measured with a warm cache, one request at a time, unless stated otherwise.

#### Qwen4-35B-A3B

| Profile | Standard | Abliterated |
| :--- | :--- | :--- |
| Base | **~90 tok/s** | 62 to 82 tok/s |
| `-1M` | 62 to 68 tok/s | 54 to 66 tok/s |
| `-code` (code) | **128 to 139 tok/s** | **122 to 129 tok/s** |
| `-code` (free text) | 95 tok/s | 97 tok/s |
| `-vision` | 85 to 94 tok/s | 79 to 87 tok/s |
| `-vision-1M` | 55 to 61 tok/s | 46 to 58 tok/s |
| `-vision-code` (code) | 93 to 136 tok/s | 123 to 128 tok/s |
| `-vision-code` (free text) | 63 tok/s | 95 tok/s |

**Long context** (standard version): 45.5 tok/s with 457k tokens of context filled on the base
profile (512k), 44 tok/s with 178k tokens on the `-1M` profile.

**Models**: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) in `UD-IQ4_XS` ·
[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) in `Mix-33G`.
All `-vision` profiles use unsloth's `mmproj-BF16.gguf` image encoder.

#### Muse Glimmer 1.5 30B

| Profile | Code | Prose |
| :--- | :--- | :--- |
| Base (DFlash `n-max 7`) | ~100 tok/s | **~60 tok/s** |
| `-code` (DFlash `n-max 15`) | **~145 tok/s** | ~51 tok/s |

**Setup**: speculative decoding with a DFlash drafter, vision enabled, 512k-token context
shared between 2 simultaneous sessions, all within ~23.7 GB of VRAM.

**Model**: [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) in `UD-Q4_K_XL`,
with `mmproj` in `Q8_0` and the DFlash drafter in `Q4_K_M`.

#### NemoChonk-Nano-95B-A7B

| Scenario | Generation |
| :--- | :--- |
| Single request, warm cache | **50 to 57 tok/s** (max. 61.7) |
| `-vision` profile | 43 to 49 tok/s |
| 13k-token prompt | 39.6 tok/s (prompt processing: 883 tok/s, i.e. 15 s) |
| Two simultaneous requests | 35 to 40 tok/s each |
| Right after loading | 9 to 15 tok/s at first |

**Model**: [AtomicChat/NemoChonk-Nano-95B-A7B-GGUF](https://huggingface.co/AtomicChat/NemoChonk-Nano-95B-A7B-GGUF) in `Q3_K_M`.
The `-vision` profile adds the `mmproj` image encoder in BF16.

---

## 🌟 Featured projects

### 🎮 Ascension — Autels & Sortilèges 🔒

> *Private repository — access on request.*

**Server-authoritative 1v1** web game: migrating a hotseat prototype to a true online platform.
**TypeScript** monorepo (game server, game UI) backed by a **Laravel/MariaDB** platform
(identity, catalogue, collections, decks, lobby, tickets, match history).
Fully containerised development with Docker Compose, automatically deployed staging.

`TypeScript` `PHP` `Laravel` `Docker` `MariaDB`

### 🎲 Heolia — character management for tabletop RPGs 🔒

> *Private repository — access on request.*

**Laravel** application for running a role-playing universe: characters, races, ethnicities,
character sheets, inventories and equipment, catalogue administration, CSV imports of skills
and spells, game rooms and online session components. Complete Docker environment
(PHP 8.4, MySQL, Vite, phpMyAdmin).

`PHP` `Laravel` `Blade` `MySQL`

### 🤖 Lilith — 3D desktop AI assistant 🔒

> *Private repository — access on request.*

A 3D assistant that lives on the **Windows** desktop: say "Hé Lilith" and she appears in a
transparent window and answers out loud, in French. A **Python** orchestrator connects the avatar
(**Electron**, three-vrm), speech recognition (Whisper) and the voice (Pocket TTS), both running
locally, and the language models, **online or local** as you choose.

- **Taking action**: web search, browsing, Gmail and Outlook email, documents, reminders, PC troubleshooting
- **Keeping you in control**: she asks for a "yes" before buying, sending, publishing or deleting
  anything, and never fills in a password
- **Living her own life**: she keeps memories and picks her own gestures and outfits

`Python` `JavaScript` `Electron` `Three.js` `Go` `LLM`

### 🧱 [MineCraft Web — playable voxel clone](https://github.com/Kazetheroth/qwen4-minecraft-clone)

Playable Minecraft clone contained in **a single `index.html` file** (~1,260 lines),
with no build step or server — its only dependency is Three.js via CDN. Infinite procedural voxel
world, textures drawn 100% on canvas, full FPS physics, Minecraft-style water physics,
day/night cycle, `localStorage` saves.
Built as a **benchmark of the Qwen4 35B A3B model**: the game was entirely generated by the model,
iterated on through gameplay, then validated by 34 regression tests.

**▶ [Play online](https://kazetheroth.github.io/qwen4-minecraft-clone/)** · `HTML` `Three.js` `JavaScript`

### 📄 [PDF Interleave](https://github.com/Kazetheroth/pdf-interleave)

Python tool for interleaving PDFs: **CLI** (ascending/descending interleave, custom ranges,
concatenation of N PDFs, image → PDF conversion with EXIF auto-orientation)
and **RAM-only web version** (100% in-memory processing, ephemeral download links,
video screenshot extraction). MIT licensed.

`Python` `FastAPI` `CLI` `MIT`

### 🕵️ [Bail Out](https://ldjam.com/events/ludum-dare/58/bail-out) — Ludum Dare 58 🔒

> *Private repository (Ludum-Dare-58) — access on request.*

You're not a thief… technically. Play as a **bailiff** tasked with recovering seized items
from the home of **Johnny Kash**, a grumpy old man who hates visitors. Discretion comes first:
grab as many valuables as you can while keeping an eye on his **anger gauge**. Take an item
within his field of view and he gets angry; push things too far and he chases you. At 100% rage,
run for your car before he catches you! A mix of **stealth**, **tension** and **absurd comedy**,
where greed meets a bad temper.

**Credits** — Dev: [Pierre-marie](https://github.com/pim103), Kazetheroth,
[Lastuck](https://github.com/lastuck) · 3D Art: Lastuck · 2D Art: Kazetheroth, Lastuck ·
Voices: Johnny (Kazetheroth), the bailiff (Pierre-Marie)

**▶ [Play online](https://play.unity.com/en/games/60996ec1-5f51-43bc-9255-739137d69a77/bail-out)** · **🎮 [Ludum Dare 58 page](https://ldjam.com/events/ludum-dare/58/bail-out)** · `Unity` `C#` `Game jam`

---

## 📊 GitHub stats

<div align="center">

![Kazetheroth's GitHub stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Kazetheroth&theme=github_dark)
![Most used languages](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Kazetheroth&theme=github_dark)

![Contribution streak](https://streak-stats.demolab.com?user=Kazetheroth&theme=github-dark-blue&hide_border=true)

</div>

---

<div align="center">

*Repositories since November 2015 · [Forgesoftware](https://www.forgesoftware.fr/) · [@HeoliaGG](https://github.com/HeoliaGG)*

</div>
