---
title: "Giving a dead rabbit a new brain"
date: 2019-09-29
summary: "A broken Nabaztag gets an ESP8266, a sound player and a pile of beeps."
tags: ["project", "hardware"]
status: "published"
period:
  from: 2019-08-21
  to: 2019-09-29
commits:
  from: "ea1d82b"
  to: "bd5c03e"
  count: 2
reconstructed: true
generated: true
cover: "assets/rabbit-pcb-bare-board.jpg"
---

I have a Nabaztag that doesn't work anymore. Rather than throw it away, I decided to keep the shell and replace everything inside. The plan, judging by the circuit I drew: a Wemos D1 mini (an ESP8266) as the brain, a DFPlayer Mini to play mp3 files from an SD card, a DRV8833 to move the two ears, a strip of NeoPixels for the lights, and a button on the head.

![Schematic of Rabbit 2.0: ESP8266 board wired to a DFPlayer Mini, a DRV8833 motor driver, ear connectors, neopixels, button, volume and power.](assets/rabbit-circuit-schematic.png)

The first thing I saved was a single `main.cpp` that is basically every example sketch of every library, glued together. Three buttons polled in the loop, a DFPlayer that plays the next track every three seconds whether you like it or not, motors spinning forward forever, and a huge heap of commented-out NeoPixel code that I clearly could not bring myself to delete. Very professional.

```cpp
if (millis() - timer > 3000) {
  timer = millis();
  myDFPlayer.next();  //Play next mp3 every 3 second.
}

if (myDFPlayer.available()) {
  printDetail(myDFPlayer.readType(), myDFPlayer.read());
}

driver.motorAForward();
driver.motorBForward();
```

Then came the cleanup. The magic pin numbers got proper names, so `D5` stopped being a mystery and became `PIN_MOTOR_RIGHT_1`. I also left myself some honest notes next to the buttons, which tell the story of the hardware better than I could:

```cpp
Switch headButton = Switch(PIN_HEAD_BUTTON, INPUT_PULLUP, LOW); // not working (inverted GND VCC on board)
Switch leftMotorOpto = Switch(PIN_MOTOR_LEFT_OPTO, INPUT, HIGH); // now working (broken lcd)
```

So: GND and VCC swapped on the board for the head button, and I'm guessing the second comment was meant to say "not working" too, since it blames a broken something. The first version of the board had its share of surprises, apparently.

The same save also brought in the sound files, 63 little mp3 beeps and boops numbered `0001` to `0063`. They come with a text file saying they are a free digital sound effects set by Kenney, who asks for a credit that "would be nice but is not mandatory", so: thanks, Kenney. And here is my favorite detail: track 47 is not an mp3. It is that very credits text, sitting in the middle of the sounds as `0047.txt`. The rabbit will never say "forty-seven". The sound pack is still the one that ended up in the web app.

At this point the rabbit had a brain, a voice, and absolutely nothing to say.
