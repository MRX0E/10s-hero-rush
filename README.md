<div align="center">

# 🟢 10S HERO RUSH!

**反套路 10 秒地牢史莱姆三星解谜 & 巨型魔王反杀像素独立游戏**  
*Reverse-RPG 10-Second Dungeon Slime Puzzle & Giant Boss Rush — Single `<110KB` Zero-Dependency HTML5*

<br/>

[![Play on itch.io](https://img.shields.io/badge/▶_PLAY_ON_ITCH.IO-Slapjam_%234_Entry-fa5c5c?style=for-the-badge&labelColor=121216)](https://mrx0e.itch.io/10s-hero-rush)
[![Play on GitHub Pages](https://img.shields.io/badge/🌐_PLAY_IN_BROWSER-GitHub_Pages-38b863?style=for-the-badge&labelColor=121216)](https://mrx0e.github.io/10s-hero-rush/)
[![Single File](https://img.shields.io/badge/SIZE-109.83_KB_Single_HTML5-ffd24c?style=for-the-badge&labelColor=121216)](#-technical-highlights--技术亮点)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-66e8ff?style=for-the-badge&labelColor=121216)](./LICENSE)

</div>

---

## 🎮 Play Now · 在线直玩

- **itch.io (Slapjam #4 Official Entry)**: https://mrx0e.itch.io/10s-hero-rush
- **GitHub Pages (Instant Browser Play)**: https://mrx0e.github.io/10s-hero-rush/

> **Guild Iron Rule / 勇者公会铁律**:  
> *"If we can't slay this slime in **10.00 seconds**, we rage-quit!"*  
> 急躁的速通勇者们冲进你的小地牢——只要撑过 **10.00 秒**，所有勇者就会原地破防丢剑退游！

---

## ✨ Game Features · 核心玩法

### 1. 10 Hand-Crafted 3-Star Tactical Stages · 10 关三星解谜
- **Pre-Start Planning (`READY` Pause)**: Every stage freezes at `10.00` until your first touch/key input so you can read the room layout, props, and 3 star goals before executing.
- **Friendly-Fire Dungeon Chaos**: Bait **Knights** (wall-bonking bull charge), **Mages** (delayed rune blast), **Rangers** (returning boomerangs), and **Paladins** (shockwave slam) into smashing **Wood Crates**, chaining **Bomb Barrels**, and stunning their own teammates (**`TEAM HIT!`**).
- **Zero-Frustration Progression**: Surviving `10.00s` always clears the stage and unlocks the next; chase optional goals (`NO DAMAGE`, `WALL STUN`, `BREAK BOX`, `EAT JELLY`, `TEAM HIT`, `GRAZE`, `IN RING`, `BOOM BARREL`) for `30/30` Stars.

### 2. Dual Extra Modes · 双重爽感额外模式
- **`EX-1: REVENGE 10S!`** *(Unlocks after clearing Stage 10)*: Swallow the Royal Gem and inflate into an invincible **Giant Boss Slime**! Sweep across the vault with zero-latency 1:1 drag to bowl panicked fleeing heroes for escalating combo KOs (15+ KO earns a Star, first clear unlocks **CHOCO**).
- **`EX-2: OVERTIME LOOP`** *(Unlocks after EX-1 or 18 Stars)*: Endless `10.00s` mutator waves (`ICE FLOOR`, `JELLY SHOWER`, `TWIN MAGES`, `BOMB PARTY`, `SPEED UP`) — every **4th loop** triggers **`FEVER REVENGE 10S!`** Giant Boss rampage + `+1 HP` heal.

### 3. Slime Closet · 8 色布丁衣橱 & 4 顶拟态技能帽
Mix and match **any** unlocked Jelly Palette with **any** unlocked Skill Hat (with live animated Hat Demo theater & squishy `CHU!` preview):

| Category | Unlockables |
| :--- | :--- |
| **8 Jelly Colors** | `MINT` (Free), `BERRY` (3★), `SODA` (6★), `MANGO` (10★), `TARO` (15★), `PEACH` (20★), `CHOCO` (Clear EX-1), `PRISM` (30/30★ Rainbow) |
| **4 Skill Hats (`1.8s` CD)** | `JELLY DASH` (Free · i-frame graze burst), `IRON POT` (6★ · `CLANG!` parry & shockwave stun), `GHOST CLIP` (15★ · lure decoy + poof stun), `MAGNET CAP` (20★ · pinball ricochet + star jelly pull) |
| **Mastery Reward** | Toggleable **`GOLD CROWN`** at `30/30` Stars |

---

## 🛠️ Technical Highlights · 技术亮点

Everything lives inside **one self-contained `index.html` (`112,466 B` / `109.83 KB`, zero external assets/CDNs/fonts/audio files)**:

- **Integer-Locked `180×320` Portrait Pixel Canvas**: Lossless CSS `image-rendering: pixelated` scaling, custom `55`-char `5×7` uppercase bitmap font, and integer-aligned screen shake.
- **6-Layer Cozy Procedural Pixel Dioramas**: Five distinct biome backdrops (`AUTUMN SPRING`, `OAK TAVERN`, `DUSK COURTYARD`, `MAGMA FORGE`, `LOTUS SANCTUM`) plus `GOLDEN VAULT`, baked into merged scanline rects at runtime with live ripples, drifting maple leaves, torch flicker, and embers.
- **4-Track × 64-Step WebAudio Singing Chiptune Engine**: Independent hardware-clock lookahead scheduler synthesizing 4 full 8-bar songs (Menu `132 BPM`, Stages 1–5 `138 BPM`, Stages 6–10 & EX-2 `142 BPM`, EX-1 & Fever `154 BPM`) with sustained lead + `5.6 Hz` vibrato, triangle arpeggios, octave polka bass, chip drums, soft `READY` backing, and smooth `<3s` `+2` semitone (`C → D`) rush modulation.
- **Mobile-First Zero-Lag Input & Offline Persistence**: `setPointerCapture` cross-letterbox 1:1 relative drag + hold-to-chase, swept Giant Boss collision, `400ms` result screen anti-skip lock, `26×26` priority mute zone, and incognito-safe `safeStorage` persistence.

---

## 🕹️ Controls · 操作说明

| Action · 操作 | Touch / Mouse · 触屏 / 鼠标 | Keyboard · 键盘 |
| :--- | :--- | :--- |
| **Move · 移动** | Drag anywhere in arena (1:1 relative) or hold far to chase | `WASD` or `Arrow Keys` (`↑ ↓ ← →`) |
| **Hat Skill · 技能帽** | Quick Tap or bottom-right `[HAT SKILL]` button | `Space` / `Shift` |
| **Instant Retry · 秒重开** | `[RETRY]` button | `R` |
| **Mute Audio · 静音切换** | Top-right `26×26` speaker icon | `M` |
| **Back / Map · 返回地图** | `[MAP]` / `[< HOME]` button | `Esc` |

---

## 📦 Run Locally · 本地运行

No build step or server required — just open [`index.html`](./index.html) directly in any modern browser, or serve locally:

```bash
python -m http.server 8000
# then open http://localhost:8000/
```

---

## 📄 License

Released under the [MIT License](./LICENSE) © 2026 [MRX0E](https://github.com/MRX0E).
