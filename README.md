# Pac-Man

A self-contained browser Pac-Man clone in plain HTML/CSS/JavaScript — no build step, no dependencies.

## Play

Play it live: https://dustmotebus-maker.github.io/Dust/

Or open `index.html` in a browser, or serve the folder locally:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Controls

- Arrow keys / WASD — move
- P — pause
- On touch devices, an on-screen D-pad appears automatically

## Features

- Procedurally generated, fully-connected maze with a wraparound side tunnel
- Four ghosts (Blinky, Pinky, Inky, Clyde) with distinct chase behaviors and scatter/chase mode switching
- Power pellets that trigger a frightened mode where ghosts can be eaten for escalating bonus points
- Score, lives, level progression (speed increases each level), and a persisted high score (localStorage)
- Mobile-friendly touch controls
- Synthesized sound effects (chomp, power pellet, ghost eaten, death, level complete) via the Web Audio API — no audio files

## Mandolin Tuner

`tuner.html` is a visual chromatic tuner for mandolin (standard G3 D4 A4 E5 tuning). Once deployed it lives at https://dustmotebus-maker.github.io/Dust/tuner.html.

- Listens through the microphone and detects pitch with the YIN algorithm (accurate to well under 1 cent)
- Sunburst needle dial from −50 to +50 cents with a ±3 cent in-tune zone, plus an 8-second pitch trace
- Auto-detects the nearest course, or lock onto one; each course is ticked off once held in tune
- Plays a plucked reference tone for the selected course
- A4 calibration from 430 to 450 Hz
- Runs a simulated string until you switch the microphone on
