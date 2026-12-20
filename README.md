# Santa's Sleigh Run for Syncd

A Christmas game to play together in a [Syncd](https://syncd.chat) room. Click **Games** in a room and pick it, or paste
`https://github.com/kyleboas/syncd-santa` into the room's link box.

Opened on its own at https://kyleboas.github.io/syncd-santa/ it plays solo.

Santa has 60 seconds to deliver as many presents as he can. Tap, click or press Space to drop a present; drag or use
the arrow keys to fly up and down. A delivery is 10 points, a streak adds 5 more each time, and a high drop is +5.
Everyone in the room flies over the same town, and the room votes on the next night: Calm night, Snowstorm or Rush hour.

- `index.html`: the game
- `syncd-game.js`: talks to the Syncd room (the Syncd games API)
- `syncd-ui.css`: the Syncd UI kit (from ui.kyleboas.com/syncdchat)

No build step: GitHub Pages serves these files as they are.

[MIT licence](LICENSE) · Copyright © 2026 Kyle Boas
