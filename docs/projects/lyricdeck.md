# LyricDeck

## Rotary Media & Live Lyrics Display: Project Overview

The Rotary Media & Live Lyrics Display is a desktop gadget that works as both a physical media controller and a live lyrics screen. Turning a knob changes the volume, pressing it plays or pauses, and two mechanical keys skip tracks. A small OLED shows the current lyric line as the song plays.

How it works:

An RP2040 board (Raspberry Pi Pico or XIAO RP2040) connects over a single USB cable and acts as two devices at once. Through USB HID, it sends media commands to your computer. Through USB serial, it receives text back. A Python script on your PC reads the playing song, fetches timed lyrics from a source such as LRCLIB, and sends each line to the display at the right moment. The OLED screen displays the lyrics of the song you are listening to.

<img src="https://drive.google.com/thumbnail?id=1M5O6dHI56BkvQ3rgXH3kO8H_xmABsySg&sz=w1000" alt="Photo" width="400">
<img src="https://drive.google.com/thumbnail?id=1hgCepwHw9HrXlyhfmnYIFB1A-95qs9Xx&sz=w1000" alt="Photo" width="400">

This is the rough sketch I made for the project:

<img src="https://drive.google.com/thumbnail?id=1_l8PSCsL20Cm4FZvjjCoqmVgMxO8EuJd&sz=w1000" alt="Photo" width="400">

## 3D Designs:

<a href="https://www.tinkercad.com/things/hcwuCQRmR8n-prject21" target="_blank">View Tinkercad Design</a> 


<a href="https://www.tinkercad.com/things/jExGZHjdV8C-project22" target="_blank">View Tinkercad Design</a>

## Circuit:


[Watch Video](https://drive.google.com/file/d/1DjvdToAnle-Pz38HtN5pGcITS4cdG9m4/view?usp=sharing)



## Why it matters?:


Music controls stay under your hand. Most people adjust music by switching windows, finding the player, and clicking a tiny slider. The knob and keys give you volume, play/pause, and track skipping through physical controls you can use without looking, even while you're typing, coding, or studying.

It keeps you out of your phone. Reaching for a phone to change a song often leads to notifications, messages, and social media. Dedicated controls on your desk let you change tracks without ever picking it up, which protects your focus.

Lyrics appear without a distraction. Normally, reading lyrics means opening a browser tab or an app and scrolling. The display shows the current line right beside your work, in sync with the song, so you can follow along at a glance.

## What I demonstrate;


Two way USB communication: my Raspberry Pi Pico (or XIAO RP2040) acts as two devices over a single USB cable. It's a USB HID device which sends volume, play/pause and track skip commands to the PC. It also receives lyric lines from a Python script via USB serial (PySerial on the PC end, usb_cdc.data on the board end). I've got both ways working in tandem without one blocking the other.


CircuitPython firmware: I've got a loop that reads the EC11 rotary encoder and the two key switches (using the internal pull-up resistors so no extra parts are required). Every turn, press and tap is translated into the appropriate media command and we're still listening for any incoming text.


Display programming: I program a 1.3" OLED over I2C to draw each lyric line as it comes in. I've got word wrapping code so long lines don't run off the edge and skip/scrub code to keep the lyrics in time with the song.
Precise fit testing: I print and laser cut the test strips for the 14 mm x 14 mm switch cutouts in the acrylic top plate and for the D shaft hole in my 3d printed knob. I tweak the sizes until the parts fit together tightly without any glue.
