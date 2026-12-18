# HydroSense Mini

## Smart Desktop Mini-Humidifier: Project Overview

The Smart Desktop Mini-Humidifier is a small, automatic humidifier for dry study rooms and winter weather. Instead of a simple on/off switch, it measures the room's humidity and decides for itself when to produce mist.

How it works:
A humidity sensor (SHT31 or DHT22) reads the air. When humidity drops below about 45%, the microcontroller (ESP32, Pico, or Arduino Nano) switches on a 5V ultrasonic mist maker through a MOSFET, since the board's pins can't power it directly. Once humidity passes roughly 52–55%, it switches off. This gap between the on and off points, called hysteresis, stops the mister from flickering rapidly.

(SHT31)

<img src="https://drive.google.com/thumbnail?id=1ycauI_AsWVadI3w-IdGMfqiMoVs_7O8i&sz=w1000" alt="Photo" width="400">

DIY desktop mini humidifier ultrasonic mist maker

<img src="https://drive.google.com/thumbnail?id=1xtQ9nIkcDsc_VuNpT5uPlTwcAVkWsSna&sz=w1000" alt="Photo" width="400">

Mini-Float-Switch-Water-Level-Liquid-Level-SwitchSafety:

<img src="https://drive.google.com/thumbnail?id=10D-CdpExFj0SSQll7FxuwZ2TL3k895Pi&sz=w1000" alt="Photo" width="400">

## 3D designs

[View Tinkercad Design](https://www.tinkercad.com/things/d9iQo5cbREb-project33)

[View Tinkercad Design](https://www.tinkercad.com/things/9kKtTRdZhqC-project34)

[View Tinkercad Design](https://www.tinkercad.com/things/9WHhqeC8Lqc-project32)

[View Tinkercad Design](https://www.tinkercad.com/things/1i7oN9wtRDt-project31)

## CIRCUIT

[Watch Video](https://drive.google.com/file/d/1kF7AoIyNzx3Nu8PQYJaqEt0hSdCZY-L7/view?usp=sharing)


## Why it matters:


Dry air affects your body. In heated rooms or during winter, indoor humidity often falls well below the comfortable range of roughly 40–60%. Dry air can cause dry skin, chapped lips, irritated eyes, and a scratchy throat. Keeping the room in range makes long hours at a desk more comfortable.


It supports focus during study. Discomfort is a quiet distraction. Dry eyes, a sore throat, or a stuffy feeling pull attention away from your work. A steadier environment helps you stay on task for longer.


It works automatically. Most small humidifiers run until the water is gone, or you have to guess when to switch them on and off. Here, the sensor checks the air continuously, so the device runs only when needed. You don't have to think about it.


Closed-loop control. My humidifier senses the room, decides, acts, and then senses again to check the result. Instead of a timer or a manual switch, my code compares the measured humidity against a target and switches the mist maker accordingly. I will log humidity over time and plot how it rises when the mister turns on and drifts down when it turns off. I also use hysteresis (for example, on below 45% and off above 52%) so the mister doesn't flicker rapidly.

What I demonstrate:

Embedded programming and electronics. I read an I2C sensor, drive the mist maker through a MOSFET because the microcontroller pins can't supply enough current, and handle inputs such as the float switch and mode button. Documenting why I needed a MOSFET or relay shows that I understand power and switching, not just wiring.

Waterproof fabrication. Printing a watertight tank is harder than it looks, because water can seep between layer lines. I will compare a v1 and v2 tank, showing changes such as thicker walls (3-4 perimeters), PETG instead of PLA, a higher extrusion multiplier, or an internal sealant. An overnight leak test on a paper towel gives me simple, convincing evidence.

Molding and casting. I cast a silicone gasket for the lid, which applies the molding and casting process directly. I will show my 3D-printed mold, the silicone mixing and curing steps, and how well the finished gasket seals. Photos of any failed cast and how I fixed it will make my iteration clear.
