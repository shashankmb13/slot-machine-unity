# slot-machine-unity


# 🎰 Slot Machine Game — Unity Assignment

**Developer:** Shashank  
**Engine:** Unity 2022.3 LTS  
**Assignment:** Underpin Services — Unity Developer Intern

---

## 🎮 Game Overview

A classic 3-reel slot machine game built in Unity with smooth animations, weighted RNG, win detection, and bonus WILD symbols. The player starts with 1000 coins and can adjust their bet before each spin.

### Symbols & Payouts

| Symbol | ID | Payout (×bet) | Rarity |
|--------|----|--------------|--------|
| 🎰 Seven (7) | 0 | ×10 | Rare |
| 🍒 Cherry | 1 | ×3 | Common |
| 🔔 Bell | 2 | ×5 | Uncommon |
| BAR | 3 | ×7 | Uncommon |
| ⭐ WILD | 4 | Matches any | Occasional |

**Win Condition:** All 3 reels show the same symbol (WILD matches anything).

---

## 🚀 How to Run the WebGL Build

1. Clone this repository
2. Open the `/Build/WebGL/` folder
3. Serve it via a local web server (required by WebGL):
   ```bash
   cd Build/WebGL
   python -m http.server 8000
   ```
4. Visit `http://localhost:8000` in your browser
5. Or use the **Live Server** extension in VS Code

> ⚠️ WebGL builds cannot be opened directly as `index.html` due to browser security — you must use a local server.

---

## ✨ Bonus Features

- **WILD Symbol** — Acts as a joker, matching any other symbol
- **Bounce Animation** — Each reel has a satisfying bounce when it stops
- **Weighted RNG** — Symbol probabilities are tuned for fun gameplay (not just random)
- **Win Popup** — Animated popup shows win amount with particle confetti
- **Win Highlight** — Winning symbols pulse yellow to draw attention
- **Staggered Reel Stop** — Reels stop one by one (left→middle→right) for suspense

---

## 🧠 Thought Process & Approach

### Architecture
I used a component-based approach following Unity best practices:
- **GameManager** — Singleton, owns game state and spin logic
- **ReelController** — One per reel, owns its own animation coroutine
- **UIController** — Owns all UI animations (fade, shake, scale)
- **AudioManager** — Singleton for all sound playback
- **SymbolData** — ScriptableObject for symbol configuration (data-driven)

### Reel Animation
Instead of using Unity's Animator, I wrote a custom coroutine-based scroll animation. This gives fine-grained control over:
- Spin speed (pixels/second)
- Deceleration curve (ease-out cubic)
- Bounce on stop
- Precise symbol snapping

### RNG Design
The RNG uses a **weighted probability table** rather than a flat random. This ensures the jackpot (Seven) is rare while common symbols (Cherry) appear often — making the game feel balanced and fun. The weights sum to 100 for easy percentage reasoning.

### OOP Principles Used
- **Encapsulation** — Each script only exposes what other scripts need
- **Single Responsibility** — GameManager handles logic; UIController handles visuals
- **ScriptableObjects** — Symbol data lives outside code for easy tuning

---

## 📁 Project Structure

```
Assets/
├── Scripts/
│   ├── GameManager.cs          ← Core game logic
│   ├── ReelController.cs       ← Reel spin animation
│   ├── UIController.cs         ← All UI animations
│   ├── AudioManager.cs         ← Sound management
│   ├── SymbolData.cs           ← ScriptableObject for symbols
│   └── WinLineHighlighter.cs   ← Win flash effect
├── Sprites/                    ← Imported PNG assets
├── Prefabs/
│   ├── Reel.prefab
│   ├── SymbolCell.prefab
│   └── WinPopup.prefab
├── Animations/                 ← Any Animator-based clips
├── UI/                         ← UI layout scenes/prefabs
└── Sounds/                     ← Audio clips (.wav/.ogg)
```

---

## 🛠️ Setup Instructions (for Unity Editor)

1. Open Unity Hub → Add → select this folder
2. Open `Assets/Scenes/MainScene.unity`
3. Press Play ▶️
4. No additional packages required (uses built-in UI + TextMeshPro)

---

*Built with ❤️ by Shashank for the Underpin Services internship assessment.*
