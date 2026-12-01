# Snowball Toss

A multiplayer two-screen game: the computer shows the targets, and up to four phones join as color-coded snowball controllers with matching ball sprites. The board uses `public/game-background.png`, and `public/penguin-walk-sprites.png` animates the penguin as it walks across the snow and flips direction at each edge. Players can hit the penguin or one of five airborne `public/air-target.png` bullseyes. All airborne targets relocate every five seconds; any hit target briefly explodes before reappearing. The first player to reach 100 points wins and ends the round.

The computer game board is compact by default so the room code and QR code remain visible. Use **Fullscreen** to expand the game board; the QR and room information are hidden until fullscreen is exited.

## Run it locally

1. Install Node.js if it is not already installed.
2. From this folder, run `node server.js` (or `npm start`).
3. Open one of the `http://...` LAN addresses printed by the server on the computer.
4. On the computer, choose **I'm on the computer**. On each phone, open that same address and choose **I'm on the phone**.
5. Enter the room code shown under the computer's target, or scan its QR code. Each phone gets a color in join order: red, blue, green, then yellow.
6. On each phone, drag from the snowball at the bottom toward the walking penguin or any airborne bullseye and release. The computer shows each player's score separately; the first player to 100 points wins.

The room is held in server memory and lasts until the server stops.

## Deploy to Render

The included `render.yaml` configures a free Render web service. To deploy:

1. Push this project to a GitHub repository.
2. In Render, choose **New → Blueprint**, connect that repository, and deploy the `render.yaml` blueprint.
3. Open the Render URL on the computer and start a game.
4. Scan the QR code under the target with each phone camera. Phones join that game automatically; the room code is also available for manual joining. Up to four phones can play, each with a separate score.

Both devices need an internet connection, but they do not need to be on the same Wi-Fi. Room state is kept in server memory, so a service restart ends active games.
