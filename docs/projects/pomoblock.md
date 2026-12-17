# PomoBlock

Tap-to-Focus Study Cube: Project Overview

The Tap-to-Focus Study Cube is a small, desk based Pomodoro timer designed for the student who just can't focus when they go to pick up their phone. Rather than open an app you just flip the cube (or press the top button) and a 25 minute study session is underway. It's blue while you're working, turns green for your 5 minute break and finishes with a little chime.

How it works: A tilt switch, which contains a tiny metal ball, detects when the cube is flipped.

<img src="https://drive.google.com/thumbnail?id=11UQbgPP5xThO8H1EockFGtju2UhZUbw6&sz=w1000" alt="Tilt Sensor Pinout" width="400">

An Arduino Nano or Raspberry Pi Pico reads that signal and runs a countdown written with millis(), so the cube still responds to input while the timer runs. A short delay in the code stops accidental desk bumps from resetting your session.

<img src="https://drive.google.com/thumbnail?id=1WuO05c-A2SzRL9v_w57lzhmXSZxUg8nw&sz=w1000" alt="Photo" width="400">0)

RGB LEDs or NeoPixels show the current mode, and a piezo buzzer signals the end.

<img src="https://drive.google.com/thumbnail?id=11UQbgPP5xThO8H1EockFGtju2UhZUbw6&sz=w1000" alt="Tilt Sensor Pinout" width="400">

This is the rough sketch I made for the project:

<img src="https://drive.google.com/thumbnail?id=1EaafSRKSv64j4AorF9zWnHd495CgekuX&sz=w1000" alt="Photo" width="400">



The enclosure: A two-piece 3D-printed case has a sturdy base for the electronics and a thin white snap-on lid that diffuses the light evenly, with no glue needed.

[View Tinkercad Design(Top)](https://www.tinkercad.com/things/3EUDijCDFhf-project1top)

[View Tinkercad Design (Bottom)](https://www.tinkercad.com/things/fIyEjIgSl93-project1bottom)

The circuit: 

Why it matters: It separates studying from your phone, makes the passing of time visible, removes the effort of starting a timer, and builds healthy work-and-rest habits.

What you demonstrate: 3D design, microcontroller programming, basic electronics, and real testing and iteration, all of which Fab Academy reviewers look for.
