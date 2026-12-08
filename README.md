# ⚔️ Shadow Fight: Titan's Arena

A 2D shadow-style fighting game built entirely with **HTML5, CSS, and Vanilla JavaScript**. Step into the arena as a shadow warrior, level up, unlock powerful weapons, armor, and magic, and defeat legendary bosses across a 3-Act story mode, survival challenges, or head-to-head PvP battles!

---

## ✨ Features

* **3-Act Story Mode:** Progress step-by-step through iconic locations, defeat guards to earn Guard EXP (G-EXP), and take down three powerful bosses:
  * **Act I – Shadow Woods:** Boss **Lynx** *(Claw Master)*
  * **Act II – Misty Temple:** Boss **Hermit** *(Twin Swords & Lightning)*
  * **Act III – Titan's Citadel:** Boss **Titan** *(Giant Robot Overlord)*
* **Multiple Game Modes:**
  * **Story Mode:** Linear progression with equipment and EXP requirements.
  * **Citadel Survival:** Survive 10 waves of increasingly tough guards (a second guard joins when the first hits 50% HP).
  * **Training Ground:** Practice combos and moves against an invincible dummy.
  * **Local & Online PvP:** Play with a friend on the same keyboard or online via Peer-to-Peer rooms.
* **Deep RPG Progression & Customization:**
  * Unlock **15 weapons**, **10 magics**, **6 helmets**, **6 armors**, **7 throwing items**, **4 fighting styles**, and **6 playable fighters** (such as *Cyber Samurai*, *Shadow Lord*, and *Eclipse Titan*).
  * Upgrade max HP, magic damage, and equip special gear effects like *Life Steal, Poison, Bleeding, Time Bomb,* and *Damage Absorb*.
* **Dynamic Combat Mechanics:**
  * **Style Meter:** Chain diverse moves (`PASSIVE` ➔ `HARD` ➔ `BRUTAL` ➔ `AGGRESSIVE` ➔ `CRAZY` ➔ `FANTASTIC`) to boost damage output.
  * **Dynamic Weather & Atmosphere:** Automated weather changes (*Moonlit, Rain, Wind, Lightning*) with procedural sound effects and cheering spectators.
* **Zero-Dependency Architecture:** Everything runs inside a single `index.html` file using HTML5 Canvas 2D and the Web Audio API—no sprite sheets or game engines required.

---

## 🛠️ Tech Stack

* **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Graphics:** HTML5 Canvas 2D (100% procedural rendering for fighters, weapons, and VFX)
* **Audio:** Web Audio API (synthesized SFX and weather ambience) + optional custom `.mp3` BGM support
* **Multiplayer:** [PeerJS](https://peerjs.com/) (WebRTC P2P connection)
* **Storage:** Browser `localStorage` (automatic progress saving)

---

## 🚀 How to Run

1. **Clone or Download** this repository to your computer.
2. Open the project folder and **double-click `index.html`** to launch it in any modern browser (*Chrome, Edge, or Firefox*).
3. **Click once inside the game window** to initialize audio and background music.

> **Note:** An internet connection is only required if you want to play **Online PvP**. Story Mode, Survival, Training, and Local 2-Player work 100% offline.

### Optional Assets
The game works out-of-the-box with built-in procedural visuals and sounds. If you wish to use custom backgrounds or music, place the following optional files in the **same directory** as `index.html`:
* **Backgrounds (`.jpg` / `.png`):** `bg1`–`bg6`, `citadel1`–`citadel4`, `training_bg`
* **Music (`.mp3`):** `load_bgm`, `training_bgm`, `char_select_bgm`, `map1_bgm1`–`3`, `map2_bgm1`–`2`, `bgm`

---

## 🎮 Controls

All keyboard and mouse bindings can be customized in-game via **MENU ➔ CONTROLS**.

### Default Keyboard Controls (Player 1)
| Key | Action |
| :--- | :--- |
| **`A` / `D`** | Move Left / Move Right |
| **`W`** | Jump |
| **`S`** (Hold) | Shield / Block |
| **`Space`** | Weapon Attack *(also starts fight from map)* |
| **`J`** | Punch *(fixed key)* |
| **`K`** | Kick |
| **`F`** | Grapple (close) / Throw Item (ranged) |
| **`E`** | Cast Magic *(when Magic bar is full)* |
| **`H`** | Use Health Potion *(heals 55 HP)* |

### Mouse & Touch Controls
* **Left Click:** Weapon Attack
* **Middle Click:** Kick
* **Right Click:** Cast Magic
* **On-Screen Mouse Pad:** Toggle `Mouse Pad: ON/OFF` in the menu to play entirely with a mouse or trackpad.

---

## 🤝 Playing with a Friend (PvP)

Matches are **Best-of-3 (First to win 2 rounds)**.

### 1. Same Computer (`SAME LAP 2P`)
Navigate to **MENU ➔ PVP ➔ SAME LAP 2P**:
* **Player 1:** Uses default keyboard controls (`A/W/S/D`, `Space`, `J`, `K`, `F`, `E`, `H`).
* **Player 2:** `Arrow Keys` (Move/Jump/Block), `Enter` (Attack), `/` (Kick), `Right Shift` (Magic).

### 2. Online Multiplayer (WebRTC)
1. Both players open `index.html` in their browsers.
2. **Host:** Go to **MENU ➔ PVP ➔ HOST ONLINE ROOM** to generate a room code (e.g., `SF1234`) and share it with your friend.
3. **Guest:** Go to **MENU ➔ PVP**, enter the room code, and click **JOIN ROOM**.
4. Once connected, the host clicks **START ONLINE 2-LAP FIGHT**. Both players use standard Player 1 controls.

---

## 💾 Save System

* Game progress is **automatically saved** in your browser's `localStorage`.
* To start fresh, click **NEW GAME (RESET)** on the start screen or clear your browser's site data.

## 📸 Screenshots

![Game Arena](screenshot1.png)
![Boss Battle](screenshot2.png)
![Boss Battle2](screenshot3.png)
![Task](screenshot4.png)
![Menu](screenshot5.png)
![Key and Mouse Settings](screenshot6.png)

