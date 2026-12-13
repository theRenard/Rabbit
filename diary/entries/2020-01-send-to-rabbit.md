---
title: "Send to Rabbit"
date: 2020-01-28
summary: "The page learns to pick a color, preview the sequence and publish it to the rabbit over MQTT, and the project gets its README."
tags: ["project", "frontend"]
status: "published"
period:
  from: 2020-01-28
  to: 2020-01-28
commits:
  from: "ef1971f"
  to: "e593257"
  count: 3
reconstructed: true
generated: true
cover: "assets/rabbit-pcb-bare-board.jpg"
---

The last stretch is where everything finally meets. The web app got a color picker, a box that shows the exact message it is about to send, and three buttons: "Empty Sounds", "Preview" and "Send to Rabbit". Preview plays the sequence in the browser. Send publishes it to the same `iot/rabbit` topic the firmware listens to.

![The web app: a grid of numbered sound buttons, a drop area, the JSON message with the chosen color, and the Empty Sounds, Preview and Send to Rabbit buttons.](assets/webapp-sound-board.gif)

The message is built by a computed property, so the little JSON box and the actual payload are never out of sync. Sounds are the list of numbers, and the color picker's rgb string gets its three numbers pulled out with a regex:

```js
code() {
  const MQTTmessage = {};
  if (this.collection.length) {
    MQTTmessage['sound'] = this.collection.map(sound => sound.mp3File);
  }
  if (this.color) {
    MQTTmessage['colors'] = this.color && this.color.match(/\d+/g);
  }
  return JSON.stringify(MQTTmessage, null, '');
},
```

Sending is the shortest function in the whole project. The browser talks to the broker over websockets, using the same host name the rabbit uses, and one line does the job:

```js
const client = mqtt.connect('ws://homebridge:8080');

sendMessageToMQTT() {
  client.publish('iot/rabbit', this.code);
}
```

Because the regex returns strings, the example in the GIF shows the color as `["217","39","39"]`, numbers in quotes. The firmware reads them as numbers anyway, so the rabbit lit up red regardless. I'm guessing the ArduinoJson conversion was forgiving, and I never went back to clean it up.

Then I did the thing I should have done at the start: I recorded it. There is a GIF of the app, and a GIF of the actual rabbit moving its ears, which is the best proof that the whole chain works, from drag and drop to a plastic bunny.

![The rebuilt rabbit on a workbench, with its ears moving.](assets/rabbit-ears-moving.gif)

The README, which had been a stub, was rewritten as a short list of what the project is made of: an ESP8266, NeoPixels, the DFPlayer, EasyEDA, Vue and the Nabaztag itself. It then got the circuit schematic and a photo of the custom board, a bare white PCB with a Wemos mounted on it, labeled for the buttons, the ear motors, the speaker and the neopixels. I assume it was ordered and assembled after drawing the schematic, but the history doesn't say how that went.

![The bare Rabbit v1.0 PCB, white with black labels, with the Wemos D1 mini sitting on its socket and empty spots for the DFPlayer, motor driver and resistors.](assets/rabbit-pcb-bare-board.jpg)

After that, nothing more happens. Maybe the rabbit is finished, maybe it is just napping.
