# loxisatu

A saturation and distortion plugin, built as a VST3 plugin and a standalone app (Windows x64, v0.1, first milestone).

It adds harmonics to your sound, from a gentle warmth up to heavy clipping and folding. This first version is a single band; the multiband crossover and modulation system are planned next.

## How it works

The signal path is: **Input, then Drive, then the Style (waveshaper), then Level, then dry/wet Mix, then Output.**

- **Drive** pushes the signal harder into the shaper, from 0 to 48 dB.
- **Style** picks the shape of the distortion curve:
  - **Clean tube:** a slightly asymmetric curve that adds even harmonics, with a DC blocker to remove the offset it creates.
  - **Tape:** a smooth tanh curve followed by a soft high-frequency roll-off.
  - **Soft clip:** a gentle rounded limit.
  - **Hard clip:** a flat ceiling.
  - **Foldback:** a wavefolder that reflects the signal back instead of clipping it.
- **Oversampling** (Off, 2x, 4x, 8x, 16x). Distortion creates frequencies above what the sample rate can hold, and those fold back as harsh, inharmonic noise (aliasing). The plugin processes at a higher rate to push that noise out of range, then comes back down. Each style also uses first-order antiderivative anti-aliasing (ADAA), which reduces aliasing a second way.
- **Auto gain** lowers the output as you add drive, so you can compare tones at similar loudness. It is a rough estimate in this version.
- **Mix** blends the dry and processed signals. The dry path is delayed to match the oversampling latency, so they stay in phase. The latency is reported to the host.
- All gain and mix changes are smoothed, so automation does not cause clicks.

The display shows the live transfer curve for the chosen style and drive, and input and output peak meters (clipping is marked).

## Status and limits

- First milestone: one band, five styles. Not yet measured with test tools or tuned by ear; treat the sound as a starting point.
- Planned: a multiband crossover, many more styles, tone and dynamics controls, feedback, a modulation system, linear-phase mode, presets.
- Windows x64 VST3 and standalone only.

## Install

Unzip `loxisatu-win64-vst3.zip` and put the `loxisatu.vst3` folder in `C:\Program Files\Common Files\VST3` (or any folder your DAW scans), then rescan plugins.
