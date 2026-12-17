# LyricDeck

## Rotary Media & Live Lyrics Display: Project Overview

The Rotary Media & Live Lyrics Display is a desktop gadget that works as both a physical media controller and a live lyrics screen. Turning a knob changes the volume, pressing it plays or pauses, and two mechanical keys skip tracks. A small OLED shows the current lyric line as the song plays.

How it works:

An RP2040 board (Raspberry Pi Pico or XIAO RP2040) connects over a single USB cable and acts as two devices at once. Through USB HID, it sends media commands to your computer. Through USB serial, it receives text back. A Python script on your PC reads the playing song, fetches timed lyrics from a source such as LRCLIB, and sends each line to the display at the right moment. The OLED screen displays the lyrics of the song you are listening to.

<img src="https://drive.google.com/thumbnail?id=1M5O6dHI56BkvQ3rgXH3kO8H_xmABsySg&sz=w1000" alt="Photo" width="400">
<img src="https://drive.google.com/thumbnail?id=1hgCepwHw9HrXlyhfmnYIFB1A-95qs9Xx&sz=w1000" alt="Photo" width="400">


Why it matters: It puts music controls under your hand, so you don't need to switch windows or reach for your phone.

What you demonstrate: Two-way USB communication, CircuitPython firmware, display programming, and precise fit testing of the switch cutouts and the knob.
