# SongBench

**Can you name a song from the same few seconds GPT Astra 6.3 heard?**

[Play the 30-second challenge on X](https://x.com/vivekkmkpinn/status/2135606797704552695) · [Download the demo (2.4 MB)](https://raw.githubusercontent.com/VivekKarmarkar/dance-bench/main/SongBench/SongBench.mp4) · [See all 11 timestamps](SongBench/identification.csv)

Try the video first. It plays four intros and waits until each clip ends to show you the title. The last one lasts **375 milliseconds**.

## Listen for yourself

[Download the ZIP](https://github.com/VivekKarmarkar/dance-bench/archive/refs/heads/main.zip), unzip it, and open `index.html` in your browser. Keep the `SongBench` folder next to it. The player works offline.

Pick a song. The waveform lights up until it reaches the green **Native cue** marker, then the audio stops. Tap the marker to hear that same opening again.

## Where the line comes from

This started with a digital dancer. If a familiar song comes on, when does the dancer know which moves to start? SongBench takes just the listening part of that question and lets you try it.

To test native audio understanding, we gave GPT Astra 6.3 shuffled, unlabeled openings. If it held off on a guess, it heard a longer clip starting at the same point. We recorded its first title before checking the answer. Some songs had come up earlier in the project, so the model still had that context.

The marker shows **how much audio the model heard** when it first named the song correctly. A shorter clip might also have worked. The experiment didn't time how long the model took to respond.

We picked 11 songs the model got right on its first guess with less than four seconds of audio. That selection can't tell you its overall accuracy. The player replays the clips and shows the recorded results without calling a model.
