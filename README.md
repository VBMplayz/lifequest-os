# LifeQuest OS

A self-contained, real-life gamification framework that turns everyday goals into an RPG adventure—with built-in tips for **Exercises**, **Academics**, **Jobs & Career**, and **College Details**.

## Features

- **Command Center**: Hero HUD (Level, XP bar, 25 Hero Ranks, Gold, Streak), dynamic 4-pillar SVG radar chart (`STR` Exercise, `INT` Academics, `CAR` Jobs, `WIS` College), rotating **Daily Strategist Tip**, and active **Boss Battle** card.
- **25-Level Boss Campaign (`Levels` tab)**: Battle across **5 Realms × 5 Bosses** — from *Lv.1 The Procrastination Hydra* all the way to *Lv.25 The Architect of Chaos*, with **1.5× critical weakness damage**, unlockable stage progression, replayable defeated bosses, and escalating XP/Gold chests.
- **Quest Board**: Create, search, filter, and complete quests across 4 difficulty tiers (`Common`, `Rare`, `Epic`, `Boss`) with floating `+XP / +Gold` toasts, optional sound effects, and confetti celebrations.
- **Tips Vault (28 Curated Tips)**: Searchable, bookmarkable tips across Exercises, Academics, Jobs & Career, and College Details with one-click **+ Turn into Quest**.
- **Spark & Free Advice (`🔥 Spark` tab)**: Daily Wake-Up Call quotes, an instant **I Choose Work (+20 XP)** anti-distraction pledge, **Stop Wasting Time → Do This Instead** swap cards, and a **16-card Real-Talk Advice Wall** (Discipline, Anti-Waste, Mindset, Focus) with save, copy, and one-click quest conversion.
- **College Hub**: Track target/current college, major, semester, target GPA, degree credits progress, campus notes, and deadlines (`+40 XP` / `+25 Gold` per completed deadline).
- **Focus Arena**: Built-in deep work timer (`15m`, `25m`, `45m`, `5m Rest`) that awards XP, Gold, and pillar stats.
- **Rewards Tavern & Achievements**: Redeem Gold for custom real-life rewards or a **2× XP Elixir**, and unlock 8 progression badges.
- **Persistence & Portability**: Auto-saves to `localStorage` with JSON backup export/import.
- **Google / Gmail Cloud Sync (Firebase)**: Sign in with Google/Gmail from the **Profile** tab for real-time Firestore cross-device sync across phone, laptop, and tablet.

## Quick Start

Open `index.html` in any modern web browser—no build step or server required.

## Enable Google / Gmail Cross-Device Sync (Free Firebase Setup)

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a free project.
2. Enable **Authentication → Sign-in method → Google**.
   - Under **Authentication → Settings → Authorized domains**, add `vbmplayz.github.io` (or your custom domain).
3. Create a **Cloud Firestore** database (Production mode) and set these Security Rules so each user can only read/write their own save:

   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

4. Register a **Web App** in **Project Settings → Your apps** and copy the `firebaseConfig` object.
5. Either:
   - Paste it into **firebase-config.js** (`window.LIFEQUEST_FIREBASE_CONFIG = { ... }`) and push to GitHub so **all visitors** get one-click Google sync automatically, **or**
   - Paste it right inside the app under **Profile → ⚙️ Firebase Setup** for your browser.
