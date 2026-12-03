<p align="center"><img src="banner.png" width="100%" alt="Strike D Lata"></p>
<p align="center">
  <a href="https://samjairopuerto.github.io/strike-d-lata/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-in%20your%20browser-f5c542?style=for-the-badge" alt="Play Strike D Lata">
  </a>
</p>

> **SIGAW NG SAKUNA** · *Tumbahin ang lata, iligtas ang laro!*

A Filipino arcade take on **Tumbang Preso**. Throw your tsinelas at the lata, dodge Taya, and survive a disaster in every street.
The whole game is one Java file that serves an HTML5 canvas game on your own machine. It also runs as a static page in any browser.

Course project for **IT 373A**, supporting **SDG 3** (Good Health and Well-being), **SDG 11** (Sustainable Cities) and **SDG 13** (Climate Action).

---

## Play

**In the browser (no install):** open `index.html` (or the GitHub Pages link for this repo).

**From source (JDK 17 or newer):**

```bash
javac StrikeDLata.java
java StrikeDLata
# then open http://localhost:8080
```

## Controls

| Action | Player 1 | Player 2 |
|---|---|---|
| Move / aim angle | `W` `A` `S` `D` | Arrow keys |
| Sight, then throw | `Space` | `Enter` |
| Hero skill | `E` | Right `Shift` |

| Key | Opens |
|---|---|
| `R` | How to play |
| `G` | Buff pogs |
| `D` | Disasters |
| `C` | Heroes |
| `B` | Scoreboard |
| `Esc` | Pause |
| `V` | Toggle 3D / 2D view (in a level) |

## Game modes

- **Classic story:** 50 levels across 5 biomes. Every 10th level is a boss fight.
- **2-player co-op Endless:** shared lives, waves that get harder, and a SYNC bonus for retrieving the lata together.

## Biomes and bosses

| Biome | Disaster | Boss |
|---|---|---|
| Kalye Uno | Flash flood | Jeepney-Bot |
| Dalampasigan | Amihan gusts and high tide | Mechanical Bakunawa |
| Palayan | Earthquake and landslide | Kalabaw-Bot 3000 |
| Perya sa Gabi | Brownout | Ferris-Bot |
| Bulkang Mayon | Ashfall and lava geysers | Mayon Magma-Bot |

## Heroes

Jun-Jun (Striker) · Nene (Sprinter) · Boyet (Tactician) · Taba (Heavy). Each hero has a unique skill and can be upgraded.

---

## What's new

### Latest update
- **Arduino controller (optional).** Plug in an Arduino UNO running `arduino/strikedlata_controller/strikedlata_controller.ino` (joystick, THROW/CANCEL/SKILL/PAUSE/ENTER buttons, 3 life LEDs, active buzzer), open the game in desktop Chrome/Edge (or Android Chrome with OTG) and click 'Connect Arduino controller'. The joystick and buttons drive the game and menus; the LEDs show lives and the buzzer beeps on throws, hits, pogs, warnings, clear and fail. Wiring and setup are in `StrikeDLata_Arduino_Guide.pdf`.
- **Playable on phones and tablets.** On touch screens the game shows a joystick (move and aim angle), THROW, SKILL and CANCEL buttons, tap-to-continue on briefings, a name prompt for new players, and a 'rotate your phone' notice in portrait. Quality is lowered automatically on touch devices. The static build in `web/` is fully self-contained (fonts and three.js inlined), so it can be hosted on GitHub Pages.

