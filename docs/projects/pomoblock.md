# PomoBlock

Tap-to-Focus Study Cube: Project Overview

The Tap-to-Focus Study Cube is a small, desk-friendly Pomodoro timer built for students who lose focus whenever they reach for a phone. Instead of opening an app, you simply flip the cube (or press its top button) and a 25-minute study session begins. The cube glows blue while you work, then turns green for a 5-minute break, and finishes with a short, gentle beep.

How it works: A tilt switch, which contains a tiny metal ball, detects when the cube is flipped.

![Tilt Sensor Pinout]([https://drive.google.com/thumbnail?id=1xZTK-XoXHuy0RpI4KtjOPkhRBNg_0tKZ=w800)

An Arduino Nano or Raspberry Pi Pico reads that signal and runs a countdown written with millis(), so the cube still responds to input while the timer runs. A short delay in the code stops accidental desk bumps from resetting your session.

![Arduino Nano]([https://drive.google.com/thumbnail?id=1xZTK-XoXHuy0RpI4KtjOPkhRBNg_0tKZ=w800)

RGB LEDs or NeoPixels show the current mode, and a piezo buzzer signals the end.

The enclosure: A two-piece 3D-printed case has a sturdy base for the electronics and a thin white snap-on lid that diffuses the light evenly, with no glue needed.

Why it matters: It separates studying from your phone, makes the passing of time visible, removes the effort of starting a timer, and builds healthy work-and-rest habits.

What you demonstrate: 3D design, microcontroller programming, basic electronics, and real testing and iteration, all of which Fab Academy reviewers look for.
