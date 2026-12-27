# AwazMechanic — Engine Sound Analyser (Demo)

A browser demo that listens to an engine sound and gives a rule-based hint about common faults: belt squeal, knocking, misfire, or normal idle. Built for drivers and workshop learners in Pakistan, with an Urdu/English interface.

> **Honest limits:** This is a demo, **not a trained machine-learning model and not a diagnosis**. It uses simple hand-written rules on sound features. A real fault can only be confirmed by a qualified mechanic inspecting the vehicle.

## Problem

Drivers often hear a new engine noise and have no idea whether it is harmless or serious. A phone microphone plus basic signal processing can already separate some classic sound signatures — a sustained high-pitch squeal looks very different from rhythmic low thumps — and can teach users what to listen for before visiting a workshop.

## Features

- **Three input routes**
  - Record live with the microphone (`getUserMedia` + Web Audio API)
  - Upload an audio file (mp3 / wav / m4a / ogg), decoded and analysed in the browser
  - Built-in **synthetic sample sounds** generated with Web Audio oscillators/noise shaping — belt squeal, knocking, misfire and normal idle — so the demo works with no car nearby
- **Live visualisation:** waveform and frequency-spectrum canvases while sound plays or records
- **Measured spectral features** (FFT via `AnalyserNode`, averaged over the clip):
  - Dominant frequency
  - Spectral centroid
  - High-frequency energy ratio (> 2.5 kHz)
  - Zero-crossing rate
  - Loudness (RMS)
  - Pulse rate and rhythm regularity (amplitude-modulation / peak-interval analysis — this is what separates regular knocking thumps from an irregular misfire)
- **Rule-based classifier** with relative confidence bars for the four classes and a plain-language explanation
- **Urdu/English toggle** with correct right-to-left layout for Urdu
- **Private by design:** audio is analysed locally; nothing is uploaded or stored
- Graceful handling when the microphone is blocked (mic access usually needs HTTPS or localhost — samples and upload still work from `file://`)

## How to run

No build step, no dependencies, no server required:

1. Open `index.html` in any modern browser (double-click works), **or**
2. Serve the folder for microphone access, e.g. `python3 -m http.server` and open `http://localhost:8000`.

Then play a sample, upload a recording, or record 4–8 seconds near an engine (bonnet open, phone held safely away from moving parts) and press **Stop & analyse**.

## Tech stack

- Single self-contained `index.html` (inline CSS + vanilla JavaScript)
- Web Audio API: `AudioContext`, `AnalyserNode` (4096-point FFT), `getUserMedia`, `decodeAudioData`, oscillators/gain envelopes for synthetic samples
- Canvas 2D for waveform/spectrum
- No CDN, no external fonts or images, works offline

## How the rules work

| Class | Signature used |
|---|---|
| Belt squeal | High dominant frequency, high spectral centroid, most energy above 2.5 kHz |
| Knocking | Low dominant frequency + strong, **regular** loudness pulses |
| Misfire | Low rumble + **irregular** pulse intervals and drop-outs |
| Normal idle | Low, steady rumble, little high-frequency energy, even loudness |

Percentages shown are relative rule scores for that clip, not calibrated probabilities.

## Screenshots

<!-- Placeholder: add screenshots here, e.g. ![AwazMechanic demo](screenshots/demo.png) -->
_Screenshots to be added._

## Future scope

- Collect a labelled dataset of real engine recordings (with mechanic-verified labels) and train a small audio classifier (e.g. MFCC features + a compact neural network) to replace the hand-written rules
- More fault classes: starter-motor grind, exhaust leak, wheel-bearing hum, diesel vs petrol idle profiles
- RPM estimation from pulse rate and comparison against the car's expected idle
- Guided recording flow (distance/placement hints, noise warning) and a shareable report for the mechanic
- Urdu voice guidance for hands-free use in the workshop

## Author

Muhammad Ahsan Zafar — Bahawalpur, Pakistan. Portfolio demo project; feedback welcome.
