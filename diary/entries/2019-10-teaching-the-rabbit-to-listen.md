---
title: "Teaching the rabbit to listen"
date: 2019-10-27
summary: "The firmware stops playing tracks on a timer and starts obeying JSON messages that arrive over WiFi and MQTT."
tags: ["project", "firmware"]
status: "published"
period:
  from: 2019-10-19
  to: 2019-10-27
commits:
  from: "eb32903"
  to: "8ddabf6"
  count: 2
reconstructed: false
generated: true
---

A rabbit that plays the next song every three seconds is a jukebox with ears. I wanted something I could talk to from my laptop, so I tore most of the loop out and went with WiFi and MQTT. The board now asks for WiFi credentials through a WiFiManager portal called "Rabbit", connects to a broker (named `homebridge`, so I guess it lives next to my home automation), and subscribes to a topic called `iot/rabbit`.

The loop became almost embarrassingly small: if MQTT is not connected, try again every five seconds; otherwise let the client do its thing. All the real action moved into a callback:

```cpp
void MQTTcallback(char* topic, byte* payload, unsigned int length) {
  deserializeJson(MQTTSubPayload, payload, length);

  driver.motorAForward();
  driver.motorBForward();

  if (MQTTSubPayload.containsKey("sound")) {
    JsonArray array = MQTTSubPayload["sound"].as<JsonArray>();
    for(JsonVariant v : array) {
      // ...light up the pixels...
      myDFPlayer.play(v.as<int>());
      // ...wait for the track to finish...
    }
  }
```

The message is a list of track numbers. For each one the rabbit lights up, plays the sound, and waits until the player says it's done. Waiting for it was the ugly part: I poll the player state in a loop with a 300 ms delay, hoping for the right magic numbers (`529`, `513`, `512`) and bailing out when the type is `11`. I will not pretend I fully understood those numbers; they are what worked.

I also saved an example message so future me remembers the format:

```json
{
  "sound": [1, 2, 3, 5, 6],
  "left_ear": { "forward": 3 },
  "right_ear": { "forward": 3 },
  "lights": { "blue": 3 }
}
```

Fun fact: the code only ever looks at `sound` (and, soon, `colors`). The ears and the lights are in the example as a wish list, and the motors simply run forward for the whole message and then stop. Ambition first, implementation later.

Speaking of colors: at first every track made the pixels flash random colors, because why not. Then I added an optional `colors` entry with three numbers, red, green and blue, and if it's there the whole strip uses that color instead of the random rainbow. Small change, but it opened the door for the web page to pick a color later.

```cpp
if (MQTTSubPayload.containsKey("colors")) {
  JsonArray colors = MQTTSubPayload["colors"].as<JsonArray>();
  color = RgbColor(colors[0], colors[1], colors[2]);
} else {
  color = RgbColor(random(255), random(255), random(255));
}
```

Now the rabbit could be commanded. All I needed was something nicer than typing JSON by hand.
