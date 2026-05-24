# HomeGame Project Instructions

## Project Overview
This is a simple 2D "Cozy Pet/Island Simulator" game built as a fun and educational coding project to do with kids. The child acts as the "art director," designing custom transparent PNG assets for the game.

## Tech Stack & Architecture
* **Strict Vanilla:** Pure HTML5 Canvas, Vanilla JavaScript, and standard CSS. **DO NOT** use any external frameworks or libraries.
* **Single File Setup:** HTML, CSS, and JS are combined into a single, self-contained `index.html` file to keep the project simple for learning.
* **Coding Style:** Code MUST be clean, heavily commented, and easy to explain to kids. Keep logic straightforward and intuitive.

## Game Mechanics
* **Grid System:** Map layout based on a 2D grid system (e.g., 32x32 pixel tiles).
* **Movement:** The player character moves up, down, left, and right using WASD or Arrow keys.
* **Interactions:** "Item" sprites scattered on the ground that disappear (get "picked up" into an inventory) when the player walks over them.

## Assets & Deployment Requirements
* **Asset Location:** All custom PNG images are stored in the `./assets/` folder.
* **Deployment:** The project is intended for web deployment via GitHub Pages or Netlify.
* **Asset Loading Rules:** 
  1. Image loading paths in the JavaScript must be structured cleanly to support relative hosting paths.
  2. **Mandatory Fallbacks:** You must include a graceful fallback rendering mechanism. If any image fails to load or resolves to a 404, the canvas rendering must catch the error and fallback to drawing colored rectangles/shapes so the game stays fully playable.