# Hold Still

A minimalist relaxation/reflex game. Press the big circle and keep your finger perfectly still. The timer counts up while you hold. Move too far or lift your finger and the run ends: your time appears inside the circle, and your longest hold is saved in the browser.

It's one self-contained HTML file. There are no dependencies and no build step, and it works with touch, mouse and pen.

**Play:** `https://<your-username>.github.io/<repo-name>/`

## Publish on GitHub Pages

1. Create a new repository on GitHub and push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Hold Still"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. In the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The workflow runs on every push to `main`. You can also run it by hand from the **Actions** tab. When it finishes, the game is live at the URL above, and the run summary links to it.

The workflow (`.github/workflows/pages.yml`) checks the game's JavaScript syntax with `node --check`, copies `index.html` into a site folder and deploys it. A syntax error stops the deploy, so a broken version never replaces the live one.

## Run locally

Open `index.html` in any browser. That's it.

## Project structure

```
.
├── index.html                    # the whole game: HTML + CSS + JS
├── README.md
└── .github/workflows/pages.yml   # CI: check + deploy to GitHub Pages
```

## How it plays

| Mechanic | Behavior |
|---|---|
| Start | Pressing the circle starts the run and the clock |
| Timer | Shown at the top, updated every animation frame, format `SS.ss s` |
| Movement | The run ends as "you moved" if the press point drifts more than **12 px** (mouse/pen) or **30 px** (finger) |
| Settling | For the first **250 ms** of a press, the anchor follows the finger, so the fingertip flattening as you press doesn't count as moving |
| Release | Lifting the finger or releasing the mouse button ends the run as "you let go" |
| End of run | The time shows inside the circle, the circle flashes red and the top timer freezes |
| Best time | Saved in `localStorage` (`holdStillBestTimeMs`) and shown at the bottom; "★ New best!" appears when you beat it |
| Safety | If the window loses focus or the tab is hidden, the run is cancelled and not recorded |

## How the code works

Everything is in `index.html`, in three parts:

- **HTML**: `#timer` (top), `#stage` → `#circle` → `#centerText` (the final time), `#hint` (messages) and `#best` (bottom).
- **CSS**: the circle is `--size: min(62vmin, 420px)`, so it fits phones and desktops. `touch-action: none` and `overscroll-behavior: none` keep scrolling and zooming out of the way. Classes set the look: `.holding` (green) and `.broken` (red). Font sizes use `clamp()`, and the digits use `tabular-nums` so they don't jitter. A slow "breathing" ring plays while idle and is turned off when the device asks for reduced motion.
- **JavaScript** (an IIFE in strict mode):
  - `startHold(x, y, isTouch)` records the press point and start time, picks the tolerance and starts the `requestAnimationFrame` loop.
  - `tick()` writes the elapsed time into `#timer` each frame.
  - `checkMove(x, y)` re-anchors during the settle window, then ends the run if the drift exceeds the tolerance.
  - `stopHold(reason)` stops the loop, shows the result and saves a new best.
  - `loadBest()` / `saveBest(ms)` read and write `localStorage` inside `try/catch`, so the game still works when storage is blocked.

**Input handling.** Fingers use **Touch Events**: `preventDefault()` on `touchstart` stops the browser from treating a long press as a context menu, a text selection or a scroll, which would otherwise interrupt the touch and end the run early. The mouse and pen use **Pointer Events**. Only the first finger or pointer is tracked; extra fingers are ignored.

## Tweaking

These constants sit at the top of the script:

| Constant | Default | Effect |
|---|---|---|
| `MOVE_TOLERANCE_PX` | `12` | Mouse/pen drift limit. Lower is harder. |
| `TOUCH_TOLERANCE_PX` | `30` | Finger drift limit. Lower is harder. |
| `SETTLE_MS` | `250` | How long a new press may settle before movement counts |
| `BEST_KEY` | `holdStillBestTimeMs` | Change it to reset everyone's saved best |

To resize the circle, change `--size` in the CSS.
