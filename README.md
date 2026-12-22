# Family

Classroom guessing game. Students join at `#join`, the board shows made-up names at `#board`, and the Mr. Mariana view is at `#verify` (Google login).

Setup: put the Firebase web config in `config.js`. Replace `YOUR_EMAIL` in `database.rules.json` with the Google account that runs the game, then paste it into Firebase > Realtime Database > Rules. Real names are readable only by that account.
