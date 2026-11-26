# Ember Drift

A fast arcade space shooter that runs in a single HTML file. No build step, no dependencies, no image or audio assets.

## Play

Open `index.html` in any modern browser, or enable GitHub Pages for this repository and share the link.

| Action | Keys / touch |
| --- | --- |
| Move | WASD, arrow keys, or drag with mouse/finger |
| Shoot | Automatic |
| Pause | P or Esc |
| Mute | M |

## Features

- Wave-based enemies: splitting asteroids, weaving gunships, and a boss every 5th wave
- Power-ups: shield, rapid fire, triple shot
- Combo multiplier up to x8
- Particle effects, screen shake, and parallax starfield
- Synthesized sound effects with the Web Audio API
- Best score saved in `localStorage`
- Responsive, touch-friendly, pauses when the tab is hidden
- Respects `prefers-reduced-motion`

## Code structure

Everything lives in `index.html`, split into clear sections: persistence, audio, state, spawning, effects, combat, update, rendering, game flow, input.

## Ideas for next steps

- Add more enemy types and boss patterns
- Add a global leaderboard
- Split the code into ES modules and add a bundler

## License

MIT
