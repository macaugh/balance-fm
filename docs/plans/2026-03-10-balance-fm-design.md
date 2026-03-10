# Balance FM - Design Document

## Overview

Balance FM is an Electron desktop app combining a Pomodoro timer with an ADHD-focused music/sound generator and AI-powered task estimation. The goal is minimal friction: type a task, get AI suggestions for duration and focus strategy, and start working with curated audio.

## Architecture

```
Electron Main Process
  ├── AWS Bedrock Client (Claude Sonnet via @aws-sdk/client-bedrock-runtime)
  ├── IPC handlers for AI requests
  └── App lifecycle / window management

Electron Renderer (React + Vite)
  ├── Single-screen UI (Tailwind CSS, dark mode)
  │   ├── Task Input Bar
  │   ├── AI Focus Strategy Tip (large text display)
  │   ├── Timer Display
  │   ├── Timer Controls
  │   └── Sound Mixer Panel
  ├── Audio Engine (Tone.js + Web Audio API)
  │   ├── Base Mood Track Player
  │   ├── Overlay Element Mixer
  │   └── Binaural Beat Generator (raw Web Audio oscillators)
  └── State Management (Zustand)
```

## Sound Engine

### Base Mood Tracks (mutually exclusive)

| Track | Implementation |
|-------|---------------|
| Lo-fi Jazz | Tone.Sampler with jazz piano/bass/brush drum samples + swing sequencer, lo-fi filter |
| Piano | Tone.Sampler with acoustic piano samples, generative ambient arpeggios and slow chords |
| Xylophone/Marimba | Tone.Sampler with marimba samples, pentatonic melodic patterns with randomized variation |
| Electronic/Ambient | Tone.js synths (PolySynth + FMSynth), slow evolving pads with filter sweeps and delay |
| Instrumental | Tone.Sampler with acoustic guitar/strings samples, fingerpicking or arpeggiated patterns |
| Atmospheric | Tone.js synths, reverb-heavy drones, layered pads, granular-style textures, slow LFO modulation, no rhythm |

### Overlay Elements (stackable, independent volume)

| Overlay | Implementation |
|---------|---------------|
| Binaural Beats - Alpha (10Hz) | Two raw Web Audio oscillators, L: 200Hz R: 210Hz |
| Binaural Beats - Theta (6Hz) | L: 200Hz R: 206Hz |
| Binaural Beats - Beta (20Hz) | L: 200Hz R: 220Hz |
| Brown Noise | Tone.js Noise generator ("brown") through bandpass filter |
| White/Pink Noise | Tone.js Noise generator ("white" or "pink") |
| Rain/Nature | Tone.Sampler with looping rain/nature ambient sample |

Sample sourcing: Free-licensed instrument samples (Salamander Grand Piano, etc.), bundled with the app.

## AI Integration

### Bedrock Configuration

- Model: Claude Sonnet on AWS Bedrock
- Auth: Standard AWS credential chain (~/.aws/credentials or env vars)
- Called from main process via IPC to keep credentials out of the renderer

### System Prompt Knowledge

The AI system prompt encodes knowledge of:
- Pomodoro technique and variations
- Learning science: scaffolding, active recall, spaced repetition, interleaving, chunking, Feynman technique
- ADHD-specific focus strategies
- Task decomposition and time estimation

### AI Response Structure

```json
{
  "estimatedMinutes": 45,
  "timerStructure": {
    "workMinutes": 25,
    "breakMinutes": 5,
    "cycles": 2,
    "longBreakMinutes": 15
  },
  "recommendedMood": "lo-fi-jazz",
  "recommendedOverlays": ["binaural-alpha"],
  "focusTips": [
    "Start by scanning all section headers to build a mental scaffold before diving into details.",
    "After each pomodoro, write one sentence summarizing what you learned."
  ]
}
```

### User Flow

1. App opens, cursor auto-focused in task input bar
2. User types task, hits Enter
3. Brief loading (~1-2s) while Bedrock responds
4. AI suggestion appears: time, timer config, mood, tips -- all editable/dismissable
5. User hits Start (or Enter again to accept defaults)
6. Focus tips display in large, high-contrast text centered on screen for ~5 seconds, then fade to smaller persistent display
7. Timer runs, sound plays
8. On break: sound shifts softer/quieter, break timer counts down
9. Cycle repeats. New tip can rotate in at start of each work block.

## Timer

- Default: Classic Pomodoro (25 min work / 5 min break, 15 min long break every 4 cycles)
- AI can suggest alternative intervals based on task type (e.g., reading-heavy = shorter chunks)
- User can accept AI suggestion or stick with classic defaults

## UI Layout

Single screen, dark mode, top-to-bottom:

```
┌─────────────────────────────────────────────────┐
│  Task Input Bar                             [Enter] │
│                                                     │
│  Focus Tip (large font, fades after 5s)             │
│                                                     │
│                   24:37                             │
│                  work 1/3                           │
│            [Start] [Pause] [Skip]                   │
│                                                     │
│  ────────────────────────────────────────────────── │
│  Base Track: [Jazz] [Piano] [Xylo] [Electronic]     │
│              [Instrumental] [Atmospheric]            │
│                                                     │
│  Overlays:          toggle + volume slider each     │
│  Alpha Beats | Theta Beats | Beta Beats             │
│  Brown Noise | White/Pink  | Rain/Nature            │
│                                                     │
│  Master Volume ━━━━━━━━●━━━ 80%                     │
└─────────────────────────────────────────────────────┘
```

### Visual Style
- Dark background (~#0a0a0a)
- Muted accent color (teal or amber)
- Large monospace timer digits
- Clean sans-serif for text
- Minimal borders, generous spacing

### Keyboard Shortcuts
- Enter: submit task / accept suggestion / start timer
- Space: pause/resume
- Escape: stop
- Up/Down: master volume

## Tech Stack

- Electron + electron-vite
- React, React DOM
- TypeScript
- Tone.js
- Zustand (state management)
- Tailwind CSS
- @aws-sdk/client-bedrock-runtime

## Project Structure

```
balance-fm/
├── package.json
├── electron.vite.config.ts
├── src/
│   ├── main/
│   │   ├── index.ts
│   │   ├── ipc.ts
│   │   └── bedrock.ts
│   ├── preload/
│   │   └── index.ts
│   ├── renderer/
│   │   ├── index.html
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── TaskInput.tsx
│   │   │   ├── FocusTip.tsx
│   │   │   ├── Timer.tsx
│   │   │   ├── TimerControls.tsx
│   │   │   └── SoundMixer.tsx
│   │   ├── audio/
│   │   │   ├── engine.ts
│   │   │   ├── tracks/
│   │   │   │   ├── jazz.ts
│   │   │   │   ├── piano.ts
│   │   │   │   ├── xylophone.ts
│   │   │   │   ├── electronic.ts
│   │   │   │   ├── instrumental.ts
│   │   │   │   └── atmospheric.ts
│   │   │   └── overlays/
│   │   │       ├── binaural.ts
│   │   │       ├── noise.ts
│   │   │       └── rain.ts
│   │   ├── store/
│   │   │   └── index.ts
│   │   └── styles/
│   │       └── index.css
│   └── assets/
│       └── samples/
├── tailwind.config.js
├── tsconfig.json
└── electron-builder.yml
```
