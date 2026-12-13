[简体中文](./README.md)　/　**English**

# Ashen Front

**[Play in English](https://seele1-j.github.io/ashen-front/?lang=en)**　·　[Frost Pass](https://seele1-j.github.io/ashen-front/?lang=en&map=frost)　·　[Old Town Tour](https://seele1-j.github.io/ashen-front/?lang=en#tour)　·　[Download ZIP](https://github.com/seele1-j/ashen-front/archive/refs/heads/main.zip)

Fight through the ruins of Valmont and up to the snowline at Frost Pass. Invite friends to a 32v32 Team Deathmatch, lead your squad through the solo campaign, or set the weather to rain and take a quiet walk in the mountains.

[![A squad crosses Valmont Station in the glow of an explosion. In-engine scene. Click to play in English.](./preview-en.jpg)](https://seele1-j.github.io/ashen-front/?lang=en)

## Getting started

Open the game in desktop Chrome or Edge, choose a map and mode, then click **Deploy**. The initial download is about 24 MB. You'll need a keyboard, a mouse and a browser with hardware acceleration and WebGL 2 enabled.

No account is required. Solo modes work offline. Playing with friends requires a network connection.

- **Language** — Select **English** or **简体中文** at the top right of the main or pause menu. The interface, subtitles and squad voices switch together without restarting the match.
- **Offline play** — Download the ZIP, extract it and open `index.html` in your browser. Both maps, textures and both voice tracks are included.
- **Performance** — For a higher frame rate, click the current graphics preset at the top right of the menu and select **Low**.

## Play with friends

Both maps support **2–8 players**. Bots fill the remaining slots in the 64-player match. Friends can join mid-match.

1. The host chooses a map, match length and weather in the main menu. Select **Play with friends**, enter a nickname and click **Create room**.
2. Click **Copy invite** and share the link. If you downloaded the game, use the 12-character room code and make sure everyone has the latest build.
3. Friends open the link, enter a nickname, choose Blue to join the host or Red to play against them, then click **Join room**.
4. The host clicks **Start match**. Friends click **Deploy**. To invite someone during a match, press Esc and open **Room & invites**.

Menus leave the match running. The host should keep the game tab visible. The room closes when the host leaves. Online rooms use public [PeerJS](https://peerjs.com/) services. Direct connections may reveal your public IP to other players, so share invites only with people you trust.

## Default controls

| Action | Keys |
| --- | --- |
| Move, look around | WASD, mouse |
| Sprint, jump or vault | Shift, Space |
| Crouch, slide, go prone | Ctrl, Ctrl while sprinting, Z |
| Lean left or right | Q / E |
| Fire, aim, reload | Left click, right click, R |
| Switch weapons | 1–7 or mouse wheel |
| Rally squad, map, scoreboard | X, G, Tab |
| Change weather, fullscreen, open menu | T, F, Esc or P |

Press **3** to try Far Star, which fires once per click. A click in the final 0.2 seconds of the cooldown queues one follow-up. Toggling the scope keeps the timer running. Try **6** and **7** for two hidden surprises.

## Credits

Ashen Front uses [Three.js](https://threejs.org/) for rendering. The game includes its MIT license. [Poly Haven](https://polyhaven.com/license) provides the sky and textures under CC0. The White Dragon character uses artwork supplied by its creator. Windows speech synthesis provides the English and Mandarin squad voices.