#### Hosting on GitHub Pages and making the QR code
1. Create a GitHub repository (public) and upload everything inside the `web/` folder (`index.html` and `.nojekyll`) to the repository root.
2. In the repository go to Settings > Pages, set Source to 'Deploy from a branch', branch `main`, folder `/ (root)`, and save.
3. After a minute the game is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`. Open that link on your phone to test it.
4. Paste that link into any QR generator (for example qr-code-generator.com or the QR option in Chrome's share menu) and print or show the code. Scanning it opens the game in the phone's browser; progress is saved on that device.
Notes: the leaderboard is local to each device in this static build, and endless co-op is single-hero on phones.
- **Fixes.** Shop pog descriptions now fit inside their cards. The cart's roof is no longer wider than the part that blocks you (that overhang is why it looked walk-through), and the umbrella's canopy was trimmed too. Pause and Level Failed buttons are wider so the side gaps are filled. Pog and shop icon previews are rendered once and cached, which removes a per-frame GPU read that could stutter the menus.
- **UI polish pass.** Pog icons are now upright (and the ? pog shows its question mark) with seamless backgrounds. Upgrade icons are clear pictures (boot with bolt, weight, crosshair, stopwatch, shield, magnet and more). The title sign now fits the logo, and the logo and big titles have lighter outlines. Pause, Level Clear and Level Failed boxes share one centered, smaller size, and text in them is larger (small text sizes were raised across the game). The cart and umbrella obstacles have bigger hitboxes that match their look. The golden-lata intro shot no longer swings around to the blank horizon, and the low intro cameras are raised.
- **Sharper HD 3D, brighter Peryahan, safer obstacles.** The 3D view now renders at a higher resolution with smoothing on (slower laptops step down gradually instead of dropping to a blurry picture), and menus and text are drawn at 1.5x resolution so they stay crisp on big screens. Black outlines on boxes, buttons and icons are replaced by soft outlines tinted to each colour. Level Clear is smaller. The Peryahan floor is no longer near-black. Heroes move in small steps and are pushed out of obstacles several times per frame, so nothing in endless mode can be walked through.
- **Sharper HD 3D, brighter Peryahan, safer obstacles.** The 3D view now renders at a higher resolution with smoothing on (on slower laptops it steps down gradually instead of dropping straight to a blurry picture), and the menus and text are drawn at 1.5x resolution so they stay crisp on big screens. The black outlines on boxes, buttons and icons are replaced by soft outlines tinted to each colour. Level Clear is smaller. The Peryahan floor in the intro (and in the game) is no longer near-black. Heroes now move in small steps and are pushed out of obstacles several times per frame, so nothing in endless mode can be walked through.
- **Fix: freeze after the intro.** Two helper functions that move from the intro to the how-to-play screen were lost in the last edit, so the game froze when the intro ended and SKIP did nothing. They are restored: the intro now flows into How to Play, then the menu, and SPACE/ENTER/ESC/SKIP all work.
- **3D intro is back, and the game runs smoother.** The 3D intro replaces the comic strip. The extra scenery copies that blocked the heroes are gone, and one huge tiled ground fills the area when the camera turns, so heroes are always visible. Performance: no blurred shadows on panels and text, shorter text extrusion, a lighter intro crowd, a faster auto-quality ladder (particles, then resolution 80%, 68%, 56% and shadows off), and weaker laptops (4 cores or fewer) start with antialiasing off and 85% resolution.
- **Comic-strip intro, upright pogs, smaller Level Clear.** The intro video is now a 2-page comic strip: panels pop in one by one with narration boxes, halftone shading and a page turn. All characters are drawn in front (nothing is blocked by houses). SPACE / click / NEXT PANEL advances, ESC or SKIP leaves. Pog icons face the camera upright and no longer sway sideways. The Level Clear box is scaled to 80%.
- **Smooth 3D interface.** Panels, text boxes and buttons now have truly rounded corners, a soft ground shadow, a deep extruded edge, glossy highlights and a rim light. Buttons lift on hover and sink when pressed. Titles and large text are extruded with a soft drop shadow, and coins, dots and hazard icons are shaded like glossy gems.
- **Difficulty ramp, slimmer slippers, bigger boxes.** Every level is now harder than the last: the Taya gets faster and quicker to react, and each level adds obstacles, puddles or moving hazards plus a higher score goal, with a different court layout every time. The Level Clear box shows a preview of what changes next level. Slippers are thinner. The Level Clear and New Disaster boxes use larger text that fills the box (disaster text auto-fits the largest size that fits). The intro ground now extends in every direction, so spinning shots in the Peryahan biome no longer show blank canvas.
- **Alignment pass.** Heroes screen: skill cards are taller with larger text (long skill names wrap to two lines instead of colliding), hero bios are larger so the box is filled, and the action buttons are centered in their panel. Settings: sliders, icons and percentages share one centered column with larger captions. Menu key hints are larger. The coin-and-price rows in cards are centered as a group.
- **Intro, music and shop polish.** Story scenes no longer show blank edges (the stage is mirrored out past the court) and cut with a cream flash instead of black; every kid in the intro now has a different look. Background music starts from the loading screen (it unlocks on your first click/key). Shop prices, trail demos, slippers and upgrade buttons are centered in their own slots. Loading can no longer hang: fonts time out after 3 s, a 9 s safety net starts the game, and the static `index.html` now inlines three.js and the level/tip tables so it works straight from a file.
- **Slipper pass-through.** A slipper that strikes the lata never bounces back: it carries on past the lata in a tumbling hop and lands somewhere behind it, sometimes close and sometimes far, with a little sideways drift. Slippers that miss also land beyond the lata. Flying slippers can only be picked up once they have landed.
- **Fixes round.** Pogs no longer spin in-plane (the face stays upright and only sways); the two ink lines beside the court are gone; 3D slippers are chunkier (thick sole, raised footbed, heel, toe post and straps); the aim sight is short again and only grows with the AIM upgrade (the wind-drift landing marker and swing band also need it); the Taya now chases immediately after standing the lata back up; all text is at least 13 px with higher-contrast colours and an outline halo; and tight spots (shop footer, hero buttons, radar strip, goals and coins boxes) were spaced out.
- **Court Radar replaces the Live Cam.** The top-right card is now a flat 2D tactical radar (no extra 3D camera pass): players (with aim line), unretrieved tsinelas, buff / trap / ? pogs, the lata with an arrow when it is knocked far, the Taya or boss, blockers, and disaster zones (lava vents, fire, tide, falling rocks, lightning, tornado, flood currents). A status strip under it shows the active disaster with its timer, plus wind direction and strength (calm / light / strong / gale). During Brownout and Ashfall the radar shows everything.
- **Wider court, calmer HUD.** In 3D the street now runs behind the side panels (real scenery instead of flat pillars), and the panels are see-through and tinted per biome (blue street, aqua coast, green terraces, neon carnival, ember Mayon). Hero, pamato, co-op and pog boxes only appear when needed or when info panels are open ([I]). The skill prompt is now a chip beside the bottom throw bar, so it never overlaps it.
- **Copy pass.** How-to pages trimmed to short lines; the old "no warnings mid-game" rule is replaced with the real one (a siren and red flash the moment a disaster hits); safety tips show one takeaway; locked biome tabs no longer clip; the main-menu key hints are brighter and clear of the icon bar.
- **No more ricochets.** Slippers fly in a straight line: distance control (the swing meter) and timing decide the throw, and cover or walls simply stop a slipper. Jun-Jun's skill is now **Rambo Tira** (a flat, fast, wind-proof throw) with the passive **Tamang-Tama** (bigger hit zone).
- **Sound effects (no voiceover).** Every disaster now has its own sound when it hits plus an ongoing ambience while it lasts (flood rush, amihan wind, storm thunder, earthquake rumble and cracks, landslide rocks, brownout power-down, ashfall rumble, fire crackle, tornado whirl), with sharp alarm beeps, a relief chime when it ends, and the music dipping briefly. Throws, hits, thunder strikes, slipper landings, Taya Rage, level clear and fail have richer effects, and the intro has street foley.
- **HUD and UX pass:** slimmer top bar, one place for score/goal/combo, collapsible Weather and Live Cam panels (press I), a GOALS checklist (lata hits required; score and fast clear are bonus stars), and control hints that fade after a few throws.
- **Aiming and threats:** swing band with a green perfect zone, a landing crosshair coloured by accuracy, a wind-drift arrow, red Taya chase and rage rings, trap-pog warning rings, and a screen-edge flash for disasters and Taya Rage.
- **Menus:** blurred backdrop behind menus, a fail screen that lists required and bonus goals with a tip, pause menu with volume, mute (M) and quick-key reminders, a shop currency legend, and the title written as Strike D' Lata everywhere.
- **Complete biome maps.** The scenery and ground now continue past both court edges in every biome, so the map no longer looks cut off.
- **Cleaner shop previews.** The white circle under every slipper and pog in the shop and catalogs is gone.
- **Distinct disaster catalog animations.** Earthquake now has ground cracks, tilting and shaking, hopping rubble and falling rocks. Landslide has its own scene with a hill, boulders rolling down and a mud flow.
- **Smarter live camera.** The right panel cam follows the action: a chase cam when Taya is close, a slipper cam while a pamato is in flight, a replay orbit after a can hit, plus smoother moves, handheld sway and a timecode.
- **Lighter color palette.** Side panels, overlays, outlines, page background and the carnival and volcano moods now use soft indigo, sky blue and warm tones instead of near-black navy, so every screen feels brighter.
- **3D ground hazards with pass-through effects.** Puddles, seaweed, vines and lava are now real 3D objects with sandy, dirt or rock rims (rippling water, swaying seaweed, thorny vines, bubbling lava). When a hitter or Taya walks through one it reacts: water splashes and ripples, seaweed bends away and flicks leaves, vines whip and rise around the feet, lava spits embers, and beach sand puffs up. The obstacle cards for these hazards show the 3D version too.
- **Obstacle and boss cards have a biome backdrop.** Each introduction shows the obstacle or boss standing in its own biome, with that biome's sky, ground, props and drifting clouds.
- **Brighter look.** Panels, buttons and backdrops use a lighter, sunnier palette, and the menu screens sit on bright daytime biomes instead of dark ones.
- **3D shop.** Every shop card shows a rotating 3D slipper or pog on a plinth, upgrades have 3D hero and item icons, and prices and Buy buttons show spinning 3D coins.
- **One look everywhere.** Every screen (profiles, rules, scoreboard, achievements, endless, settings, disaster catalog and more) now sits on the same live 3D biome backdrop, with the same rounded font and glossy buttons. Previews for disasters, biomes, obstacles, boss cards, slippers, pogs and heroes are 3D models instead of flat pixel art.
- **Smooth art style.** New rounded fonts (Fredoka and Lilita One), glossy 3D buttons, icon plates and gradient extruded titles replace the pixel look.
- **3D loading screen and homepage.** The loading screen is a 3D carnival with a spinning Golden Lata. The home page cycles through all five biomes with heroes, Taya, drones, confetti and crowds.
- **Richer side panels.** The weather window is a full 3D diorama with sky, clouds, sun and storm effects. The action cam cycles Orbit, Top, Hero and Taya angles with a LIVE badge, and your hero shows in the profile panel.
- **Fuller worlds.** Story, outro and menu scenes get crowds, birds, kites and drifting petals or confetti. Every biome court gets more props and hundreds of small ground details.
- **More 3D.** The how-to-play demos are now live 3D scenes. The shop, pog catalog and heroes screens show rotating 3D slippers, pogs and heroes. During a level the left side panel is a 3D weather window (rain, wind, ash, quake shake) and the right one is a live orbiting action camera.
- **Menu.** Tsinelas Shop and Heroes buttons now sit directly under Play Game.
- **Fuller story scenes.** The street continues past the court edges with extra buildings, props and ground, and the letterbox bars have a bunting design.
- **3D everywhere.** The menu, story cinematic, boss outros, mode, settings, shop and level-select screens now sit on a live 3D biome diorama. The 7-shot story is animated in 3D with camera moves, and buttons, panels, icons and big titles have a raised, extruded look.
- **Fuller maps.** Every biome has more props and scenery: benches, bins, umbrellas, hay bales, booths, rocks, spectators and bunting around the court.
- **High-angle 3D with a comic, cel-shaded look.** The court is now a real 3D scene (Three.js, bundled in the file so it works offline). Heroes, Taya and all five bosses are toon-shaded models with inked outlines, painted textures and run, aim and throw poses. Each biome has its own 3D scenery, ground paint, lighting and props. The Golden Lata glows with a light beam, tsinelas leave trails, and buff pogs spin and float. Hits now have hit-stop, a camera punch, screen shake, shockwave rings and spark bursts.
- **2D fallback.** Press `V` any time during a level to switch between 3D and the classic 2D view. Devices without WebGL use 2D automatically.
- **Achievements.** 10 achievements (hit the lata 20, 60, 150 and 400 times, clear levels, beat a boss, perfect throws, streaks, pogs). Rewards are limited slippers (Sampaguita, Bahaghari, Hari ng Lata), free upgrades, coins and **chest keys**. Keys open a chest on the Achievements screen (`A` on the menu).
- **Obstacle introductions.** The first time an obstacle or hazard patch appears, a card shows what it is and how to handle it. Each one is shown only once per profile.
- **Profile button fixed.** The empty space is gone and the name now fits the box.
- **Smooth, full-resolution graphics.** Clean 2D rendering with smooth scaling. No blocky pixel or palette effect.
- **Livelier running.** Heroes kick up dust and speed streaks, and lean and bounce while running. The effect is tuned per hero: Nene is the fastest and Taba kicks up the heaviest dust.
- **Fairer Endless co-op.**
  - The second Taya wears a **different skin** from the first.
  - **Neither Taya can tag a player while the lata is down.** The chase only resumes once the lata is back on its marker.
- **Smaller level-complete box,** so more of the street stays visible.

### Earlier updates
- **Buff-pog shop.** Buy buff pogs with Tansan. Each has a rarity and impact tier, and only owned pogs appear in a run.
- **Audio settings.** Music and sound-effect volume sliders that are saved on the device. Sound effects use small pitch variations so repeated hits sound less repetitive.
- **Endless mode.** Two Tayas and trap-heavy spawns for tense co-op play.
- **Disaster typography.** Clearer on-screen warnings in Level 1.

---

## Project notes

- **Single file.** `StrikeDLata.java` contains the server (built-in `HttpServer`, port 8080) and the full game client, embedded as text blocks.
- **Static build.** `index.html` is the same client with the fonts and scripts inlined, so it works on GitHub Pages.
- **Requirements:** JDK 17+ to run from source; any modern browser to play.

## Credits

Built by the Strike D' Lata team for IT 373A.
