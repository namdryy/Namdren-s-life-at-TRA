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

[Watch the Circuit Video](https://drive.google.com/file/d/11bywrCaeOiij0t2iVlCgIBBpqynDdvkx/view?usp=drive_link)


<img src="https://drive.google.com/thumbnail?id=16KQGDaPCOnnupi0xfTbXtJCkD4xCIZiB&sz=w1000" alt="Photo" width="400">

I built the Tap-to-Focus Study Cube because I noticed that my phone was the biggest obstacle to my own studying. Every time I used it as a timer, I ended up checking a notification and losing twenty minutes. A physical cube separates my study time from my phone completely. I only have to tap or tilt it to begin, so there is no app to open and no screen to distract me. A glowing blue LED shows that I'm in a focus session, and a green one shows that I'm on my five-minute break, so I can see how much of my work-and-rest rhythm has passed without looking at a clock. Because starting is so easy, I'm far more likely to actually begin, and over time the cube helps me build a healthy habit of working in 25-minute blocks and resting properly in between.

What I demonstrate:

3D design: I design a two-piece 3D-printed case with a snap-fit white diffuser lid, so the LEDs glow evenly and the cube can be opened for repairs.

Microcontroller programming: I program an Arduino Nano or Raspberry Pi Pico to run the 25-minute countdown using millis(), and I add a one-second delay so accidental bumps on my desk don't trigger a session.


Basic electronics: I wire a tilt switch or large button, an RGB LED or a few NeoPixels, and a piezo buzzer that beeps when the session ends.
Testing and iteration: I test the cube in real study sessions, find what doesn't work, such as false triggers or a dim light, and improve the design, code, and wiring until it works reliably.
