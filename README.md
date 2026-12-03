<h1 align="center">Native Instruments Battery 5 - Drum Sampler and Beat Production Plugin on Windows 10/11</h1>

<p align="center"><i>Battery 5 is a drum sampler and beat production plugin from Native Instruments. It gives producers a grid of drum pads for building rhythms from samples, and it slots into a DAW session alongside synths and other instruments.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Battery 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kapowell6.github.io/native-instruments-battery-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Native Instruments Battery 5

Native Instruments Battery 5 is a drum sampler plugin built around a grid of pads, each holding its own sample. Native Instruments made it as a dedicated drum engine rather than a general sampler, so the interface centers on loading kits, mapping sounds to cells, and triggering patterns. Its closest relatives are also drum machines, but Battery keeps a large library of kits and a per-cell effect chain right in the pad view.

The plugin was made for beat makers and electronic music producers who work inside a DAW such as Ableton Live, FL Studio, Cubase, or Studio One on Windows. It loads kits from its own library and accepts WAV and AIFF samples you drag onto pads. Because it runs as a VST or AAX plugin, it sits in an instrument slot and follows the project tempo, while its sample browser lets you audition hits without leaving the session.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core 2 Duo or AMD equivalent | Intel Core i5 or AMD Ryzen 5 |
| RAM | 4 GB | 8 GB or more |
| GPU | Display that supports 1024x768 | 1920x1080 display |
| Storage | 1 GB free for the plugin | 10 GB free for the sample library |
| Host | A DAW with VST or AAX support | A 64-bit DAW with VST3 support |

## What It Does

* Triggers drum samples from a grid of pads, each mapped to a MIDI note.
* Loads full kits, including acoustic drums, electronic drum machines, and percussion sets.
* Browses and auditions samples from its own library and from folders on your drive.
* Applies per-cell effects such as EQ, compression, and saturation to individual pads.
* Edits MIDI patterns on a step grid, with swing, velocity, and note-length control.
* Routes each cell to separate outputs so you can mix pads in the DAW.
* Follows the host tempo so patterns and loops stay in sync with your project.

## Why It's Useful

If you have a folder of drum one-shots and loops, Battery gives you a place to audition and play them without building a sampler patch by hand. Dropping a sample onto a pad is faster than mapping slices in a general sampler, and the per-cell effects let you shape a kick or snare without adding a chain of plugins to the track.

Producers who write beats in a DAW often want a drum instrument that behaves the same from project to project. Battery's pad layout and kit structure stay consistent, so a kit you set up once can be recalled across sessions. That saves time when you are sketching ideas quickly and do not want to rebuild your drum routing every time.

It also helps when you need to pull apart a drum machine sound. Because each cell has its own effect chain and output, you can solo one pad, tweak it, and send it to its own mixer channel. That makes it practical to treat individual hits like separate tracks while still playing them from one instrument.

## Getting Started

1. Run the installer and let it finish, then launch your DAW and rescan for new plugins.
2. Open Battery in an instrument slot, and when the browser opens, pick a kit from the factory library.
3. In the plugin's audio settings, confirm the sample rate matches your project and set the buffer size to 256 samples to start.
4. Click a pad to hear its sample, then drag a WAV file from your samples folder onto an empty pad to load your own sound.
5. Play a few notes on your MIDI keyboard or click the pads, and confirm each cell triggers with the level you expect.

## Common Tasks

**Build a custom kit from your own samples.** Open the kit browser, start from an empty kit, then drag one-shots from File Explorer onto the pads in playing order. Set each pad's output and level, then save the kit so it appears in the browser next time.

**Add punch to a kick drum.** Select the kick cell and open its effect section, then apply a compressor and a short EQ boost around 60 Hz. Adjust the attack and release until the kick hits without smearing into the next beat.

**Write a pattern without a keyboard.** Switch the pad grid to step mode, place hits on the steps you want, and adjust velocity per step. Set the swing amount until the groove feels right, then press play in the DAW.

**Route pads to separate mixer channels.** Open the output menu on each cell and assign it to a different output pair. In the DAW, add tracks that receive those outputs so you can mix and process each drum individually.

## FAQ

### Can Battery 5 load my own WAV samples?
Yes. Drag a WAV or AIFF file from File Explorer onto a pad and it loads as that cell's sample. You can then set loop points, tuning, and its effect chain in the pad view.

### Does Battery 5 work as a standalone program?
It is designed to run as a plugin inside a DAW. Some Native Instruments products ship with a standalone host, but Battery's main use is inside a VST or AAX host on Windows.

### How many pads does a Battery kit have?
A kit is laid out as a grid of cells that you map to MIDI notes. The grid holds a fixed number of cells per matrix, and you can page between matrices to reach more pads in the same kit.

### Can I use Battery 5 sounds in another sampler?
The factory library is meant to be played through Battery. Individual WAV samples can be exported and loaded elsewhere, but the kits themselves are built for Battery's cell and effect structure.

## Notes

Battery is a product of Native Instruments. Native Instruments, Battery, and related names are trademarks of their respective owners. Windows is a trademark of Microsoft. This page describes the plugin for informational purposes and is not affiliated with Native Instruments.