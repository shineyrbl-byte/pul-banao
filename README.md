# Pul Banao

Build a bridge, send a badly overloaded truck across, and see which beam gives up.

**Play it: https://shineyrbl-byte.github.io/pul-banao/**

![Pul Banao](screenshot.png)

## How to play

Drag from dot to dot to place road, bamboo, steel and rope. Road has to reach from side to side. Then press “Send it across”. Green beams are happy and red beams are close to breaking. Six bridges, each with a budget.

## How it works

The game works out the force in every beam with the direct stiffness method, the same idea that real structural programs use. Long thin beams buckle when they are pushed, and ropes only pull. When something snaps, the pieces fall as weights joined by sticks. The tests hold one working answer for each bridge.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
