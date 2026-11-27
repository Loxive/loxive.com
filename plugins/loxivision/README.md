# loxivision

A spectrogram and true-waveform analyser, built as a VST3 plugin and a standalone app (Windows x64, v0.1, early build).

It listens to your track and draws two views on one shared time axis: a spectrogram on top (frequency over time) and the real waveform below. The audio passes through untouched, so loxivision adds no latency and no sound of its own.

## How it works

1. **Audio in, audio out.** The plugin copies a mono mix of the signal into a lock-free buffer and returns the audio unchanged. Nothing heavy runs on the audio thread.
2. **Analysis thread.** A background thread runs a Blackman-Harris windowed FFT once every 1024 samples and turns each result into 768 log-spaced frequency rows (20 Hz to 20 kHz). Three FFT modes trade time against frequency detail:
   - **Transient** (1024 points): sharp in time, good for drums.
   - **All-round** (4096 points): the default balance.
   - **Harmonic** (16384 points): sharp in frequency, good for bass and tonal material.
3. **True waveform.** Alongside each spectrogram column the thread records the minimum and maximum sample value of every 32-sample slice, so the waveform view keeps real detail when you zoom in.
4. **Drawing.** The interface reads the newest results 60 times a second and paints the spectrogram through a colour map (Cyber, Viridis, Magma, Inferno, Plasma, Grayscale, Ice) with adjustable dB floor and ceiling, frequency range and a tilt control (Bias) that lifts the high end.

## Loop-locked display (default)

The display is tied to the song, not to the clock. Everything is stored by its position inside a loop of 1, 2, 4 or 8 bars (4 by default). When a host such as Ableton Live is playing, the playhead follows the host's own position, so each pass writes into the same spot and only overwrites what it re-draws. Nothing slides, so you can scroll or zoom to any part of the loop and it stays put. Use **Anchor** to choose which bar (1 to 4) the loop starts on. With no host tempo (standalone) it uses the **BPM** slider.

## Controls

| Action | How |
| --- | --- |
| Scroll through the loop | Mouse wheel, drag, or the scrollbar |
| Zoom time | Ctrl + wheel (around the cursor) |
| Zoom waveform height | Alt + wheel over the waveform |
| Reset zoom | Double-click |
| Resize or hide a view | Drag the middle bar; drag it fully up or down to hide a view |
| Inspect | Hover to see frequency, note name and cents, and the bar.beat position |
| Hold the picture | Freeze |

The window resizes freely from 500x320 up.

## Status and limits

- Early version. Analysis, display and loop-locking are working; it has not been through a formal plugin validation yet.
- Columns are 1024 samples wide (about 21 ms at 48 kHz). For fine timing, use the waveform, which has 32-sample detail.
- Windows x64 VST3 and standalone only. No macOS, AU or AAX builds yet.

## Install

Unzip `loxivision-win64-vst3.zip` and put the `loxivision.vst3` folder in `C:\Program Files\Common Files\VST3` (or any folder your DAW scans), then rescan plugins.
