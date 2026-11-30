# Orbit

**A space-themed progress tracker and weekly planner. Your projects are planets, sub-projects are moons, tasks are glowing stars — with a due-date timeline on top and a weekly planner that stays in sync.**

Two plain HTML files. No install, no server, no account. Your data stays in your browser.

**Live demo:** https://elenamteissier.github.io/orbit/ · **Weekly planner:** https://elenamteissier.github.io/orbit/weekly-planner.html

![Home view](assets/home.png)

## Try it

Open `index.html` in your browser — that's it. Keep `index.html` and `weekly-planner.html` in the same folder so the **Week ↗** button works. On first launch you get a short welcome and a small example to play with (or start fresh).

Want it online? Enable **GitHub Pages** (Settings → Pages → *Deploy from a branch* → `main` / root) and it is served at `https://<your-username>.github.io/<repo-name>/`.

## What you can do

| | |
|---|---|
| **Planets = projects** | Name them, pick a colour, set progress — the liquid level shows how far along you are. |
| **Closer = more done** | The further along a project is, the closer it orbits the sun. |
| **Fly in** | Click a planet to open its own page and add sub-projects (they orbit as moons). Click the sun or press `Esc` to fly back. |
| **Drag to edit** | Drag a planet onto the black hole to open its edit panel: notes, link, to-dos, progress, colour. |
| **Drag to nest** | Drag a planet onto another planet to make it a sub-project. |
| **Tasks as stars** | **★ Make task** turns a bubble into a small glowing star. Hover to read it. |
| **To-dos + due dates** | Every bubble has a to-do list. Items show as stars in the orbit and on the timeline. |
| **Timeline** | Always visible at the top, scoped to the page you're on. Zoom with **Week / Month / 3 mo / All**. |
| **Merge** | **⛓ Merge** links a bubble to another one, so the same thing can live in two places. |
| **Times = events** | Give a to-do a time and it becomes an event, shown with its time on the timeline. |
| **Obsidian links** | A bubble's link can point to a note: type `[[My note]]` (Orbit asks for your vault name once). |
| **Palettes** | 16 colour palettes, shared with the weekly planner. |
| **Smart progress** | A bubble's percentage is the share of its to-dos that are done (counting its sub-bubbles too). Or switch to **sub-bubbles** or **by hand**, then drag the ring or type a number. |
| **✦ Constellation** | A mind map for every bubble: its to-dos are stars you can drag anywhere and connect with lines, plus free notes. It stays still, so it's a calm overview (see below). |
| **Light or dark** | **☀ Light / ☾ Dark** switches the theme on both pages and remembers your choice. |
| **Week ↗** | Opens the weekly planner (see below). |
| **Home is yours** | Double-click the sun to rename it — use it for projects, hobbies, gifts, birthdays, anything. |

![A project page](assets/project.png)

## Constellation

![Constellation](assets/constellation.png)

Open it with **✦ Map** in the top bar (or **✦ Constellation** in a bubble's panel).

- Every to-do of the bubble is a star with its full text. Sub-bubbles show up as small planets, with their own to-dos as stars around them (you can drag and edit those too). **◌ Sub-planet tasks** hides or shows them.
- **Drag** stars anywhere. **Click** one for options: done, edit, connect, delete.
- **Connect** (button or per star) then click two stars to draw or cut a line. Click a line to remove it.
- **+ Star** adds a to-do, **+ Note** a free note, and a double-click on empty space adds a note right there.

## Weekly planner

![Weekly planner](assets/week.png)

![Light theme](assets/home-light.png)

`weekly-planner.html` is a separate page, opened with the **Week ↗** button (and **← Orbit** takes you back).

| | |
|---|---|
| **Every task lives in Orbit** | Adding a task asks which bubble it belongs to. Ticking, renaming, dates and times stay in sync both ways, and the **from Orbit ↗** tag jumps to where it lives. |
| **Plan the week** | Drag tasks from the backlog onto days. Putting a task on a day also sets its due date, so it shows on the Orbit timeline. |
| **Focus blocks** | Each day has a number of 50-minute focus blocks. A ring shows how full the day is. |
| **Events and fixed commitments** | **+ Event** adds a one-off event with a time. **Setup** holds repeating commitments (lectures, labs…) and weekly routines. |
| **Auto-arrange** | **Plan my week** picks tasks and spreads them over the free blocks, overdue and due-soon first, keeping Sunday light. |
| **Palettes** | **Same as Orbit**, or any of the 16 palettes. |

The planner reads your Orbit data from the same browser, so open both pages from the same place.

## Linking with Obsidian

Every bubble can point to one of your Obsidian notes, so a project opens its note page in one click.

1. Click a bubble to open its panel and find the **Link** field.
2. Type the note like in Obsidian: `[[My note]]`, or with a folder `[[Projects/My note]]`. You can also paste a full `obsidian://open?…` link ("Copy Obsidian URL" in Obsidian).
3. The first time you click the **Obsidian ↗** button, Orbit asks for the name of your vault (the vault name shown in Obsidian's vault switcher). It remembers it in your browser.
4. Your browser may ask to open Obsidian once. After that, the note opens directly.

Notes: Obsidian must be installed on the same computer. If the note isn't found, check the vault name and the folder path. To change the vault name later, clear the site data for the page or run `localStorage.removeItem('orbit-vault')` in the browser console.

## Saving your data

- Changes are saved **automatically in your browser** (localStorage).
- **Link file** (Chrome, Edge, Brave): pick a JSON file once and Orbit autosaves to it from then on — handy for keeping it in a synced folder.
- **Save / Load**: download or restore a JSON backup, in any browser.

The planner has its own **Link file** / **Save** / **Load** too. Browser storage is per browser and per file location, so use **Link file** or **Save** if you want a safety net.

## On your phone, and sync between devices

Orbit runs in any browser, so it works on a phone too. Turn on **GitHub Pages** for this repo (Settings → Pages → Deploy from a branch → `main` / root) and open `https://<your-username>.github.io/orbit/` on your phone. Then **Add to Home Screen** (Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen) and it opens like an app.

To keep your computer and phone in step, use the **☁ Sync** button. It saves your Orbit and weekly planner to a **private** GitHub repo that only you can open:

1. Create a new **private** repo, for example `orbit-data`.
2. On GitHub go to Settings → Developer settings → Fine-grained tokens, make a token that can access **only that repo**, with **Contents: Read and write**.
3. In Orbit press **Sync**, enter `your-username/orbit-data`, paste the token and press **Connect**. Do the same on your phone.

The token stays on that device. Changes are uploaded a moment after you make them and downloaded when you come back to the app. If you edit on two devices at the same time, the most recent edit wins; the replaced copy is kept once in your browser as a backup.

## Tech

Plain HTML, CSS and JavaScript — no dependencies, no build step. Orbit lives in `index.html`, the planner in `weekly-planner.html`.

## License

MIT — © 2026 Elena Teissier. See [LICENSE](LICENSE).
