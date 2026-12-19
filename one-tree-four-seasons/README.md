# 🌸 One tree · four seasons

*"She wanted to see all four seasons at once… so I coded them."*

A tree made only with code (three.js). It grows out of its roots in green light. Then, every time you press **Next season**, a wave of light runs up from the roots and the whole tree changes:
- **Spring:** pink sakura blossoms
- **Summer:** green leaves and fireflies
- **Autumn:** red and orange leaves that fall
- **Winter:** bare branches and snow

Made by **[@arpita_techai](https://instagram.com/arpita_techai)**

## Run it
You need **Node.js** (https://nodejs.org).

```bash
cd one-tree-four-seasons
npm start
```

Open **http://localhost:5173** in Chrome.

| Control | What it does |
|---|---|
| Drag | Look around the tree |
| Scroll / pinch | Zoom |
| **Next season ▸** or the **Space** key | Send the next season up the tree |
| **↺ Grow again** | Start over from the roots |

If you don't have Node.js, the VS Code **Live Server** extension also works: right-click `index.html`, then choose *Open with Live Server*.

## Play with it ✏️
Everything is in `index.html`.
- **Tree shape:** `branch(...)` (try other `seed` numbers, or `MAX` for more or fewer levels of branches)
- **Blossom, leaf and autumn colours:** the foliage `fragmentShader` (`pink`, `green`, `aut`)
- **Sky colour for each season:** `PAL`
- **Speed of the growth:** `GROW`

If you post something made with this, please tag **@arpita_techai** 💗
