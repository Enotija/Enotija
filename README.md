# Hi, I'm Timati 👋

Final-year **Technik programista** student in Poland (C#/.NET, web), looking for my first junior / trainee role in IT.
I build things with **AI coding agents**: I break a goal into tasks, write the spec and acceptance checks, then test and review the result.

This page is a showcase. Source code of the projects is private — **a live demo is available on request**.

---

## 🧱 White Room — *work in progress*

A 3D sandbox in the browser: you start in an empty white room, type what you want, and an AI (Claude) builds it.
The AI does not write game code and does not place blocks one by one — it calls a small set of engine tools.

![A palace built from one request](img/white-room-palace.jpg)

| A lighthouse from one sentence | Custom characters guarding a glass house |
|---|---|
| ![Lighthouse](img/white-room-lighthouse.jpg) | ![Custom NPCs](img/white-room-npc.jpg) |

**What already works**
- **World as data** — every change goes through one validated command (zod schema), which gives undo/redo and autosave.
- **Blueprints** — walls with door and window openings, rooms, storeys, stairs and several roof types.
- **Load physics** (Rapier) — parts carry what rests on them; a glass wall under a stone roof breaks.
- **People** — guards, villagers and soldiers with a behaviour state machine and A* pathfinding.
- **A tiny safe scripting language** for models and item mechanics — parsed and run by the engine with step limits, never `eval`.

`three.js` · `Rapier` · `Vite` · LLM tools (Claude, DeepSeek) · automated tests

---

## 🦝 Enot Shell — my own Linux desktop

A desktop environment I use every day, built on **niri** (tiling Wayland compositor) and **Quickshell (QML)**:
day/night theme that follows sunset, command palette, control center, lock screen, keyboard cheat sheet and quiet UI sounds.
One design-token file drives all colours, fonts and motion.

| Command palette (day) | Control center (night) |
|---|---|
| ![Palette](img/shell-palette.png) | ![Control center](img/shell-control-center.png) |

![Keyboard cheat sheet](img/shell-keys.png)

`QML` · `Quickshell` · `niri` · `Arch Linux` · shell scripting

---

## 🤖 How I work with AI agents

A small "factory" for AI-assisted development that I run on my own laptop:
- every task is a **card**: goal, constraints and an automatic **acceptance check**;
- agents run inside a **sandbox** (bubblewrap) that can only write to the project folder;
- a **second model reviews** the result before it reaches me;
- a **Telegram bot** works as a remote control (status, notes, results).

The point is not "AI wrote it" — it's being able to specify, verify and ship.

---

### Skills
C#/.NET (MAUI) · JavaScript · HTML/CSS · PHP · SQL/MySQL · Playwright · Postman · Git · Linux · working with AI coding agents

### Languages
Russian (native) · Polish (B2) · English (B2)
