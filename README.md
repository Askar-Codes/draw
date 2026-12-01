# 3D Basketball Tactics

A simple 3D basketball court in the browser. You can watch a play, or draw your own.

Built with plain HTML, JavaScript and Three.js  No install needed.

## How to run

1. Download `index.html`.
2. Open it in a modern browser (Chrome, Firefox, Edge).
3. You need internet, because Three.js loads from a CDN.

## Controls

- **Left mouse drag** – rotate the camera
- **Mouse wheel** – zoom
- **Right mouse drag** – move the camera
- **Space** – play / pause
- **R** – restart the play

## Features

- **Tactics** – watch a ready-made play (Pick and Roll, Option 1) with 5 offense and 5 defense players. Use the timeline slider and speed buttons (0.5×, 1×, 2×).
- **Shot Chart** – turn on court zones and hover over them to see their names.
- **Draw mode** – make your own play:
  - Add up to 5 offense and 5 defense players.
  - Move players by dragging them.
  - Pick who has the ball.
  - Draw a path with the pencil. Double-click to set a shot point (for the player with the ball) or a screen point (for any other player).
  - Erase players or lines with the eraser.
  - Switch between top view and 3D view.
  - Press **ACTION** to play your drawing. When a player sets a screen, the nearest teammate waits and then runs after the screen.

## Project structure

Everything is in one file: court, players, ball, animation engine and UI.
