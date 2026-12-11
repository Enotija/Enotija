# Timati Kasko

## About me

Hi, I'm Tim: 21, from Belarus, living and studying in Poland since 2022. I'm in the final year of a programming technical school in Nisko (Technik programista). Most of what I build are tools I use every day: I control my laptop from my phone through my own Telegram bot, and my Linux desktop runs on a shell I wrote myself. I like games, Linux and finding out how things work under the hood.

I'm looking for a summer internship in 2027 or a junior developer / QA role from July 2027. No work permit needed from July 2027; on-site, hybrid or remote, anywhere in Poland.

## My projects

- [Laptop remote control](#laptop-remote-control): Telegram bot + PWA, Python, 254 automated tests
- [Enot Shell](#enot-shell-my-linux-desktop-shell): my own Linux desktop shell, QML

Project source code is private for now. Below are descriptions and real screenshots; a live demo is available on request.

## Skills

From strongest to weakest:

1. **Python**: backend of the laptop remote, HTTP API, `unittest` (254 tests)
2. **JavaScript, HTML/CSS**: PWA front-end
3. **Linux (Arch), QML / Quickshell, niri**: my daily desktop shell
4. **Testing**: test cases, Playwright (UI), Postman (API), unit tests, bug reports
5. **C#/.NET, MAUI**: school projects, INF.04 exam in January 2027
6. **PHP, SQL/MySQL**: passed the INF.03 exam (2026)
7. **Tools**: Git/GitHub, VS Code, Claude Code, XAMPP, Miro

---

## Laptop remote control

A Telegram bot and a web app (PWA) that let me control my Linux laptop from the phone.

| Controls | Windows on two screens |
|---|---|
| ![Player and system controls](img/pilot-controls.png) | ![Window list across two screens](img/pilot-windows.png) |

- Live screen with tap-to-click through a Wayland virtual pointer.
- Window list across screens; move a window to another screen with one tap.
- Player, volume, screenshot, note and lock buttons.
- Sending and downloading files, laptop mail.
- Security: only allow-listed actions, token-protected access, shell commands run only after confirmation.
- 254 automated tests (Python `unittest`).

`Python (standard library, HTTP API)` · `JavaScript` · `PWA` · `Telegram Bot API`

## Enot Shell: my Linux desktop shell

A desktop shell I use every day, built on niri (tiling Wayland compositor) and Quickshell (QML). One switch moves the whole system between a light and a dark theme at sunset: the shell, GTK and Qt apps, the terminal and the browser. The wallpaper is a living dot field with rain and snow. It has a command palette, control center, lock screen, keyboard cheat sheet, work modes and quiet UI sounds. One design-token file drives all colours, fonts and motion.

| Desk, day | Desk, night |
|---|---|
| ![Desk, day](img/shell-desk-day.png) | ![Desk, night](img/shell-desk-night.png) |

`QML` · `Quickshell` · `niri` · `fish` · `Arch Linux`

---

## Experience

- **Gurtam (Wialon), Vilnius, 06.2024: QA intern.** Wrote 3 Playwright end-to-end scenarios in TypeScript (SSO login, navigation and a ~30-step smoke test of the admin panel) and ran them in 5 browser configurations (Chrome, Firefox, Safari, mobile) with HTML reports and traces. API tests in Postman, user journeys and mock-ups in Miro.
- **NagaAI, 07.2025 – 01.2026: product testing (remote, part-time).** Tested the product, including the mobile chat, and reported bugs and UX issues to the team.

## How I work

I use AI coding tools (Claude Code) as part of my workflow. I write the task and the acceptance checks, run the tests and review the result before anything ships. Agents run in a sandbox (bubblewrap) that can only write to the project folder.

## Languages

Russian (native) · Polish (B2) · English (B2)
