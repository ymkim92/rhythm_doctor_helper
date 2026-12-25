# Rhythm Doctor helper

Small one-button games for practising rhythm. The first page lets you choose a game.

**Play it:** https://ymkim92.github.io/rhythm_doctor_helper/

| Game | File | Language |
| --- | --- | --- |
| Moon Rabbit (달토끼 떡방아) | `moon-rabbit.html` | English / 한국어 |
| 10-beat metronome | `metronome.html` | English |

The language button is on the first page and in Moon Rabbit. Your choice is remembered.

## Moon Rabbit

Press the **spacebar** (or tap anywhere) at the moment a rice cake lands in the
bowl. There are three songs and a slow mode with no score. You can change the
speed and the judgement. If you are always early or late (for example with
Bluetooth earphones), use **Sound delay**.

## 10-beat metronome

It was made to help with the "tap 10 times at a steady pace" extra game in
Rhythm Doctor's basement.

1. Pick a tempo (BPM) and press **Start metronome**. The 10 bars light up with the click.
2. Feel a few beats, then press the **spacebar** (or **Tap**) 10 times.
3. See the result: 9 bars, one for each gap between two taps. Up means faster
   than your average, down means slower, green means even. It also shows your
   start and end tempo, and names a tap that was early or late.
4. Use the **Judgement** slider to make it stricter (Tight) or easier (Loose).
5. Untick *Keep clicking while I tap* to practise keeping the beat on your own.

## Adding a game

Each game is one HTML file. No build step, no dependencies (except Google Fonts).
Add the file, then add a card and its text to `index.html`.
