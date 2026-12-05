# Timati Kasko: junior developer / tester

Final-year Technik programista student in Poland (C#/.NET, web, testing). I have passed the INF.03 vocational exam (web, PHP, MySQL) and take INF.04 (C#/.NET, MAUI, testing) in January 2027. QA internship at Gurtam (Wialon).
Looking for a summer internship in 2027 or a junior role from July 2027. No work permit required from July 2027; willing to relocate within Poland.

Project source code is private for now. Below are descriptions and real screenshots; a live demo is available on request.

---

## Laptop remote control

A Telegram bot and a web app (PWA) that let me control my Linux laptop from the phone.

| Controls | Windows on two screens |
|---|---|
| ![Player and system controls](img/pilot-controls.png) | ![Window list across two screens](img/pilot-windows.png) |

- Live screen with tap-to-click through a Wayland virtual pointer.
- Window list across screens; move a window to another screen with one tap.
- Player, volume, screenshot, note and lock buttons.
- Security: only allow-listed actions, token-protected access, shell commands run only after confirmation.
- 254 automated tests (Python `unittest`).

`Python (standard library, HTTP API)` · `JavaScript` · `PWA` · `Telegram Bot API`

---

## Enot Shell: my Linux desktop shell

A desktop shell I use every day, built on niri (tiling Wayland compositor) and Quickshell (QML).
One switch moves the whole system between a light and a dark theme at sunset: the shell, GTK and Qt apps, the terminal and the browser. The wallpaper is a living dot field with rain and snow.
It has a command palette, control center, lock screen, keyboard cheat sheet and quiet UI sounds. One design-token file drives all colours, fonts and motion.

| Desk, day | Desk, night |
|---|---|
| ![Desk, day](img/shell-desk-day.png) | ![Desk, night](img/shell-desk-night.png) |

| Command palette | Control center |
|---|---|
| ![Palette](img/shell-palette.png) | ![Control center](img/shell-control-center.png) |

![Keyboard cheat sheet](img/shell-keys.png)

The raccoon and the holiday decorations are drawn from dots on the wallpaper grid. Hover over the raccoon and it purrs.

![Raccoon idle and purring](img/shell-raccoon.png)

`QML` · `Quickshell` · `niri` · `fish` · `Arch Linux`

---

## White Room (work in progress)

A 3D sandbox in the browser: text commands build a scene through a small set of engine tools.
- Every change goes through one validated command (zod), which gives undo/redo and autosave.
- Building blueprints: walls with openings, rooms, storeys, stairs, roofs.
- Structural load simulation (Rapier) and NPCs with A* pathfinding.

`three.js` · `Rapier` · `Vite` · `JavaScript`

---

## QA experience

Internship at Gurtam (Wialon), Vilnius, 06.2024: test cases, Playwright UI tests, Postman API tests, user journeys and wireframes in Miro.
At NagaAI (07.2025 – 01.2026) I tested the product and reported UX issues to the team.

## How I work

I use AI coding tools (Claude Code) as part of my workflow. I write the task and the acceptance checks, run the tests and review the result before anything ships. Agents run in a sandbox (bubblewrap) that can only write to the project folder.

---

### Skills
**Programming:** C#/.NET (MAUI, console, desktop) · JavaScript · HTML/CSS · PHP · SQL/MySQL · Python
**Testing:** Manual testing and test cases · Playwright (UI) · Postman (API) · Unit testing
**Tools:** Git/GitHub · VS Code · Linux (Arch) · Claude Code · XAMPP · Miro

### Languages
Russian (native) · Polish (B2) · English (B2)
