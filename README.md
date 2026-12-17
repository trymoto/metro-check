# Metro Check

Check how steady a metronome really is. Record it ticking in your browser and see how far every beat lands from perfectly even timing. It's one HTML file with no build step and no dependencies.

**[▶ Try it live](https://trymoto.github.io/metro-check/)**

![Metro Check screenshot](docs/screenshot.png)

## Features

- **Record from any audio input.** Press REC, start the metronome during the settle countdown (3–15 s, so a mechanical one can find its swing), and let it tick
- **Per-beat deviation graph** drawn over the take's waveform. The middle line is perfect timing: points above came late, points below came early. Dots are green within ±3 ms, yellow within ±10 ms, red beyond that
- **Stats for every take**:
  - **Accuracy**: RMS distance of the clicks from an even grid at the metronome's own average tempo
  - **Worst beat**
  - **Tempo**: the measured average BPM (a best-fit line through all the clicks)
  - **Jitter**: how much the gap between neighbouring clicks varies
  - **Tick / tock**: how far every second beat sits from the midpoint of its neighbours. A large value on a mechanical metronome means it's out of beat and needs levelling or adjusting
  - **Beats**, with missed beats and ignored off-grid noise
- **Live readout** of beats, tempo and accuracy while you record
- **Copes with real recordings**: tempo that drifts over a long take, room noise between beats, double clicks from a rattling mechanism, a missed tick, or stopping and restarting the metronome
- **Hover** a beat to see its deviation, **click** the graph to play the take from there
- **Load or drop an audio file** to analyze an existing recording
- **Download** each take as a WAV, or its beats as a CSV
- **Takes are kept in your browser** (IndexedDB) and survive a refresh. Nothing gets uploaded anywhere.
- 18 colour themes (Gruvbox in three contrasts, dark and light, plus Catppuccin, Dracula, Everforest, Nord, One Dark, Rosé Pine, Solarized and Tokyo Night, plus green and amber CRT phosphor), shared with Jam Looper, and an apps menu that links to [Jam Looper](https://github.com/trymoto/jam-looper)

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` or `R` | Start recording (settle countdown first) / cancel the countdown / stop |
| `P` | Play / stop the newest take |
| `Esc` | Stop playback, close menus |

## Tips

- Put the mic close to the metronome in a quiet room.
- Record for 30 seconds or more. More beats make the numbers more reliable.
- If quiet clicks are missed, or noise gets counted as clicks, adjust **Sensitivity** under Input & detection. Takes are re-analyzed as you move it.

## How it works

Each click is found with a high-pass filter and a short peak envelope, then timed to the first sample that reaches 30% of its own peak, interpolated to a fraction of a sample. The beat is then tracked click by click with a local tempo, so a metronome that speeds up or slows down keeps the right beat numbers. Around each expected beat the click nearest the expected time wins, and anything between beats is ignored. A least-squares line through (beat number, time) gives the average tempo and the even grid that each click is compared with.

## Running locally

Open `index.html` in a browser. Mic access needs a secure context, so if your browser won't allow it from a `file://` URL, serve the folder instead:

```sh
npx serve .
# or
python -m http.server
```

Then open http://localhost:3000 (or :8000).

The apps menu links to `../jam-looper/`, so it works when both apps sit side by side, as they do on GitHub Pages.

## Browser support

This works in any recent version of Chrome, Edge, Firefox or Safari. It needs the Web Audio API, `getUserMedia` and IndexedDB.

## Contributing

Issues and pull requests are welcome. The whole app lives in `index.html`: the styles, markup and script are all inline.

## License

[MIT](LICENSE)
