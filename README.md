# Rhythm Games

Small one- or two-button games for practising rhythm. The first page lets you choose a game.

**Play it:** https://ymkim92.github.io/rhythm_games/

| Game | File | Language |
| --- | --- | --- |
| Moon Rabbit (달토끼 떡방아) | `moon-rabbit.html` | English / 한국어 |
| 10-beat metronome | `metronome.html` | English / 한국어 |
| Boom Clap (쿵짝) | `kungjjak.html` | English / 한국어 |

Every page has a language button. Your choice is remembered.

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
   than your average, down means slower, green means even (within 5%). It also shows your
   start and end tempo, and names a tap that was early or late.
4. Untick *Keep clicking while I tap* to practise keeping the beat on your own.

## Boom Clap

Choose a song file (mp3, wav, ogg...) and the game makes the notes for you, in
three levels. There is a demo song to try first. The song stays in your browser;
it is not uploaded.

- **2 buttons:** `F` for the red Boom (low sounds), `J` for the blue Clap (high
  sounds). On a phone, tap the left or right side.
- **1 button:** the **spacebar**, or tap anywhere.
- **Fix sound delay** measures the delay of your speaker or earphones. Do it again
  when you change earphones.
- **Save chart** downloads the notes as JSON (`t` in ms, `btn` 0 or 1). To use it
  again, choose the song and the JSON file together.

Songs with clear drums work best.

## Adding a game

Each game is one HTML file. No build step, no dependencies (except Google Fonts).
Add the file, then add a card and its text to `index.html`.
