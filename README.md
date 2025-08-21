# GhostNotes 🕯️👻

*A Phasmophobia Helper Tool built by Frank Kroto & ChatGPT

This is a **complete web companion** for *Phasmophobia*, designed to replicate and extend the in-game journal. It helps you identify ghosts, track maps, cursed items, sanity thresholds, and manage special modes — all in one spooky, customizable, user-friendly app.

Live Site (once GitHub Pages enabled):
➡️ `https://github.com/GitPenguin33/GhostNotesPhasmophobia`

Table of Contents
* What GhostNotes is
* Features (every page, tab, option, and hidden mechanic)
* How evidence cross-checking works
* Map + cursed item coverage
* Ghost behaviors (smudge timers, sanity thresholds, etc.)
* Modes (Blood Moon, Custom, No Evidence, etc.)
* Settings and deep customization
* Copy/export data features
* * How to update/extend the app
* Accessibility and performance tweaks

---

## 🎯 Core Features

### 🕵️ Evidence Journal & Ghost Cross-Check

* Full list of **all ghosts** (current as of latest Phas update).
* Select **multiple evidences** (e.g., Ghost Orbs + Spirit Box + UV) and instantly narrow down which ghost(s) are possible.
* Includes **ghost strengths, weaknesses, traits, and unique behaviors**.
* Ghost cards are **collapsible** and expand to show:

  * Smudge stick effect duration (standard + if ghost has special rules).
  * Sanity hunt thresholds (when each ghost type starts hunting).
  * Line-of-sight hunting behaviors (speed-up rules, chase logic).
  * Special mechanics (e.g., **The Mimic** mimics other ghosts & always has Ghost Orbs).

---

### 🗺️ Maps & Cursed Objects

* **Every map** included (Asylum/Sunny Meadows, Prison, Tanglewood, etc.).
* **Detailed cursed possession info**:

  * Type (Monkey Paw, Tarot Cards, etc.)
  * Exact **room + floor location**
  * Special notes (e.g., Monkey Paw also changes **weather**).
* Fuse box locations for each map.

---

### ⏱️ Timers & Hunt Tracking

* Top-right corner journal timers:

  * **Smudge stick timer** (global + per ghost rules).
  * **Hunt cooldowns**.
  * **Grace period indicators**.
* Labels for clarity so you know exactly what’s counting down.

---

### ⚰️ Game Modes

* **Modes Tab** explains & tracks:

  * **No Evidence Mode** (adjusts logic for impossible evidence).
  * **Blood Moon** (special custom tools, unique difficulty).
  * **Custom Modes** (you can record the multipliers/settings).

---

### 🔮 Equipment Tracker

* Separate page for equipment with descriptions of how they interact with ghosts.
* Guidance on **test methods**:

  * Spirit Box checks.
  * Thermometer vs freezing tests.
  * Smudge stick behavior tests.
  * DOTS placement / line of sight tips.
  * Paranormal sound & EMF tests.

---

### 🧿 Cursed Item Details

* Includes all 7 cursed items: Monkey Paw, Tarot Cards, Haunted Mirror, Music Box, Summoning Circle, Ouija Board, Voodoo Doll.
* Each item lists:

  * Exact spawn spots (with room names & floors).
  * Unique mechanics (e.g., Tarot death chance, Monkey Paw wishes/weather).
  * Strategic uses & risks.

---

### ⚙️ Settings & Customization

* **Deep customization** (20+ settings):

  * Font choice (spooky fonts selectable).
  * Color themes.
  * Compact vs expanded UI.
  * Auto-clear evidence toggle.
  * Timer format (mm\:ss or seconds only).
  * Data persistence (remember last ghost/map you worked on).

---

### 📦 Data, Saving, & Export

Your progress in GhostNotes for Phasmophobia can be saved and shared so you never lose track of your investigation. Here’s how it works:

🔹 Saving Progress

The app automatically remembers your selections while you’re using it:

Evidence you’ve chosen in the Journal.

Ghost notes and traits you’ve expanded or collapsed.

Active timers and countdowns (e.g., smudge stick timers).

Map and cursed item notes.

This means you can freely switch between tabs (Journal, Maps, Cursed Items, Equipment, Modes, etc.) without losing your place.

If you reload the page, the app will restore your last state (depending on your browser’s local storage).

🔹 Copying / Exporting Data

Use the Copy Data button to export your entire session:

Current ghost notes.

Evidence selections and narrowed-down ghost list.

Any map or cursed item notes you’ve added.

Timer states for hunts, smudge sticks, sanity thresholds, etc.

The data is copied to your clipboard in a clean, shareable format.

Perfect for dropping into Discord, text chat, or sending to teammates in co-op games.

🔹 Importing / Restoring Data (Optional)

You can paste copied data back into the app to restore a session.

This is handy if you switch devices or want to continue a game later without re-entering information.

🔹 Tips for Best Use

Save/export regularly in long sessions — if your browser crashes, you’ll still have a backup.

Share exports before hunts so your team is all on the same page with evidence and cursed item locations.

Combine exported notes with screenshots of the in-game journal for even clearer team coordination.

---

### 🧩 Micro-UX / Accessibility

* All tabs are collapsible.
* Keyboard navigation supported.
* High-contrast mode for readability.
* Performance optimized: minimal lag on mobile/low-spec laptops.

---

## 🔧 Updating & Maintenance

* All info is stored in `index.html` (single-page app).
* To update ghost traits, maps, or cursed items:

  1. Edit the JSON-like sections at the top of the file.
  2. Commit changes to GitHub.
  3. GitHub Pages redeploys automatically.

---

## 🚀 How to Run Locally

1. Download `index.html` (or clone repo).
2. Double-click to open in browser.
3. Works offline.

---

## 📜 Credits

* Data collected from Phasmophobia wiki, patch notes, and in-game testing. (As well as ChatGPT)
* Built and maintained by **Frank Kroto (FK)**. **(and ChatGPT)

---
