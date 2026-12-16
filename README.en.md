[简体中文](./README.md)　/　**English**

# Ashen Front

**[Download the game · 2026.12.15.1 (ZIP)](https://github.com/seele1-j/ashen-front/releases/download/v2026.12.15.1/Ashen-Front-2026.12.15.1.zip)**　·　[All releases](https://github.com/seele1-j/ashen-front/releases)　·　[Web edition · 2026.12.14](https://seele1-j.github.io/ashen-front/?lang=en)

> **Development update · 2026.12.16.9**　Lieyu is in development. The ZIP above is still version 2026.12.15.1 and the web edition is still 2026.12.14. Neither includes the island yet.

Extract the ZIP and open `AshenFront.html` in desktop Chrome or Edge. Everyone in a multiplayer room should use the same build.

Fight through the ruins of Valmont and up to the snowline at Frost Pass. Invite friends to play 32v32 Conquest or Team Deathmatch, lead your squad through the solo campaign, or set the weather to rain and take a quiet walk in the mountains.

[![A squad crosses Valmont Station in the glow of an explosion. In-engine scene.](./preview-en.jpg)](https://github.com/seele1-j/ashen-front/releases/latest)

## Dev log · 2026.12.16.9 · Lieyu’s ocean, weather and volumetric clouds

Switch from clear skies to a thunderstorm in the offshore view. Cloud shadows cross the water, the wind whips up whitecaps, and a flash inside the clouds precedes the roll of distant thunder. After the rain stops, the streets slowly lose their sheen.

- **Island matches** — The 1:1 map of Lieyu supports 32v32 Team Deathmatch and Conquest, plus 64-player Battle Royale in solos, duos and squads of four. In team Battle Royale, friends who join with the same room code play together. Everyone starts with gear.
- **From town to shore** — Roofs and façades follow 2,157 building footprints. Shops, balconies and paving line the streets. Along the coast, waves break over sandy shallows and buildings reflect in the water. The coastal tour offers five viewpoints.
- **Elsewhere** — An offline Map Lab and two customizable utility slots join the game. Valmont and Frost Pass now have updated lighting, reactive vegetation and smoother movement on stairs.

## Downloadable build · 2026.12.15.1 · Terrain, Structural Damage and Spreading Fires

- **Battlefield and terrain** — Barrages build, peak and fall quiet. Distant flashes and echoes carry across the map. Nearby impacts leave craters and flatten vegetation. You can feel the uneven ground on foot and behind the wheel.
- **Partial collapse** — 32 wall sections across Valmont and Frost Pass can give way. Upper walls and eaves fall in stages, opening new paths. Rain and snow can enter through gaps in the roof.
- **Fire and weather** — New fires spread downwind and can bring down cracked walls. Rain suppresses the flames, leaving steam and scorch marks. Flames and falling debris cause no additional player or AI damage.
- **Multiplayer** — Players joining or reconnecting see the same craters, openings and active fires. **Everyone needs build 2026.12.15.1. Room codes from earlier builds are incompatible.**

<details>
<summary>Earlier on 2026-12-15 · Indoor Range and Pattern Lab</summary>

- **Indoor Range** adds stationary targets, moving targets and a 60-second challenge. Press **B** in free practice to bring up the impact wall. Marks stay visible when you switch gear.
- **Pattern Lab** gives Storm VII, Flux and Quackers distinct recoil patterns. The M4 keeps its previous feel. Overlay up to five runs to compare impacts, reticle motion and camera movement.
- **First-person view** now transitions more smoothly as you move and zoom. Distant shots have updated flight and drop effects. Toggle **Flowing tracers** in Settings.

The ZIP includes shortcuts for the range (`Range.html`), the impact wall (`Range-Wall.html`) and the Pattern Lab (`M4-Lab.html`).

</details>

<details>
<summary>2026-12-14 · Off-road driving and cockpit</summary>

Web edition　[Conquest in Valmont](https://seele1-j.github.io/ashen-front/?lang=en#conquest)　·　[Conquest at Frost Pass](https://seele1-j.github.io/ashen-front/?lang=en&map=frost#conquest)　·　[Old Town Tour](https://seele1-j.github.io/ashen-front/?lang=en#tour)

- **Off-road driving** keeps the familiar handling on ordinary roads. Each wheel responds to the ground beneath it. Splash through shallow water and feel how much speed you lose pushing through fences, road signs and sandbags.
- **Inside the cockpit**, wipers follow the rain and headlights cut through mist. Switch cameras to hear the engine, tires and wind from a different perspective. Nearby blasts rock the body and scatter debris across the hood.
- **Loadouts and controls** now support three saved equipment pairs and custom keyboard and mouse bindings. Press **B**, then **1** to call a 4×4. Press **F** nearby to board.

[Drive at Frost Pass](https://seele1-j.github.io/ashen-front/?lang=en&map=frost&drive=1#drive)　·　[Drive in Valmont](https://seele1-j.github.io/ashen-front/?lang=en&map=valmont&drive=1#drive)　Press **C** for the cockpit and **T** to cycle to a thunderstorm.

**Multiplayer** now syncs vehicle impacts and cleared obstacles across the room.

</details>

<details>
<summary>Earlier on 2026-12-14 · Four-seat 4×4</summary>

- **Take the wheel.** Drive across Valmont and Frost Pass with up to three passengers. Feel the grip change on snow, mud and gravel.
- **Share the ride.** AI drivers transport squads and can take the wheel for you. Friends on the same team can switch seats. Everyone in the room sees the same vehicle positions, passengers and damage.
- **Vehicle damage.** Collisions and combat damage the 4×4. Watch for smoke from the engine. At 30% durability, top speed drops. The crew evacuates when the vehicle is destroyed.
- **Both maps.** Ultra+ adds more detail to the streets of Valmont and the mountain roads of Frost Pass.

</details>

<details>
<summary>Earlier on 2026-12-14 · Frost Pass, audio and controls</summary>

- **Frost Pass** — Ultra+ now covers the entire map. Watch cloud shadows cross the slopes, sunlight filter through forest mist and grass spring back underfoot. Wheel ruts cut into the snow.
- **Graphics and audio** — Improved global illumination, materials and anti-aliasing. Try the new Cinema mix and choose or mute hit sounds for each weapon.
- **Controls and feedback** — Smoother sprint transitions and clearer reticles. Show damage numbers for each hit or as a running total.

[Tour Frost Pass on Ultra+](https://seele1-j.github.io/ashen-front/?lang=en&map=frost&show=mountain#tour)　Press **3** for West Lookout, **8** for Red Pines or **T** to change the weather.

</details>

## Getting started

Open the game in desktop Chrome or Edge, choose a map and mode, then click **Deploy**. The game file is about 88 MB. You'll need a keyboard, a mouse and a browser with hardware-accelerated **WebGPU**.

No account is required. Solo modes work offline. Playing with friends requires a network connection.

- **Language** — Select **English** or **简体中文** at the top right of the main or pause menu. The interface, subtitles and squad voices switch together without restarting the match.
- **Offline play** — Download the ZIP whose name starts with `Ashen-Front-` from [Releases](https://github.com/seele1-j/ashen-front/releases/latest). Both maps, textures and both voice tracks are bundled in `AshenFront.html`.
- **Performance** — For a higher frame rate, click the current graphics preset at the top right of the menu and select **Low**.

## Conquest

Blue starts with A and B. Red holds D and E. Flag C starts neutral at Valmont Station or Valley Village. Each flag your team holds earns one point every 3 seconds. Kills count toward personal stats. Reach the score limit first or lead when time runs out to win.

- **Capture** — Step inside a flag's circle. The team with more players inside moves the flag. Equal numbers pause progress. Each player who helps complete a capture earns 150 personal points.
- **Respawn** — Open the map (**M** by default) or wait for the respawn screen. Press **1–5** to select a secure friendly flag or **0** for automatic deployment. If the flag falls, the game picks another spawn.
- **Spectate** — In solo matches, press **O** to follow a bot and **E** to cycle through players near flags. The match keeps running. Press **O** again to return to first person.

## Play with friends

Both maps support **2–8 players**. Bots fill the remaining slots in the 64-player match. Friends can join mid-match.

1. The host selects **Conquest** or **Team Deathmatch**, then chooses a map, match length and weather. Select **Play with friends**, enter a nickname and click **Create room**.
2. Share the 12-character room code with friends. Everyone should use the same download.
3. Friends open **Play with friends**, enter the code and a nickname, choose Blue to join the host or Red to play against them, then click **Join room**.
4. The host clicks **Start match**. Friends click **Deploy**. To invite someone during a match, press Esc and open **Room & invites**.

Menus leave the match running. The host should keep the game tab visible. The room closes when the host leaves. Online rooms use public [PeerJS](https://peerjs.com/) services. Direct connections may reveal your public IP to other players, so share invites only with people you trust.

## Default controls

| Action | Keys |
| --- | --- |
| Move, look around | WASD, mouse |
| Call a 4×4, board or exit when stopped | B then 1, F |
| Drive, handbrake, change camera, recover vehicle | WASD, Space, C, R |
| Choose driver, front passenger, rear left or rear right when stopped | 1, 2, 3, 4 |
| Hand over to an AI driver when stopped or ask the driver to stop | X |
| Sprint, jump or vault | Shift, Space |
| Crouch, slide, go prone | Ctrl, Ctrl while sprinting, Z |
| Lean left or right | Q / E |
| Fire, aim, reload | Left click, right click, R |
| Switch primary and secondary equipment | 1, 2 or mouse wheel |
| Rally squad on foot | X or B then 2 |
| Map, scoreboard, performance stats | M, Tab, F9 |
| Change weather, mute, fullscreen, open menu | T, P, F11, Esc |

Choose your primary and secondary gear in **Loadout**. Changes save automatically and take effect on your next spawn if you edit them during a match. Open **Settings → Key bindings** to set alternate keys and mouse buttons.

## Credits

Ashen Front uses WebGPU for rendering, [Three.js](https://threejs.org/) for scenes and [Rapier](https://rapier.rs/) for debris physics. [Poly Haven](https://polyhaven.com/license) provides the sky and textures. Sound effects include CC0 samples from [hamsunqiu](https://hamsunqiu.itch.io/modern-military-weapons-sound-pack-38-wav-cc0) and [kurt](https://opengameart.org/content/gunshots). Asset credits and dependency licenses are embedded in the game. The White Dragon character uses artwork supplied by its creator. Windows speech synthesis provides the English and Mandarin squad voices.
