[简体中文](./README.md)　/　**English**

# Ashen Front

**[Play in English](https://seele1-j.github.io/ashen-front/?lang=en)**　·　[Conquest in Valmont](https://seele1-j.github.io/ashen-front/?lang=en#conquest)　·　[Conquest at Frost Pass](https://seele1-j.github.io/ashen-front/?lang=en&map=frost#conquest)　·　[Old Town Tour](https://seele1-j.github.io/ashen-front/?lang=en#tour)　·　[Download ZIP](https://github.com/seele1-j/ashen-front/archive/refs/heads/main.zip)

Fight through the ruins of Valmont and up to the snowline at Frost Pass. Invite friends to play 32v32 Conquest or Team Deathmatch, lead your squad through the solo campaign, or set the weather to rain and take a quiet walk in the mountains.

[![A squad crosses Valmont Station in the glow of an explosion. In-engine scene. Click to play in English.](./preview-en.jpg)](https://seele1-j.github.io/ashen-front/?lang=en)

## What's new · 2026-12-14 · Off-road driving and cockpit

- **Off-road driving** keeps the familiar handling on ordinary roads. Each wheel responds to the ground beneath it. Splash through shallow water and feel how much speed you lose pushing through fences, road signs and sandbags.
- **Inside the cockpit**, wipers follow the rain and headlights cut through mist. Switch cameras to hear the engine, tires and wind from a different perspective. Nearby blasts rock the body and scatter debris across the hood.
- **Loadouts and controls** now support three saved equipment pairs and custom keyboard and mouse bindings. Press **B**, then **1** to call a 4×4. Press **F** nearby to board.

[Drive at Frost Pass](https://seele1-j.github.io/ashen-front/?lang=en&map=frost&drive=1#drive)　·　[Drive in Valmont](https://seele1-j.github.io/ashen-front/?lang=en&map=valmont&drive=1#drive)　Press **C** for the cockpit and **T** to cycle to a thunderstorm.

**Playing with friends?** Vehicle impacts and cleared obstacles now sync across the room. Older builds cannot join new rooms. Everyone should refresh the page or download the latest build before hosting or joining.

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
- **Offline play** — Download the ZIP, extract it and open `index.html` in your browser. Both maps, textures and both voice tracks are included.
- **Performance** — For a higher frame rate, click the current graphics preset at the top right of the menu and select **Low**.

## Conquest

Blue starts with A and B. Red holds D and E. Flag C starts neutral at Valmont Station or Valley Village. Each flag your team holds earns one point every 3 seconds. Kills count toward personal stats. Reach the score limit first or lead when time runs out to win.

- **Capture** — Step inside a flag's circle. The team with more players inside moves the flag. Equal numbers pause progress. Each player who helps complete a capture earns 150 personal points.
- **Respawn** — Open the map (**M** by default) or wait for the respawn screen. Press **1–5** to select a secure friendly flag or **0** for automatic deployment. If the flag falls, the game picks another spawn.
- **Spectate** — In solo matches, press **O** to follow a bot and **E** to cycle through players near flags. The match keeps running. Press **O** again to return to first person.

## Play with friends

Both maps support **2–8 players**. Bots fill the remaining slots in the 64-player match. Friends can join mid-match.

1. The host selects **Conquest** or **Team Deathmatch**, then chooses a map, match length and weather. Select **Play with friends**, enter a nickname and click **Create room**.
2. Click **Copy invite** and share the link. If you downloaded the game, use the 12-character room code and make sure everyone has the latest build.
3. Friends open the link, enter a nickname, choose Blue to join the host or Red to play against them, then click **Join room**.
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
