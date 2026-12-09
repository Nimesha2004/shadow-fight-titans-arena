# ⚔️ Shadow Fight: Titan's Arena

A 2D shadow-style fighting game built entirely with **HTML5, CSS, and Vanilla JavaScript**. Step into the arena as a shadow warrior, level up, unlock powerful weapons, armor, and magic, and defeat legendary bosses across a 3-Act story mode, survival challenges, 2v2 online team matches with voice chat, or head-to-head PvP battles!

---

## ✨ Features

* **3-Act Story Mode:** Progress step-by-step through iconic locations, defeat guards to earn Guard EXP (G-EXP), and take down three powerful bosses:
  * **Act I – Shadow Woods:** Boss **Lynx** *(Claw Master)*
  * **Act II – Misty Temple:** Boss **Hermit** *(Twin Swords & Lightning)*
  * **Act III – Titan's Citadel:** Boss **Titan** *(Giant Robot Overlord)*
* **Multiple Game Modes:**
  * **Story Mode:** Linear progression (`Guard 1 -> Guard 2 -> Guard 3 -> Guard 4 -> BOSS`) with equipment and Guard EXP (G-EXP) requirements. Replay cleared guards to earn extra EXP.
  * **Citadel Survival:** Survive 10 rounds of increasingly tough guards (a second guard joins when the first hits 50% HP).
  * **Training Ground:** Practice combos and moves against an invincible dummy.
  * **1v1 PvP (Local & Online):** Play with a friend on the same keyboard (`SAME LAP 2P`) or online via Peer-to-Peer room codes.
  * **Team 2v2 Online (4 Players + Voice):** Host or join a room (e.g., `TM1234`), pick slots in **Team A (A1, A2)** or **Team B (B1, B2)**, customize fighter & weapon in the lobby, spectate duels, compete in Winners'/Losers'/Overtime tie-breakers, and use built-in voice chat (`MIC: OFF/ON` + per-player mute).
* **Mobile Mode & Touch Controls:** Switch between `MODE: PC` and `MODE: MOBILE` from the start screen or menu (auto-enabled on touch phones/tablets). Best played in **Landscape** orientation with the on-screen `MOVE` joystick, action buttons (`HIT`, `PUSH`, `KICK`, `JUMP`, `MAGIC`, `SHIELD`, `THROW`), and `POTION`.
* **Deep RPG Progression & Customization:**
  * Unlock **15 weapons**, **10 magics**, **6 helmets**, **6 armors**, **7 throwing items**, kicks, punches, throws, **4 fighting styles**, and **6 playable fighters** (including *Cyber Samurai*, *Shadow Lord*, and *Eclipse Titan*).
  * Upgrade max HP (`+25 Max HP` for 100 coins), buy potions (`60 coins`), upgrade magic damage (`+15 damage` for 100 coins), and equip special gear effects like *Life Steal, Poison, Bleeding, Weakness, Time Bomb, Damage Absorb,* and *Recovery*.
* **Dynamic Combat & Atmosphere:**
  * **Style Meter:** Chain diverse moves (`PASSIVE` ➔ `HARD` ➔ `BRUTAL` ➔ `AGGRESSIVE` ➔ `CRAZY` ➔ `FANTASTIC`) to boost damage output.
  * **Dynamic Weather & Atmosphere:** Automated weather changes (*Moonlit, Rain, Wind, Lightning*) with procedural sound effects and cheering spectators.
* **Zero-Dependency Architecture:** Everything runs inside a single `index.html` file using HTML5 Canvas 2D and the Web Audio API—no sprite sheets or game engines required.

---

## 🛠️ Tech Stack

