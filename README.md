# Timati: junior developer, AI agents & developer tooling

Final-year Technik programista student in Poland (C#/.NET, web), looking for a junior / trainee role in AI agents and developer tooling.
Internship in summer 2027, full-time from July 2027.
I build things with AI coding agents: I break a goal into tasks, write the spec and acceptance checks, then test and review the result.

This page is a showcase. Project source code is private; a live demo is available on request.

---

## White Room (work in progress)

A 3D sandbox in the browser: you start in an empty white room, type what you want, and an AI (Claude) builds it.
The AI does not write game code and does not place blocks one by one: it calls a small set of engine tools.

![A palace with a golden dome and a line of guards](img/white-room-palace.jpg)

| Guards in front of the palace | A lighthouse from one sentence | Custom characters guarding a glass house |
|---|---|---|
| ![Guards](img/white-room-guards.jpg) | ![Lighthouse](img/white-room-lighthouse.jpg) | ![Custom NPCs](img/white-room-npc.jpg) |

What already works:
- World as data: every change goes through one validated command (zod schema), which gives undo/redo and autosave.
- Blueprints: walls with door and window openings, rooms, storeys, stairs and several roof types.
- Load physics (Rapier): parts carry what rests on them; a glass wall under a stone roof breaks.
- People: guards, villagers and soldiers with a behaviour state machine and A* pathfinding.
- A tiny safe scripting language for models and item mechanics: parsed and run by the engine with step limits, never `eval`.

`three.js` · `Rapier` · `Vite` · LLM tools (Claude, DeepSeek) · automated tests

---

## Enot Shell: my Linux desktop shell

A desktop shell I use every day, built on niri (tiling Wayland compositor) and Quickshell (QML).
The theme switches between day and night at sunset; the wallpaper is a living dot field with rain and snow.
On an empty desk there is a clock with the weather, a raccoon made of dots that purrs when you hover over it, and small holiday decorations made of dots.
It also has a command palette, control center, lock screen, keyboard cheat sheet and quiet UI sounds.
One design-token file drives all colours, fonts and motion.

| Empty desk (day) | Empty desk (night) |
|---|---|
| ![Desk, day](img/shell-desk-day.png) | ![Desk, night](img/shell-desk-night.png) |

| Command palette | Control center |
|---|---|
| ![Palette](img/shell-palette.png) | ![Control center](img/shell-control-center.png) |

![Keyboard cheat sheet](img/shell-keys.png)

Holidays are drawn from dots on the wallpaper grid, like the raccoon: a tree with blinking baubles (and the new year on top), a gift, a birthday cake, a heart, an Easter egg, bunting, a pumpkin and a ribbon. Dates come from a small JSON file; Easter is calculated.

![Holiday decorations made of dots](img/shell-holiday.png)

The raccoon is made of dots too. Hover the cursor over it and it purrs: eyes turn into arcs, ears go down, a quiet sound plays.

![Raccoon idle and purring](img/shell-raccoon.png)

`QML` · `Quickshell` · `niri` · `Arch Linux` · shell scripting

---

## How I work with AI agents

A small "factory" for AI-assisted development that I run on my own laptop:
- every task is a card: goal, constraints and an automatic acceptance check;
- agents run inside a sandbox (bubblewrap) that can only write to the project folder;
- a second model reviews the result before it reaches me;
- a Telegram bot works as a remote control (status, notes, results).

I care less about who wrote the code than about being able to specify it, verify it and ship it.

---

### Skills
C#/.NET (MAUI, school level) · JavaScript · HTML/CSS · PHP · SQL/MySQL · Playwright · Postman · Git · Linux · working with AI coding agents

### Languages
Russian (native) · Polish (B2) · English (B2)
