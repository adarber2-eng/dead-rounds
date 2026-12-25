# Dead Rounds

A pixel-art co-op boss roguelike that runs in the browser — one HTML file and one Node script, nothing to install.

Up to 5 survivors share a room, hold off waves of pixel zombies, pick a perk after every wave, and fight a boss every 10th wave. Five bosses loop on a harder curve for as long as you can stay alive. Standard or Nightmare.

## Run it

```bash
node DeadRounds-server.js      # or: npm start
# → http://localhost:3000      (PORT env var overrides the port)
```

Node 18+. No dependencies, no build step. Open the page, pick a class, hit **Play Solo** (or Host Room / Join with a 4-letter room code).

## Controls

| Input | Action |
| --- | --- |
| `WASD` / arrows | Move |
| Mouse | Aim, hold left button to fire |
| `Space` / right click | Dash |
| `E` or `Q` | Class skill |
| `R` | Use the item in the slot |
| `Esc` | Pause |
| `/` | Chat (online) |

Touch controls appear automatically on touch devices (left stick moves, right stick aims, DASH / SKILL / ITEM buttons).

## What is in the game

- **11 classes** — Gunman, Tank, Assassin, Medic, Demolisher, Sniper, Pyro, Voltcaster, Hunk, the Archer (Recurve Bow — piercing arrows and a seven-arrow Volley) and Griffith (Hawk Sabre — melee-only wide cleaving sabre swings with a long reach, and his Life Siphon skill (E) drains health from zombies within 150px for 2.5 seconds and heals him); both Griffith and the Archer have animated walks in all four directions (forward, backward, up and down), and the Archer's bow draws a nocked arrow back before each shot and tilts up or down with the aim, each with its own weapon and an active skill with its own cooldown. Medic, Demolisher, Sniper, Pyro and Voltcaster unlock as you defeat bosses. On the main menu, keys 1–9 pick the first nine classes, 0 picks the Archer and G picks Griffith.
- **9 zombie kinds** — Walker, Runner, Brute, Spitter, Exploder, Leaper, Blight, Swarmer and Necromancer. New kinds unlock as waves go up. The Blight's lobbed sacs mark their landing spot with an animated green ground ring while in the air and burst into a splashing, bubbling acid puddle on impact.
- **Elites** — every 5th wave has an elite: either the Horned Brute, or an elemental golem hunt (earth, sand, fire, ice). Collect all four heads and they merge into the Primal Golem.
- **5 bosses**, every 10th wave, each with 3 phases and its own attack kit; after wave 50 they loop with more health and damage.
- **Perks** — three options after every wave (a legendary after boss waves), from common to legendary: damage, fire rate, extra projectiles, piercing, ricochet, cryo, incendiary, turrets, mines, chain explosions and more.
- **Items & drops** — health, ammo boost, freeze, bomb, shield and scrap dropped by zombies and bosses.
- **Per-wave events** — Blackout, Supply Drop, Horde Rush, Gold Rush, Toxic Rain, and an optional curse vote (+50% zombie HP for extra scrap).
- **Maps** — five themed arenas (Iron Foundry, Brood Hive, Frozen Reactor, Siege Wasteland, Oblivion Rift) with destructible props that each do something.
- **Between runs** — scrap buys pets (Scrap Hound, Spark Drone, Med-Bot, Ember Wisp) and class skins in the Scrap Shop; the Book in the main menu documents every class, zombie, boss, elite and map prop; achievements pay scrap.

## Repository layout

The whole game lives in **`DeadRounds-server.js`**:

- a small Node HTTP server with a built-in WebSocket relay for co-op rooms (up to 5 players, 30 Hz host snapshots, WebRTC data channels when the peers can connect directly), and
- the entire client — HTML, CSS, JS, sprite atlas and audio — inside the `const HTML = "…"` string on line 8, with the art and the intro video embedded as base64.

The client is a stack of classic `<script>` blocks (later ones patch earlier ones): the core game loop and simulation, the menus/HUD/book, the co-op net code, the pet/skin/achievement systems, and the art packs (boss overhaul, Hunk class, elemental golems, zombie animation strips). Those late blocks work by reassigning the globals they need to extend — e.g. `drawZombieSpr`, `snapshot`, `step`, `bossAttack` — and by appending new frames to canvases built at load from the pixelated atlas.

### Editing it by hand

The `HTML` literal is a plain JavaScript string, so:

```js
let src = fs.readFileSync('DeadRounds-server.js', 'utf8');
const lines = src.split('\n');
const i = lines.findIndex(l => l.startsWith('const HTML = '));
const html = JSON.parse(lines[i].slice(13, -1));      // the real HTML
// …edit html…
lines[i] = 'const HTML = ' + JSON.stringify(html) + ';';
fs.writeFileSync('DeadRounds-server.js', lines.join('\n'));
```

Keep it as one line or the server's `HTML` constant breaks. Quickest sanity check after an edit: start the server, open the page in a browser (or headless Chrome over CDP), start a solo run, and check the console for exceptions.

### Testing notes

The game state is all global, so a headless Chrome page can drive a whole run without the UI: call `document.getElementById('solo').click()`, stop the render loop (`playing = false`) and step the simulation yourself with `hostTick(1 / 60, input)` where `input` is `{dx, dy, ax, ay, f, dash, sk, it}`. A 15-minute run simulates in about 10 seconds.