* **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Graphics:** HTML5 Canvas 2D (100% procedural rendering for fighters, weapons, and VFX)
* **Audio:** Web Audio API (synthesized SFX and weather ambience) + optional custom `.mp3` BGM support
* **Multiplayer & Voice:** [PeerJS](https://peerjs.com/) (WebRTC peer-to-peer rooms and voice chat)
* **Storage:** Browser `localStorage` (automatic progress saving)

---

## 🚀 How to Run

1. **Clone or Download** this repository to your computer.
2. Open the project folder and **double-click `index.html`** to launch it in any modern browser (*Chrome, Edge, or Firefox*).
3. **Click once inside the game window** to initialize audio and background music.

> **Note:** An internet connection is required for **Online PvP**, **Team 2v2 Online**, and **Voice Chat** (microphone access on mobile browsers also requires an HTTPS connection such as GitHub Pages). Story Mode, Survival, Training, and Local 2-Player work offline.

### Optional Assets
The game works out-of-the-box with built-in procedural visuals and sounds. If you wish to use custom backgrounds or music, place the following optional files in the **same directory** as `index.html`:
* **Backgrounds (`.jpg` / `.png`):** `bg1`–`bg6`, `citadel1`–`citadel4`, `training_bg`
* **Music (`.mp3`):** `load_bgm`, `training_bgm`, `char_select_bgm`, `map1_bgm1`–`3`, `map2_bgm1`–`2`, `bgm`

---

## 🎮 Controls

All keyboard and mouse bindings can be customized in-game via **MENU ➔ CONTROLS** (`ESC` cancels, `RESET DEFAULT` restores defaults).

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
* **Default Mouse Buttons (in battle area):** Left Click = Weapon Attack, Middle Click = Kick, Right Click = Magic Power *(Shield / Throw can be bound in `MENU ➔ CONTROLS ➔ MOUSE BUTTONS`; `CLEAR MOUSE BINDS` clears bindings)*.
* **On-Screen Mouse Pad:** Toggle `Mouse Pad: ON/OFF` in the menu for mouse/trackpad play.
* **Mobile Mode:** `MOVE` joystick on the left (Left/Right move, Up jump, Down block), action buttons (`HIT`, `PUSH`, `KICK`, `JUMP`, `MAGIC`, `SHIELD`, `THROW`) on the right, and `POTION` at bottom-left.

---

## 🤝 Multiplayer Modes (PvP & Team 2v2)

### 1. Same Computer (`MENU ➔ PVP ➔ SAME LAP 2P`)
First to win **2 laps/rounds** takes the match:
* **Player 1:** `A / D / W / S`, `Space` (Attack), `J` (Punch), `K` (Kick), `F` (Throw), `E` (Magic), `H` (Potion).
* **Player 2:** `Arrow Keys` (Move/Jump/Block), `Enter` (Attack), `/` (Kick), `Right Shift` (Magic). Pick P2's weapon and fighter from the top buttons.

### 2. Online 1v1 PvP (`HOST ONLINE ROOM` / `JOIN ROOM`)
1. Both players open `index.html` (or the live site).
2. **Host:** Go to **MENU ➔ PVP ➔ HOST ONLINE ROOM**, share the generated room code (e.g., `SF1234`), and once connected click **START ONLINE 2-LAP FIGHT** (fight music such as Map 1, Map 2, or PVP song can also be selected).
3. **Guest:** Go to **MENU ➔ PVP**, enter the code, and click **JOIN ROOM**. Both use standard controls (`A/D/W/S`, `Space`, `J`, `K`, `F`, `E`, `H`).

### 3. Team 2v2 Online (`MENU ➔ PVP ➔ TEAM 2v2 ONLINE (4 PLAYERS + VOICE)`)
1. Host clicks **CREATE ROOM (HOST)** and shares the room code (e.g., `TM1234`); up to 3 teammates/opponents enter the code and click **JOIN ROOM**.
2. Players click a slot in **TEAM A (A1, A2)** or **TEAM B (B1, B2)** to sit (click your slot again to stand), and pick your Fighter and Weapon in the lobby.
3. Host selects **Rounds to win each duel** (`1` or `2`) and clicks **START TEAM MATCH** (balanced team sizes; `1v1` is also supported; fair stats: `120 HP` and `2 Potions` each, no level bonus).
4. **Duel Format:** Duel 1 (`A1 vs B1`) and Duel 2 (`A2 vs B2`) with live spectating and voice chat. If tied `1-1`, winners fight in **Winners' Final** and losers in **Losers' Match**; if still tied `2-2`, **Winners' Final** repeats in **Overtime**.
5. **Voice Chat:** Toggle **MIC: OFF (tap to talk)** to unmute/mute (green dot indicates active speaker; tap a player's `mute` option to mute them only for yourself).

---

## 💾 Save & Reset System

* Progress is **automatically saved** in your browser's `localStorage`.
* Click **NEW GAME (RESET)** on the start screen or clear browser site data to reset.
* Opening on a new device/browser starts fresh unless `localStorage` data is present.

  ## 📸 Screenshots

![Game Arena](screenshot1.png)
![Boss Battle](screenshot2.png)
![Boss Battle2](screenshot3.png)
![Task](screenshot4.png)
![Menu](screenshot5.png)
![Key and Mouse Settings](screenshot6.png)


