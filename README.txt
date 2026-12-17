WOLF GOLF SCOREKEEPER

Files:
- index.html: the app
- manifest.json, sw.js, icon.svg: install/offline support

To use on iPhone:
1. Put all four files on a static HTTPS host (GitHub Pages is a free option).
2. Open the hosted URL in Safari on the iPhone.
3. Tap Share > Add to Home Screen > Add.
4. Launch Wolf Golf from the new home-screen icon.

Scores and player names are stored locally in that iPhone browser. There is no account or server-side score storage. Export a CSV from Leaderboard to keep a copy.

Scoring rules implemented from the supplied spreadsheet:
- Partnered Wolf team win: Wolf and partner +2 each; opponents -2 each.
- Partnered Wolf team loss: Wolf and partner -2 each; opponents +2 each.
- Lone Wolf win: Wolf +3; each other player -1.
- Lone Wolf loss: Wolf -3; each other player +1.
- Tie: everyone 0.

Wolf rotation: Player 1 holes 1,5,9,13,17; Player 2 holes 2,6,10,14,18; Player 3 holes 3,7,11,15; Player 4 holes 4,8,12,16.
