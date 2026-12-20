# 🚁 Pandemic Drone Delivery — Greedy Algorithm Game

An interactive single-page game where you load a rescue drone (max **10 kg**) with pandemic supplies of different weights and INR values, aiming to deliver the **maximum value** — and a 90-second timer plus a *greedy hint* button show you the greedy strategy in action.

- **No dependencies** — one self-contained `index.html` (QR code generator is inlined, works offline).
- **Mobile & desktop responsive** — tap *Mobile* to play, tap *Laptop/Desktop* to get a QR code that opens the mission on your phone.
- Animated parallax city scene: scrolling skyline, twinkling stars, pulsing hospital, scrolling road, and a quadcopter that drops its cargo at the hospital on launch.

## Play

Open `index.html` in any browser. Or host it and share the link.

## Host on GitHub Pages (anyone can access via link)

1. Create a new repository on GitHub, e.g. **`pandemic-drone-game`** (public).
2. In that repo, add `index.html` (this folder's file) — either:
   - web UI: *Add file → Upload files → drag `index.html`*, commit to `main`; or
   - CLI:
     ```bash
     git clone https://github.com/sarlayash/pandemic-drone-game.git
     cd pandemic-drone-game
     # copy index.html here
     git add index.html
     git commit -m "Add pandemic drone game"
     git push
     ```
3. In the repo: **Settings → Pages** → *Build and deployment* → Source: **GitHub Actions** (or **Deploy from branch** → `main` / root) → Save.
4. Wait a minute, then open:
   ```
   https://sarlayash.github.io/pandemic-drone-game/
   ```
   Share that link — anyone can play.

> The QR code in the "Laptop / Desktop" screen automatically points to the page's own URL when hosted, so scanning it on a phone opens the live game.
> The local-file fallback in the source is currently set to `https://sarlayash.github.io/pandemic-drone-game/` — if you pick a different repo name, update the `liveURL` line near `siteURL()` in the script.

## Game rules

| Supply | Weight | Price |
|---|---|---|
| 💊 Critical Medicines | 1.0 kg | ₹3,000 |
| 🩸 Blood Plasma | 1.2 kg | ₹2,500 |
| 💉 Vaccine Vials | 1.5 kg | ₹2,400 |
| 🫁 Oxygen Cylinders | 2.0 kg | ₹1,200 |
| ⛑️ First-Aid Kits | 0.8 kg | ₹900 |
| 🍚 Food Rations | 2.5 kg | ₹800 |

Pick quantities (per-item maxes apply) so total weight ≤ 10 kg, maximizing total ₹. After launch, your load is compared against the **greedy** solution (highest ₹/kg first) and the **true optimal** (bounded knapsack DP).
Trigger Pages build
