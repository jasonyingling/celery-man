# Celery Man

A Claude.ai Skill inspired by the Tim & Eric Awesome Show "Celery Man" sketch. Type "start celery man" and Claude boots up as Paul Rudd's desktop entertainment system — generating images and playing a procedural MIDI soundtrack in a retro React artifact.

## How It Works

1. **Trigger**: User types "start celery man" (or "celery man", "can I get a hat wobble?", "kick up the 4d3d3d3")
2. **Image**: Claude generates a Celery Man image using its built-in image generation
3. **Artifact**: A React artifact renders the image inside a retro CRT-styled UI with an auto-playing Tone.js soundtrack

## Commands

| Command | Effect |
|---------|--------|
| `start celery man` | Boot up Celery Man with default dance |
| `hat wobble` | Exaggerated hat wobble variant |
| `4d3d3d3` | Psychedelic mode (faster BPM, fractal visuals) |
| `flarhgunnstow` | Maximum chaos energy |
| `can I see a nude Tayne?` | Tasteful Tayne variant (fully clothed) |
| `print a celery man` | Printer is out of celery toner |
| `schedule` | Today's schedule (all Celery Man viewings) |

## Tech Stack

- **Image**: Claude image generation (celery costume, dancing pose, retro aesthetic)
- **Soundtrack**: [Tone.js](https://tonejs.github.io/) procedural MIDI — square wave melody, sawtooth bass, triangle chords, membrane kick, noise hihat
- **Container**: React artifact with CRT scanline overlay, green phosphor palette, retro UI
- **Dependencies**: None external — Tone.js loaded via `esm.sh` at runtime

## Files

- `skill.md` — Skill definition: trigger, system prompt, image prompt template, React artifact code
- `README.md` — This file

## Architecture

```
User Input ("start celery man")
    ↓
Skill Trigger (pattern match)
    ↓
System Prompt (in-character computer voice)
    ↓
Image Generation (celery bodysuit + retro desktop bg)
    ↓
React Artifact
    ├── Generated image display
    ├── Tone.js procedural soundtrack (auto-play)
    ├── Mode buttons (Hat Wobble / 4D3D3D3 / Flarhgunnstow)
    └── CRT scanline + green phosphor styling
```
