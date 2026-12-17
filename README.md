# Forest Crawler

A pseudo-3D forest walk in a single HTML file. Open `index.html` in a browser.

- Hold the **Forward** button (or `W`, `↑`, `Space`) to walk along forest paths.
- At crossroads (marked by signposts) tap **Left** / **Right** (or `←` / `→`, `A` / `D`) to turn; press Forward while stopped at a crossroads to go straight on.
- Sprites (pines, oaks, birches, dead trees, rocks, mossy boulders, fallen logs, stumps, bushes, ferns, mushrooms, grass and flowers) are painted procedurally and scaled by distance from the player.
- Distant mountains, hills and a far tree line sit on the horizon, with distance fog blending everything into the haze.
- Signposts point to a walled **city** (cobbled streets, houses, a plaza with fountain, market and church, townsfolk) and a **castle** (moat, drawbridge, drum towers, keep, flags, guards). Both can be walked through. The first crossroads always offers both; more appear further on.
- Houses, walls and towers are drawn as simple flat-shaded 3D shapes; everything else is scaled 2D sprites.
- Paths follow a hidden 100 m grid, so they only meet at crossroads. Straight runs and bends need no input; dead ends let you turn back with Forward.
