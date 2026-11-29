# 🍅 StudyD'Oro

A cozy little pomodoro timer: a glossy tomato sitting on a windowsill while it rains over a city outside.

I made this for my **finals**, as a **small personal project in one evening**. It's built to be **ADHD-friendly** and, hopefully, a little bit **cute**.

## What it does

- **A real-looking tomato timer.** A 3D, glossy tomato with a number band that rolls past a little white pointer as time runs down, just like the kitchen timers. Its leaf crown ticks around every second, then pops up and spins when time is up.
- **Wind it by hand.** Drag the tomato sideways to set the minutes (or use the up/down arrow keys). While it's running it ignores your mouse, so you can't accidentally mess with it.
- **Rainy window.** Raindrops slide down the glass over a city view. Rain sound and the little tick-tock can each be switched off.
- **Backgrounds menu.** Pick a view from the tab at the top right, or let it change itself every 2 minutes.
- **Focus / Short break / Long break**, with a gentle bell and confetti when time's up.

## ADHD-friendly bits

- One big, calm thing on screen. No clutter, no streaks to feel bad about.
- A small encouraging line at the top that changes every 2 minutes ("Just this one thing", "Wandered off? Totally normal.").
- A **parking lot** for stray thoughts: jot them down, let them go, get back to work.
- A thin progress bar so time is something you can *see*.
- Breaks are part of the plan, with suggestions like "stretch, sip water, look out the window".

## Run it

No install, no build step. Just open `index.html` in a browser (Chrome, Edge or Firefox).

If your background photos don't show up when opening the file directly, serve the folder instead:

```bash
python -m http.server 8765
```

then visit <http://localhost:8765>.

## Keys

| Key | Does |
| --- | --- |
| `Space` | start / pause (or silence the alarm) |
| `R` | reset |
| `↑` / `↓` | add or remove a minute (when not running) |

## Backgrounds

The views in the [`backgrounds/`](backgrounds) folder are photos I picked off the web for this personal, non-commercial project. If one is yours and you'd like it removed, please open an issue and I'll take it down.

To add your own: put wide landscape photos (ideally 1600px or wider) in that folder and list them in the `SCENES` object near the bottom of `index.html` (see [`backgrounds/README.md`](backgrounds/README.md)). Any photo that fails to load is simply left out of the menu, and with none at all it falls back to a simple drawn night city.

## Tech

One self-contained `index.html`: plain HTML, CSS and JavaScript. The tomato is ray-marched in a small WebGL shader, with the old vector drawing as a fallback if WebGL isn't available. The rain is drawn on canvas. There are no dependencies.

---

*Good luck on finals! 🍅*
