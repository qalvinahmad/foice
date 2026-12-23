<p align="center"><img src="assets/icon.png" width="140" alt="Foice"></p>

<h1 align="center">Foice</h1>

<p align="center">Record your voice, see how you speak, and turn text into audio.<br>
<a href="https://foice.vercel.app">Live web app</a></p>

<p align="center"><img src="promo.gif" width="300" alt="Walkthrough of the mobile web layout"></p>

## What it does

- Guided recording: 30 sentences per voice, in English or Indonesian
- Voice profile: pitch, intonation, speed, dynamics, pauses and clarity on a six-axis chart
- Expression control: natural, cheerful, calm, serious, sad or excited, at three strengths
- Creator effects: telephone, radio, walkie-talkie, underwater, megaphone, cave and robot, saved as WAV
- Installable on phones; recordings stay on the device

## Screenshots

Taken from the web app. The recordings shown are synthetic test audio.

| | | |
|---|---|---|
| ![Voices](assets/previews/preview-1.png) | ![Voice profile](assets/previews/preview-2.png) | ![Recording](assets/previews/preview-3.png) |
| ![Text to speech](assets/previews/preview-4.png) | ![Effects](assets/previews/preview-5.png) | ![Desktop layout](assets/previews/preview-6.png) |

[Promo video](assets/promo.mp4)

## Status

- Web: deployed. Recording, voice profile and effects run entirely in the browser.
- Voice cloning and expression need the Foice engine on a GPU server, which you run yourself. Without it, text is read by the device's built-in voice.
- Desktop (Electron): builds; the Linux package was tested, Windows and macOS were not.
- Not yet tested on physical phones.

## Stack

React, TypeScript, Vite, Web Audio API, Electron, Python, FastAPI, VoxCPM2, Vercel.
