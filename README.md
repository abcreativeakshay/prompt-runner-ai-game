# PROMPT RUNNER — The AI Dungeon That Writes Itself

A browser game built for the **Ultimate AI Game Hackathon** (Starfield Labs).
Your words are weapons: type prompt spells, and an in-browser AI Director
generates every enemy, wave and story line — then adapts to how you play.

## How to play
- **Move:** WASD / arrow keys, or drag on the arena (touch friendly)
- **Cast:** type a prompt and press Enter — `fire dragon`, `ice storm`,
  `heal me`, `lightning shield`, `shadow curse`, `meteor earth`, `tsunami wave`
  — or tap a spell chip
- **Creativity wins:** longer, varied prompts hit harder. Repeating the same
  school of magic makes enemies resist it, so keep inventing new prompts
- **Survive waves:** clear a wave to heal and score; the AI Director gets
  more aggressive the better you play

## Run it
No build step, no dependencies, works offline.
- Open `index.html` in any modern browser, or
- Serve the folder: `python3 -m http.server` then visit `http://localhost:8000`
- Host free on GitHub Pages (Settings → Pages → deploy from branch) for the
  judges' playable demo link

## AI tools / models used (honest disclosure)
- **Muse (Meta AI)** — code and game-design assistance: game architecture,
  spell-scoring system, adaptive-difficulty logic, UI and this README were
  drafted with Muse and reviewed/tested before submission
- **In-browser procedural AI (original code, no external API):**
  - Grammar-based generator for enemy names, traits and story narration
  - Semantic keyword scoring that turns free-text prompts into spells
    (school detection, creativity bonus, repetition resistance — the
    dungeon "learns" your habits)
  - Adaptive difficulty Director that tracks recent player performance
    (kills, casts, damage taken) and scales wave size, enemy HP/speed/damage
- **Web Speech API** — free built-in voice narration (toggle in game)
- **ElevenLabs** — not used yet; `speak()` in `index.html` has a marked
  hook ready to swap in ElevenLabs TTS if a Creator code is granted

No paid APIs, no tracking, no server. Everything runs client-side.

## Files
- `index.html` — the whole game (HTML + CSS + JS, single file)
