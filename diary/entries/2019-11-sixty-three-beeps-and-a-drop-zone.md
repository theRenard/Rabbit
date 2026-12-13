---
title: "Sixty-three beeps and a drop zone"
date: 2019-11-05
summary: "A Vue app appears: a grid of sounds to click, drag and chain into a sequence."
tags: ["project", "frontend"]
status: "published"
period:
  from: 2019-11-02
  to: 2019-11-05
commits:
  from: "8fa33ac"
  to: "64a95d2"
  count: 3
reconstructed: false
generated: true
---

Typing sound numbers into JSON gets old fast, so I started a Vue app. It's called `emotions`, which I think is a very generous name for a page full of beeps. It began as the stock Vue CLI template, `HelloWorld` component included.

The first real component is `Sound`: a little square with a number in it. Click it and you hear the sound. The file name is built by padding the number to four digits, and the same files from the firmware now live in the app's `public/sounds` folder, so the browser and the rabbit play exactly the same tracks.

```js
const trimNumber = number => `000${number}`.slice(-4);

created() {
  const audioFile = `${publicPath}sounds/${trimNumber(this.mp3File)}.mp3`;
  this.audio = new Audio(audioFile);
},
```

The app then just loops from 1 to 63 and draws a button for each. Which means that button 47 is there too, happily trying to play a text file. Nobody has complained, mainly because nobody else uses this.

I left a stray `console.log` of the audio path in there with an eslint-disable comment above it, which is the coding equivalent of putting a sticky note on the check-engine light.

Next came the part I actually wanted: building a sequence. Sounds became draggable, and a new component, `SoundCollection`, became a black rectangle you can drop them onto. The drop handler reads the sound number from the drag data and pushes it onto a list, with a timestamp as the key so duplicates don't confuse Vue.

```js
drop() {
  const data = event.dataTransfer.getData("fileNumber");
  this.collection.push({
    mp3File: Number(data),
    key: new Date().getTime(),
  });
},
```

Looking at it now, that `drop()` uses a global `event` instead of a parameter. It worked in my browser, so it stayed that way for a while. Later I fixed it, which is the sort of thing I only notice when I'm writing a diary.

Clicking the black rectangle plays the whole collection, one sound after another, using a promise chain with a half-second `setTimeout` between steps. I'm fairly sure that `.then(setTimeout(...))` doesn't do what it looks like (it passes the timer's result to `.then`, not a function), so the pause is probably working more by luck than design. The sounds played in order anyway, and I took the win.

I had a page that could build a sequence. It still couldn't talk to the rabbit.
