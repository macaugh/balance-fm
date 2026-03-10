# Balance FM Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build an Electron desktop app that combines a Pomodoro timer with ADHD-focused music/sound generation and AI-powered task estimation via AWS Bedrock.

**Architecture:** Electron main process handles Bedrock API calls and IPC. React renderer with Zustand state management renders a single-screen dark UI. Tone.js + raw Web Audio API powers layered audio (base mood tracks + stackable overlays). All communication between main/renderer via typed IPC.

**Tech Stack:** Electron 40, electron-vite 5, React 19, TypeScript, Tone.js 15, Zustand 5, Tailwind CSS 4, @aws-sdk/client-bedrock-runtime, Vitest for testing.

**Design doc:** `docs/plans/2026-03-10-balance-fm-design.md`

---

### Task 1: Project Scaffolding

**Files:**
- Create: `package.json`
- Create: `electron.vite.config.ts`
- Create: `tsconfig.json`, `tsconfig.node.json`, `tsconfig.web.json`
- Create: `src/main/index.ts`
- Create: `src/preload/index.ts`
- Create: `src/renderer/index.html`
- Create: `src/renderer/main.tsx`
- Create: `src/renderer/App.tsx`
- Create: `src/renderer/styles/index.css`
- Create: `tailwind.config.js`
- Create: `vitest.config.ts`

**Step 1: Initialize the project with electron-vite**

```bash
cd /Users/mcaughman/Projects/personal/balance-fm
npm create @quick-start/electron@latest . -- --template react-ts
```

If the scaffolder asks questions, select: React + TypeScript.

If the scaffolder won't run in a non-empty directory, move the `docs/` folder out temporarily, scaffold, then move it back:
```bash
mv docs /tmp/balance-fm-docs
npm create @quick-start/electron@latest . -- --template react-ts
mv /tmp/balance-fm-docs/plans docs/plans
```

**Step 2: Install additional dependencies**

```bash
npm install tone zustand @aws-sdk/client-bedrock-runtime
npm install -D tailwindcss @tailwindcss/vite vitest @testing-library/react @testing-library/jest-dom jsdom
```

**Step 3: Configure Tailwind CSS**

Replace `src/renderer/styles/index.css` (or `src/renderer/assets/main.css` depending on scaffolder output) with:

```css
@import "tailwindcss";
```

Update `electron.vite.config.ts` to include the Tailwind Vite plugin in the renderer config:

```ts
import { resolve } from 'path'
import { defineConfig, externalizeDepsPlugin } from 'electron-vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  main: {
    plugins: [externalizeDepsPlugin()]
  },
  preload: {
    plugins: [externalizeDepsPlugin()]
  },
  renderer: {
    resolve: {
      alias: {
        '@renderer': resolve('src/renderer/src')
      }
    },
    plugins: [react(), tailwindcss()]
  }
})
```

**Step 4: Configure Vitest**

Create `vitest.config.ts`:

```ts
import { defineConfig } from 'vitest/config'
import { resolve } from 'path'

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/renderer/test-setup.ts'],
    include: ['src/**/*.test.ts', 'src/**/*.test.tsx']
  },
  resolve: {
    alias: {
      '@renderer': resolve(__dirname, 'src/renderer/src')
    }
  }
})
```

Create `src/renderer/test-setup.ts`:

```ts
import '@testing-library/jest-dom/vitest'
```

Add to `package.json` scripts:

```json
"test": "vitest run",
"test:watch": "vitest"
```

**Step 5: Verify scaffolding works**

```bash
npm run dev
```

Expected: Electron window opens with default React template content. Close it.

```bash
npm test
```

Expected: Vitest runs (0 tests or default tests pass).

**Step 6: Clean up default template**

Replace `src/renderer/src/App.tsx` (or `src/renderer/App.tsx` depending on scaffolder) with:

```tsx
function App(): React.JSX.Element {
  return (
    <div className="min-h-screen bg-[#0a0a0a] text-white flex items-center justify-center">
      <h1 className="text-4xl font-bold">Balance FM</h1>
    </div>
  )
}

export default App
```

**Step 7: Verify clean slate**

```bash
npm run dev
```

Expected: Electron window shows "Balance FM" in white text on dark background.

**Step 8: Commit**

```bash
git add -A
git commit -m "feat: scaffold Electron + React + Tailwind + Tone.js project"
```

---

### Task 2: Zustand Store - Timer State

**Files:**
- Create: `src/renderer/src/store/index.ts`
- Create: `src/renderer/src/store/index.test.ts`

**Step 1: Write the failing test for timer store**

```ts
// src/renderer/src/store/index.test.ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
import { useStore } from './index'

describe('Timer Store', () => {
  beforeEach(() => {
    vi.useFakeTimers()
    useStore.setState(useStore.getInitialState())
  })

  afterEach(() => {
    vi.useRealTimers()
  })

  it('initializes with default pomodoro settings', () => {
    const state = useStore.getState()
    expect(state.timer.workMinutes).toBe(25)
    expect(state.timer.breakMinutes).toBe(5)
    expect(state.timer.longBreakMinutes).toBe(15)
    expect(state.timer.cycles).toBe(4)
    expect(state.timer.currentCycle).toBe(1)
    expect(state.timer.isRunning).toBe(false)
    expect(state.timer.isBreak).toBe(false)
    expect(state.timer.secondsRemaining).toBe(25 * 60)
  })

  it('starts the timer', () => {
    useStore.getState().startTimer()
    expect(useStore.getState().timer.isRunning).toBe(true)
  })

  it('pauses the timer', () => {
    useStore.getState().startTimer()
    useStore.getState().pauseTimer()
    expect(useStore.getState().timer.isRunning).toBe(false)
  })

  it('ticks down by one second', () => {
    useStore.getState().tick()
    expect(useStore.getState().timer.secondsRemaining).toBe(25 * 60 - 1)
  })

  it('transitions to break when work timer reaches 0', () => {
    useStore.setState((s) => ({
      timer: { ...s.timer, secondsRemaining: 1, isRunning: true }
    }))
    useStore.getState().tick()
    expect(useStore.getState().timer.isBreak).toBe(true)
    expect(useStore.getState().timer.secondsRemaining).toBe(5 * 60)
  })

  it('transitions back to work after break ends', () => {
    useStore.setState((s) => ({
      timer: { ...s.timer, secondsRemaining: 1, isRunning: true, isBreak: true, currentCycle: 1 }
    }))
    useStore.getState().tick()
    expect(useStore.getState().timer.isBreak).toBe(false)
    expect(useStore.getState().timer.currentCycle).toBe(2)
    expect(useStore.getState().timer.secondsRemaining).toBe(25 * 60)
  })

  it('gives a long break after completing all cycles', () => {
    useStore.setState((s) => ({
      timer: { ...s.timer, secondsRemaining: 1, isRunning: true, isBreak: false, currentCycle: 4 }
    }))
    useStore.getState().tick()
    expect(useStore.getState().timer.isBreak).toBe(true)
    expect(useStore.getState().timer.secondsRemaining).toBe(15 * 60)
  })

  it('resets the timer', () => {
    useStore.getState().startTimer()
    useStore.getState().tick()
    useStore.getState().resetTimer()
    const state = useStore.getState()
    expect(state.timer.isRunning).toBe(false)
    expect(state.timer.isBreak).toBe(false)
    expect(state.timer.currentCycle).toBe(1)
    expect(state.timer.secondsRemaining).toBe(25 * 60)
  })

  it('applies AI-suggested timer structure', () => {
    useStore.getState().applyTimerStructure({
      workMinutes: 15,
      breakMinutes: 3,
      cycles: 3,
      longBreakMinutes: 10
    })
    const state = useStore.getState()
    expect(state.timer.workMinutes).toBe(15)
    expect(state.timer.breakMinutes).toBe(3)
    expect(state.timer.cycles).toBe(3)
    expect(state.timer.longBreakMinutes).toBe(10)
    expect(state.timer.secondsRemaining).toBe(15 * 60)
  })

  it('skips to next phase', () => {
    useStore.getState().skipPhase()
    expect(useStore.getState().timer.isBreak).toBe(true)
    expect(useStore.getState().timer.secondsRemaining).toBe(5 * 60)
  })
})
```

**Step 2: Run test to verify it fails**

```bash
npx vitest run src/renderer/src/store/index.test.ts
```

Expected: FAIL - module not found.

**Step 3: Implement the store**

```ts
// src/renderer/src/store/index.ts
import { create } from 'zustand'

export interface TimerStructure {
  workMinutes: number
  breakMinutes: number
  cycles: number
  longBreakMinutes: number
}

export interface TimerState {
  workMinutes: number
  breakMinutes: number
  longBreakMinutes: number
  cycles: number
  currentCycle: number
  isRunning: boolean
  isBreak: boolean
  secondsRemaining: number
}

export type MoodTrack =
  | 'lo-fi-jazz'
  | 'piano'
  | 'xylophone'
  | 'electronic'
  | 'instrumental'
  | 'atmospheric'

export type Overlay =
  | 'binaural-alpha'
  | 'binaural-theta'
  | 'binaural-beta'
  | 'brown-noise'
  | 'white-pink-noise'
  | 'rain-nature'

export interface SoundState {
  activeMood: MoodTrack
  activeOverlays: Set<Overlay>
  overlayVolumes: Record<Overlay, number>
  masterVolume: number
}

export interface TaskState {
  description: string
  estimatedMinutes: number | null
  focusTips: string[]
  recommendedMood: MoodTrack | null
  recommendedOverlays: Overlay[]
  isLoading: boolean
}

interface StoreState {
  timer: TimerState
  sound: SoundState
  task: TaskState

  // Timer actions
  startTimer: () => void
  pauseTimer: () => void
  resetTimer: () => void
  tick: () => void
  skipPhase: () => void
  applyTimerStructure: (structure: TimerStructure) => void

  // Sound actions
  setMoodTrack: (mood: MoodTrack) => void
  toggleOverlay: (overlay: Overlay) => void
  setOverlayVolume: (overlay: Overlay, volume: number) => void
  setMasterVolume: (volume: number) => void

  // Task actions
  setTask: (description: string) => void
  applyAISuggestion: (suggestion: {
    estimatedMinutes: number
    timerStructure: TimerStructure
    recommendedMood: MoodTrack
    recommendedOverlays: Overlay[]
    focusTips: string[]
  }) => void
  setLoading: (loading: boolean) => void
}

const defaultOverlayVolumes: Record<Overlay, number> = {
  'binaural-alpha': 0.5,
  'binaural-theta': 0.5,
  'binaural-beta': 0.5,
  'brown-noise': 0.4,
  'white-pink-noise': 0.4,
  'rain-nature': 0.5
}

const initialState = {
  timer: {
    workMinutes: 25,
    breakMinutes: 5,
    longBreakMinutes: 15,
    cycles: 4,
    currentCycle: 1,
    isRunning: false,
    isBreak: false,
    secondsRemaining: 25 * 60
  },
  sound: {
    activeMood: 'lo-fi-jazz' as MoodTrack,
    activeOverlays: new Set<Overlay>(),
    overlayVolumes: { ...defaultOverlayVolumes },
    masterVolume: 0.8
  },
  task: {
    description: '',
    estimatedMinutes: null,
    focusTips: [],
    recommendedMood: null,
    recommendedOverlays: [],
    isLoading: false
  }
}

export const useStore = create<StoreState>()((set, get) => ({
  ...initialState,

  startTimer: () =>
    set((s) => ({ timer: { ...s.timer, isRunning: true } })),

  pauseTimer: () =>
    set((s) => ({ timer: { ...s.timer, isRunning: false } })),

  resetTimer: () =>
    set(() => ({
      timer: { ...initialState.timer }
    })),

  tick: () =>
    set((s) => {
      const { timer } = s
      if (timer.secondsRemaining <= 1) {
        if (timer.isBreak) {
          // Break ended -> next work cycle
          const nextCycle = timer.currentCycle + 1
          return {
            timer: {
              ...timer,
              isBreak: false,
              currentCycle: nextCycle,
              secondsRemaining: timer.workMinutes * 60
            }
          }
        } else {
          // Work ended -> break
          const isLongBreak = timer.currentCycle >= timer.cycles
          return {
            timer: {
              ...timer,
              isBreak: true,
              secondsRemaining: isLongBreak
                ? timer.longBreakMinutes * 60
                : timer.breakMinutes * 60
            }
          }
        }
      }
      return {
        timer: { ...timer, secondsRemaining: timer.secondsRemaining - 1 }
      }
    }),

  skipPhase: () =>
    set((s) => {
      const { timer } = s
      if (timer.isBreak) {
        return {
          timer: {
            ...timer,
            isBreak: false,
            currentCycle: timer.currentCycle + 1,
            secondsRemaining: timer.workMinutes * 60
          }
        }
      } else {
        const isLongBreak = timer.currentCycle >= timer.cycles
        return {
          timer: {
            ...timer,
            isBreak: true,
            secondsRemaining: isLongBreak
              ? timer.longBreakMinutes * 60
              : timer.breakMinutes * 60
          }
        }
      }
    }),

  applyTimerStructure: (structure) =>
    set((s) => ({
      timer: {
        ...s.timer,
        workMinutes: structure.workMinutes,
        breakMinutes: structure.breakMinutes,
        longBreakMinutes: structure.longBreakMinutes,
        cycles: structure.cycles,
        currentCycle: 1,
        secondsRemaining: structure.workMinutes * 60
      }
    })),

  setMoodTrack: (mood) =>
    set((s) => ({ sound: { ...s.sound, activeMood: mood } })),

  toggleOverlay: (overlay) =>
    set((s) => {
      const newOverlays = new Set(s.sound.activeOverlays)
      if (newOverlays.has(overlay)) {
        newOverlays.delete(overlay)
      } else {
        newOverlays.add(overlay)
      }
      return { sound: { ...s.sound, activeOverlays: newOverlays } }
    }),

  setOverlayVolume: (overlay, volume) =>
    set((s) => ({
      sound: {
        ...s.sound,
        overlayVolumes: { ...s.sound.overlayVolumes, [overlay]: volume }
      }
    })),

  setMasterVolume: (volume) =>
    set((s) => ({ sound: { ...s.sound, masterVolume: volume } })),

  setTask: (description) =>
    set((s) => ({ task: { ...s.task, description } })),

  applyAISuggestion: (suggestion) =>
    set((s) => {
      get().applyTimerStructure(suggestion.timerStructure)
      return {
        task: {
          ...s.task,
          estimatedMinutes: suggestion.estimatedMinutes,
          focusTips: suggestion.focusTips,
          recommendedMood: suggestion.recommendedMood,
          recommendedOverlays: suggestion.recommendedOverlays,
          isLoading: false
        },
        sound: {
          ...s.sound,
          activeMood: suggestion.recommendedMood
        }
      }
    }),

  setLoading: (loading) =>
    set((s) => ({ task: { ...s.task, isLoading: loading } }))
}))

// For test resetting
useStore.getInitialState = () => initialState as any
```

Note: The `getInitialState` line is a convenience for tests. Zustand 5 may already expose this -- adjust based on actual API.

**Step 4: Run tests to verify they pass**

```bash
npx vitest run src/renderer/src/store/index.test.ts
```

Expected: All 9 tests pass.

**Step 5: Commit**

```bash
git add src/renderer/src/store/
git commit -m "feat: add Zustand store with timer, sound, and task state"
```

---

### Task 3: Timer Component

**Files:**
- Create: `src/renderer/src/components/Timer.tsx`
- Create: `src/renderer/src/components/TimerControls.tsx`
- Modify: `src/renderer/src/App.tsx`

**Step 1: Build the Timer display component**

```tsx
// src/renderer/src/components/Timer.tsx
import { useEffect, useRef } from 'react'
import { useStore } from '../store'

export function Timer(): React.JSX.Element {
  const { secondsRemaining, isRunning, isBreak, currentCycle, cycles } =
    useStore((s) => s.timer)
  const tick = useStore((s) => s.tick)
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null)

  useEffect(() => {
    if (isRunning) {
      intervalRef.current = setInterval(() => {
        tick()
      }, 1000)
    }
    return () => {
      if (intervalRef.current) clearInterval(intervalRef.current)
    }
  }, [isRunning, tick])

  const minutes = Math.floor(secondsRemaining / 60)
  const seconds = secondsRemaining % 60
  const display = `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
  const phase = isBreak ? 'break' : `work ${currentCycle}/${cycles}`

  return (
    <div className="flex flex-col items-center gap-2">
      <div className="text-8xl font-mono font-bold tracking-wider tabular-nums">
        {display}
      </div>
      <div className="text-lg text-neutral-400 uppercase tracking-widest">
        {phase}
      </div>
    </div>
  )
}
```

**Step 2: Build the TimerControls component**

```tsx
// src/renderer/src/components/TimerControls.tsx
import { useStore } from '../store'

export function TimerControls(): React.JSX.Element {
  const isRunning = useStore((s) => s.timer.isRunning)
  const startTimer = useStore((s) => s.startTimer)
  const pauseTimer = useStore((s) => s.pauseTimer)
  const resetTimer = useStore((s) => s.resetTimer)
  const skipPhase = useStore((s) => s.skipPhase)

  return (
    <div className="flex items-center gap-4">
      {!isRunning ? (
        <button
          onClick={startTimer}
          className="px-6 py-2 bg-teal-600 hover:bg-teal-500 rounded-lg text-white font-medium transition-colors"
        >
          Start
        </button>
      ) : (
        <button
          onClick={pauseTimer}
          className="px-6 py-2 bg-neutral-700 hover:bg-neutral-600 rounded-lg text-white font-medium transition-colors"
        >
          Pause
        </button>
      )}
      <button
        onClick={resetTimer}
        className="px-6 py-2 bg-neutral-800 hover:bg-neutral-700 rounded-lg text-neutral-300 font-medium transition-colors"
      >
        Reset
      </button>
      <button
        onClick={skipPhase}
        className="px-6 py-2 bg-neutral-800 hover:bg-neutral-700 rounded-lg text-neutral-300 font-medium transition-colors"
      >
        Skip
      </button>
    </div>
  )
}
```

**Step 3: Wire into App.tsx**

```tsx
// src/renderer/src/App.tsx
import { Timer } from './components/Timer'
import { TimerControls } from './components/TimerControls'

function App(): React.JSX.Element {
  return (
    <div className="min-h-screen bg-[#0a0a0a] text-white flex flex-col items-center justify-center gap-6">
      <Timer />
      <TimerControls />
    </div>
  )
}

export default App
```

**Step 4: Verify visually**

```bash
npm run dev
```

Expected: Dark screen with large "25:00" timer, "work 1/4" label, Start/Reset/Skip buttons. Clicking Start counts down.

**Step 5: Commit**

```bash
git add src/renderer/src/components/Timer.tsx src/renderer/src/components/TimerControls.tsx src/renderer/src/App.tsx
git commit -m "feat: add Timer and TimerControls components"
```

---

### Task 4: Task Input Component

**Files:**
- Create: `src/renderer/src/components/TaskInput.tsx`
- Modify: `src/renderer/src/App.tsx`

**Step 1: Build TaskInput component**

```tsx
// src/renderer/src/components/TaskInput.tsx
import { useState, useRef, useEffect } from 'react'
import { useStore } from '../store'

export function TaskInput(): React.JSX.Element {
  const [input, setInput] = useState('')
  const inputRef = useRef<HTMLInputElement>(null)
  const setTask = useStore((s) => s.setTask)
  const isLoading = useStore((s) => s.task.isLoading)
  const setLoading = useStore((s) => s.setLoading)

  useEffect(() => {
    inputRef.current?.focus()
  }, [])

  const handleSubmit = async (e: React.FormEvent): Promise<void> => {
    e.preventDefault()
    if (!input.trim() || isLoading) return
    setTask(input.trim())
    setLoading(true)
    // IPC call to main process for AI suggestion will be wired in Task 8
    window.electron?.ipcRenderer.invoke('get-task-suggestion', input.trim())
  }

  return (
    <form onSubmit={handleSubmit} className="w-full max-w-2xl">
      <div className="relative">
        <input
          ref={inputRef}
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="What are you working on?"
          className="w-full px-4 py-3 bg-neutral-900 border border-neutral-700 rounded-lg text-white text-lg placeholder-neutral-500 focus:outline-none focus:border-teal-500 transition-colors"
          disabled={isLoading}
        />
        {isLoading && (
          <div className="absolute right-4 top-1/2 -translate-y-1/2">
            <div className="w-5 h-5 border-2 border-teal-500 border-t-transparent rounded-full animate-spin" />
          </div>
        )}
      </div>
    </form>
  )
}
```

**Step 2: Add to App.tsx**

```tsx
// src/renderer/src/App.tsx
import { Timer } from './components/Timer'
import { TimerControls } from './components/TimerControls'
import { TaskInput } from './components/TaskInput'

function App(): React.JSX.Element {
  return (
    <div className="min-h-screen bg-[#0a0a0a] text-white flex flex-col items-center justify-center gap-8 p-8">
      <TaskInput />
      <Timer />
      <TimerControls />
    </div>
  )
}

export default App
```

**Step 3: Verify visually**

```bash
npm run dev
```

Expected: Task input at top, auto-focused. Timer below. Input has placeholder text "What are you working on?"

**Step 4: Commit**

```bash
git add src/renderer/src/components/TaskInput.tsx src/renderer/src/App.tsx
git commit -m "feat: add TaskInput component with auto-focus"
```

---

### Task 5: Focus Tip Display Component

**Files:**
- Create: `src/renderer/src/components/FocusTip.tsx`
- Modify: `src/renderer/src/App.tsx`

**Step 1: Build FocusTip component**

```tsx
// src/renderer/src/components/FocusTip.tsx
import { useEffect, useState } from 'react'
import { useStore } from '../store'

export function FocusTip(): React.JSX.Element | null {
  const focusTips = useStore((s) => s.task.focusTips)
  const isRunning = useStore((s) => s.timer.isRunning)
  const currentCycle = useStore((s) => s.timer.currentCycle)
  const isBreak = useStore((s) => s.timer.isBreak)
  const [isLarge, setIsLarge] = useState(false)
  const [currentTipIndex, setCurrentTipIndex] = useState(0)

  // Show large tip when a new work phase starts
  useEffect(() => {
    if (isRunning && !isBreak && focusTips.length > 0) {
      setCurrentTipIndex((currentCycle - 1) % focusTips.length)
      setIsLarge(true)
      const timeout = setTimeout(() => setIsLarge(false), 5000)
      return () => clearTimeout(timeout)
    }
  }, [isRunning, isBreak, currentCycle, focusTips])

  if (focusTips.length === 0) return null

  const tip = focusTips[currentTipIndex]

  return (
    <div
      className={`max-w-2xl text-center transition-all duration-1000 ease-in-out ${
        isLarge
          ? 'text-2xl text-white font-medium'
          : 'text-sm text-neutral-400'
      }`}
    >
      {tip}
    </div>
  )
}
```

**Step 2: Add to App.tsx between TaskInput and Timer**

```tsx
// src/renderer/src/App.tsx
import { Timer } from './components/Timer'
import { TimerControls } from './components/TimerControls'
import { TaskInput } from './components/TaskInput'
import { FocusTip } from './components/FocusTip'

function App(): React.JSX.Element {
  return (
    <div className="min-h-screen bg-[#0a0a0a] text-white flex flex-col items-center justify-center gap-8 p-8">
      <TaskInput />
      <FocusTip />
      <Timer />
      <TimerControls />
    </div>
  )
}

export default App
```

**Step 3: Test with hardcoded tips**

Temporarily set focus tips in the store to verify the component works:

```bash
npm run dev
```

In the browser console (Electron DevTools): manually set store state with tips, start timer, verify large text appears and fades after 5s.

**Step 4: Remove hardcoded test data and commit**

```bash
git add src/renderer/src/components/FocusTip.tsx src/renderer/src/App.tsx
git commit -m "feat: add FocusTip component with large-to-small transition"
```

---

### Task 6: Sound Engine Foundation

**Files:**
- Create: `src/renderer/src/audio/engine.ts`
- Create: `src/renderer/src/audio/overlays/binaural.ts`
- Create: `src/renderer/src/audio/overlays/noise.ts`

**Step 1: Create the audio engine core**

```ts
// src/renderer/src/audio/engine.ts
import * as Tone from 'tone'

let initialized = false

export async function initAudio(): Promise<void> {
  if (initialized) return
  await Tone.start()
  initialized = true
}

export function setMasterVolume(volume: number): void {
  // volume is 0-1, Tone uses decibels
  Tone.getDestination().volume.value = volume === 0 ? -Infinity : 20 * Math.log10(volume)
}

export function isAudioInitialized(): boolean {
  return initialized
}
```

**Step 2: Create binaural beat overlay**

```ts
// src/renderer/src/audio/overlays/binaural.ts

type BinauralType = 'alpha' | 'theta' | 'beta'

const FREQUENCIES: Record<BinauralType, { left: number; right: number }> = {
  alpha: { left: 200, right: 210 },   // 10Hz difference
  theta: { left: 200, right: 206 },   // 6Hz difference
  beta: { left: 200, right: 220 }     // 20Hz difference
}

interface BinauralInstance {
  leftOsc: OscillatorNode
  rightOsc: OscillatorNode
  leftGain: GainNode
  rightGain: GainNode
  merger: ChannelMergerNode
  masterGain: GainNode
}

const instances = new Map<BinauralType, BinauralInstance>()

function getAudioContext(): AudioContext {
  return Tone.getContext().rawContext as unknown as AudioContext
}

export function startBinaural(type: BinauralType, volume: number): void {
  if (instances.has(type)) return

  const ctx = getAudioContext()
  const freq = FREQUENCIES[type]

  const leftOsc = ctx.createOscillator()
  const rightOsc = ctx.createOscillator()
  const leftGain = ctx.createGain()
  const rightGain = ctx.createGain()
  const merger = ctx.createChannelMerger(2)
  const masterGain = ctx.createGain()

  leftOsc.frequency.value = freq.left
  rightOsc.frequency.value = freq.right
  leftOsc.type = 'sine'
  rightOsc.type = 'sine'

  leftGain.gain.value = volume
  rightGain.gain.value = volume
  masterGain.gain.value = 1

  leftOsc.connect(leftGain)
  rightOsc.connect(rightGain)
  leftGain.connect(merger, 0, 0)
  rightGain.connect(merger, 0, 1)
  merger.connect(masterGain)
  masterGain.connect(ctx.destination)

  leftOsc.start()
  rightOsc.start()

  instances.set(type, { leftOsc, rightOsc, leftGain, rightGain, merger, masterGain })
}

export function stopBinaural(type: BinauralType): void {
  const instance = instances.get(type)
  if (!instance) return

  instance.leftOsc.stop()
  instance.rightOsc.stop()
  instance.leftOsc.disconnect()
  instance.rightOsc.disconnect()
  instance.leftGain.disconnect()
  instance.rightGain.disconnect()
  instance.merger.disconnect()
  instance.masterGain.disconnect()
  instances.delete(type)
}

export function setBinauralVolume(type: BinauralType, volume: number): void {
  const instance = instances.get(type)
  if (!instance) return
  instance.leftGain.gain.value = volume
  instance.rightGain.gain.value = volume
}
```

**Step 3: Create noise overlay**

```ts
// src/renderer/src/audio/overlays/noise.ts
import * as Tone from 'tone'

type NoiseType = 'brown' | 'white' | 'pink'

const instances = new Map<NoiseType, { noise: Tone.Noise; gain: Tone.Gain }>()

export function startNoise(type: NoiseType, volume: number): void {
  if (instances.has(type)) return

  const gain = new Tone.Gain(volume).toDestination()
  const noise = new Tone.Noise(type).connect(gain)
  noise.start()

  instances.set(type, { noise, gain })
}

export function stopNoise(type: NoiseType): void {
  const instance = instances.get(type)
  if (!instance) return

  instance.noise.stop()
  instance.noise.dispose()
  instance.gain.dispose()
  instances.delete(type)
}

export function setNoiseVolume(type: NoiseType, volume: number): void {
  const instance = instances.get(type)
  if (!instance) return
  instance.gain.gain.value = volume
}
```

**Step 4: Verify audio engine loads without errors**

```bash
npm run dev
```

Open DevTools console, import and call `initAudio()`. No errors expected.

**Step 5: Commit**

```bash
git add src/renderer/src/audio/
git commit -m "feat: add audio engine with binaural beats and noise overlays"
```

---

### Task 7: Base Mood Tracks

**Files:**
- Create: `src/renderer/src/audio/tracks/atmospheric.ts`
- Create: `src/renderer/src/audio/tracks/electronic.ts`
- Create: `src/renderer/src/audio/tracks/piano.ts`
- Create: `src/renderer/src/audio/tracks/jazz.ts`
- Create: `src/renderer/src/audio/tracks/xylophone.ts`
- Create: `src/renderer/src/audio/tracks/instrumental.ts`
- Create: `src/renderer/src/audio/tracks/index.ts`

Each track implements a common interface:

**Step 1: Define the track interface**

```ts
// src/renderer/src/audio/tracks/index.ts
import { MoodTrack } from '../../store'

export interface Track {
  start(): void
  stop(): void
  setVolume(volume: number): void
}

export type TrackFactory = () => Track

// Will be populated as we build each track
const trackFactories = new Map<MoodTrack, TrackFactory>()

let currentTrack: Track | null = null
let currentMood: MoodTrack | null = null

export function registerTrack(mood: MoodTrack, factory: TrackFactory): void {
  trackFactories.set(mood, factory)
}

export function playTrack(mood: MoodTrack): void {
  if (currentMood === mood && currentTrack) return
  if (currentTrack) {
    currentTrack.stop()
  }
  const factory = trackFactories.get(mood)
  if (!factory) {
    console.warn(`No track registered for mood: ${mood}`)
    return
  }
  currentTrack = factory()
  currentMood = mood
  currentTrack.start()
}

export function stopCurrentTrack(): void {
  if (currentTrack) {
    currentTrack.stop()
    currentTrack = null
    currentMood = null
  }
}

export function setTrackVolume(volume: number): void {
  currentTrack?.setVolume(volume)
}
```

**Step 2: Build the Atmospheric track (synth-only, no samples needed)**

```ts
// src/renderer/src/audio/tracks/atmospheric.ts
import * as Tone from 'tone'
import { registerTrack, type Track } from './index'

function createAtmospheric(): Track {
  const reverb = new Tone.Reverb({ decay: 8, wet: 0.85 }).toDestination()
  const delay = new Tone.FeedbackDelay('8n', 0.4).connect(reverb)
  const gain = new Tone.Gain(0.3).connect(delay)
  const filter = new Tone.AutoFilter({
    frequency: 0.08,
    baseFrequency: 200,
    octaves: 3
  }).connect(gain).start()

  const pad = new Tone.PolySynth(Tone.FMSynth, {
    harmonicity: 1.5,
    modulationIndex: 2,
    envelope: { attack: 4, decay: 2, sustain: 0.8, release: 6 },
    modulation: { type: 'sine' }
  }).connect(filter)

  const drone = new Tone.Synth({
    oscillator: { type: 'sine' },
    envelope: { attack: 5, decay: 0, sustain: 1, release: 5 }
  }).connect(reverb)

  const chords = [
    ['C3', 'E3', 'G3', 'B3'],
    ['A2', 'C3', 'E3', 'G3'],
    ['F2', 'A2', 'C3', 'E3'],
    ['D2', 'F2', 'A2', 'D3']
  ]

  let loopIndex = 0
  let droneStarted = false

  const loop = new Tone.Loop((time) => {
    const chord = chords[loopIndex % chords.length]
    pad.triggerAttackRelease(chord, '4m', time, 0.15)
    if (!droneStarted) {
      drone.triggerAttack('C2', time, 0.1)
      droneStarted = true
    }
    loopIndex++
  }, '4m')

  return {
    start() {
      loop.start(0)
      Tone.getTransport().start()
    },
    stop() {
      loop.stop()
      drone.triggerRelease()
      droneStarted = false
      loopIndex = 0
      pad.dispose()
      drone.dispose()
      reverb.dispose()
      delay.dispose()
      gain.dispose()
      filter.dispose()
    },
    setVolume(volume: number) {
      gain.gain.value = volume * 0.3
    }
  }
}

registerTrack('atmospheric', createAtmospheric)
```

**Step 3: Build the Electronic/Ambient track**

```ts
// src/renderer/src/audio/tracks/electronic.ts
import * as Tone from 'tone'
import { registerTrack, type Track } from './index'

function createElectronic(): Track {
  const reverb = new Tone.Reverb({ decay: 4, wet: 0.6 }).toDestination()
  const delay = new Tone.PingPongDelay('8n.', 0.3).connect(reverb)
  const gain = new Tone.Gain(0.25).connect(delay)

  const synth = new Tone.PolySynth(Tone.Synth, {
    oscillator: { type: 'triangle' },
    envelope: { attack: 0.5, decay: 1, sustain: 0.4, release: 2 }
  }).connect(gain)

  const bass = new Tone.MonoSynth({
    oscillator: { type: 'square' },
    envelope: { attack: 0.3, decay: 0.5, sustain: 0.6, release: 1 },
    filterEnvelope: { attack: 0.2, decay: 0.3, sustain: 0.5, release: 1, baseFrequency: 100, octaves: 2 }
  }).connect(reverb)

  const notes = ['C4', 'E4', 'G4', 'B4', 'A4', 'F4', 'D4', 'G4']
  const bassNotes = ['C2', 'A1', 'F1', 'G1']
  let noteIndex = 0

  const melodyLoop = new Tone.Loop((time) => {
    const note = notes[noteIndex % notes.length]
    synth.triggerAttackRelease(note, '2n', time, 0.2)
    noteIndex++
  }, '2n')

  let bassIndex = 0
  const bassLoop = new Tone.Loop((time) => {
    const note = bassNotes[bassIndex % bassNotes.length]
    bass.triggerAttackRelease(note, '1m', time, 0.15)
    bassIndex++
  }, '1m')

  return {
    start() {
      melodyLoop.start(0)
      bassLoop.start(0)
      Tone.getTransport().start()
    },
    stop() {
      melodyLoop.stop()
      bassLoop.stop()
      noteIndex = 0
      bassIndex = 0
      synth.dispose()
      bass.dispose()
      reverb.dispose()
      delay.dispose()
      gain.dispose()
    },
    setVolume(volume: number) {
      gain.gain.value = volume * 0.25
    }
  }
}

registerTrack('electronic', createElectronic)
```

**Step 4: Build the Piano track**

This uses Tone.js synth initially. Later can be swapped for Tone.Sampler with real piano samples.

```ts
// src/renderer/src/audio/tracks/piano.ts
import * as Tone from 'tone'
import { registerTrack, type Track } from './index'

function createPiano(): Track {
  const reverb = new Tone.Reverb({ decay: 5, wet: 0.7 }).toDestination()
  const gain = new Tone.Gain(0.3).connect(reverb)

  // Use a synth that approximates piano timbre until we add samples
  const piano = new Tone.PolySynth(Tone.Synth, {
    oscillator: { type: 'triangle', partialCount: 4 },
    envelope: { attack: 0.01, decay: 1.5, sustain: 0.1, release: 3 }
  }).connect(gain)

  const progressions = [
    [['C4', 'E4', 'G4'], ['E4'], ['G4'], ['C5']],
    [['A3', 'C4', 'E4'], ['C4'], ['E4'], ['A4']],
    [['F3', 'A3', 'C4'], ['A3'], ['C4'], ['F4']],
    [['G3', 'B3', 'D4'], ['B3'], ['D4'], ['G4']]
  ]

  let chordIndex = 0
  let noteInChord = 0

  const loop = new Tone.Loop((time) => {
    const progression = progressions[chordIndex % progressions.length]
    const notes = progression[noteInChord % progression.length]
    piano.triggerAttackRelease(notes, '2n', time, 0.2)
    noteInChord++
    if (noteInChord >= progression.length) {
      noteInChord = 0
      chordIndex++
    }
  }, '2n')

  return {
    start() {
      loop.start(0)
      Tone.getTransport().start()
    },
    stop() {
      loop.stop()
      chordIndex = 0
      noteInChord = 0
      piano.dispose()
      reverb.dispose()
      gain.dispose()
    },
    setVolume(volume: number) {
      gain.gain.value = volume * 0.3
    }
  }
}

registerTrack('piano', createPiano)
```

**Step 5: Build the Jazz track**

```ts
// src/renderer/src/audio/tracks/jazz.ts
import * as Tone from 'tone'
import { registerTrack, type Track } from './index'

function createJazz(): Track {
  const reverb = new Tone.Reverb({ decay: 3, wet: 0.5 }).toDestination()
  const bitcrusher = new Tone.BitCrusher(12).connect(reverb)  // lo-fi character
  const gain = new Tone.Gain(0.25).connect(bitcrusher)

  const keys = new Tone.PolySynth(Tone.Synth, {
    oscillator: { type: 'sine', partialCount: 3 },
    envelope: { attack: 0.02, decay: 0.8, sustain: 0.2, release: 1.5 }
  }).connect(gain)

  const bass = new Tone.MonoSynth({
    oscillator: { type: 'triangle' },
    envelope: { attack: 0.05, decay: 0.3, sustain: 0.6, release: 0.8 }
  }).connect(reverb)

  // Jazz voicings (7ths and 9ths)
  const chords = [
    ['C3', 'E3', 'Bb3', 'D4'],  // C7
    ['F3', 'A3', 'Eb4', 'G4'],  // F7
    ['Bb2', 'D3', 'Ab3', 'C4'], // Bb7
    ['Eb3', 'G3', 'Db4', 'F4']  // Eb7
  ]
  const bassNotes = ['C2', 'F2', 'Bb1', 'Eb2']

  let chordIndex = 0
  const swingOffset = 0.08

  const chordLoop = new Tone.Loop((time) => {
    const chord = chords[chordIndex % chords.length]
    keys.triggerAttackRelease(chord, '2n', time + swingOffset, 0.15)
    const bassNote = bassNotes[chordIndex % bassNotes.length]
    bass.triggerAttackRelease(bassNote, '2n', time, 0.2)
    chordIndex++
  }, '1m')

  return {
    start() {
      Tone.getTransport().bpm.value = 75
      chordLoop.start(0)
      Tone.getTransport().start()
    },
    stop() {
      chordLoop.stop()
      chordIndex = 0
      keys.dispose()
      bass.dispose()
      reverb.dispose()
      bitcrusher.dispose()
      gain.dispose()
    },
    setVolume(volume: number) {
      gain.gain.value = volume * 0.25
    }
  }
}

registerTrack('lo-fi-jazz', createJazz)
```

**Step 6: Build the Xylophone/Marimba track**

```ts
// src/renderer/src/audio/tracks/xylophone.ts
import * as Tone from 'tone'
import { registerTrack, type Track } from './index'

function createXylophone(): Track {
  const reverb = new Tone.Reverb({ decay: 2, wet: 0.4 }).toDestination()
  const delay = new Tone.FeedbackDelay('8n', 0.2).connect(reverb)
  const gain = new Tone.Gain(0.3).connect(delay)

  // Marimba-like timbre: metallic attack with quick decay
  const marimba = new Tone.PolySynth(Tone.Synth, {
    oscillator: { type: 'sine', partialCount: 2 },
    envelope: { attack: 0.001, decay: 0.5, sustain: 0, release: 0.5 }
  }).connect(gain)

  // Pentatonic scale for focus-friendly melodies (no dissonance)
  const pentatonic = ['C4', 'D4', 'E4', 'G4', 'A4', 'C5', 'D5', 'E5']
  let lastIndex = 0

  const loop = new Tone.Loop((time) => {
    // Semi-random pentatonic movement (step up, down, or skip)
    const step = Math.floor(Math.random() * 3) - 1 + (Math.random() > 0.7 ? 2 : 0)
    lastIndex = Math.max(0, Math.min(pentatonic.length - 1, lastIndex + step))
    const note = pentatonic[lastIndex]
    marimba.triggerAttackRelease(note, '8n', time, 0.2 + Math.random() * 0.1)
  }, '4n')

  return {
    start() {
      Tone.getTransport().bpm.value = 90
      loop.start(0)
      Tone.getTransport().start()
    },
    stop() {
      loop.stop()
      lastIndex = 0
      marimba.dispose()
      reverb.dispose()
      delay.dispose()
      gain.dispose()
    },
    setVolume(volume: number) {
      gain.gain.value = volume * 0.3
    }
  }
}

registerTrack('xylophone', createXylophone)
```

**Step 7: Build the Instrumental track**

```ts
// src/renderer/src/audio/tracks/instrumental.ts
import * as Tone from 'tone'
import { registerTrack, type Track } from './index'

function createInstrumental(): Track {
  const reverb = new Tone.Reverb({ decay: 3, wet: 0.5 }).toDestination()
  const gain = new Tone.Gain(0.25).connect(reverb)

  // Acoustic guitar-like timbre: plucked string
  const guitar = new Tone.PluckSynth({
    attackNoise: 1.5,
    dampening: 3000,
    resonance: 0.98
  }).connect(gain)

  // Fingerpicking patterns
  const patterns = [
    ['C3', 'E3', 'G3', 'C4', 'G3', 'E3'],
    ['A2', 'C3', 'E3', 'A3', 'E3', 'C3'],
    ['F2', 'A2', 'C3', 'F3', 'C3', 'A2'],
    ['G2', 'B2', 'D3', 'G3', 'D3', 'B2']
  ]

  let patternIndex = 0
  let noteIndex = 0

  const loop = new Tone.Loop((time) => {
    const pattern = patterns[patternIndex % patterns.length]
    const note = pattern[noteIndex % pattern.length]
    guitar.triggerAttack(note, time)
    noteIndex++
    if (noteIndex >= pattern.length) {
      noteIndex = 0
      patternIndex++
    }
  }, '8n')

  return {
    start() {
      Tone.getTransport().bpm.value = 80
      loop.start(0)
      Tone.getTransport().start()
    },
    stop() {
      loop.stop()
      patternIndex = 0
      noteIndex = 0
      guitar.dispose()
      reverb.dispose()
      gain.dispose()
    },
    setVolume(volume: number) {
      gain.gain.value = volume * 0.25
    }
  }
}

registerTrack('instrumental', createInstrumental)
```

**Step 8: Import all tracks to register them**

Add to `src/renderer/src/audio/engine.ts`:

```ts
// Add at top of engine.ts
import './tracks/atmospheric'
import './tracks/electronic'
import './tracks/piano'
import './tracks/jazz'
import './tracks/xylophone'
import './tracks/instrumental'
```

**Step 9: Verify each track plays**

```bash
npm run dev
```

Test each track via DevTools console.

**Step 10: Commit**

```bash
git add src/renderer/src/audio/
git commit -m "feat: add six base mood tracks (jazz, piano, xylophone, electronic, instrumental, atmospheric)"
```

---

### Task 8: Sound Mixer UI Component

**Files:**
- Create: `src/renderer/src/components/SoundMixer.tsx`
- Modify: `src/renderer/src/App.tsx`
- Modify: `src/renderer/src/audio/engine.ts` (add exported control functions)

**Step 1: Add control functions to engine.ts**

Add these exports to `src/renderer/src/audio/engine.ts`:

```ts
import { playTrack, stopCurrentTrack } from './tracks'
import { startBinaural, stopBinaural, setBinauralVolume } from './overlays/binaural'
import { startNoise, stopNoise, setNoiseVolume } from './overlays/noise'
import type { MoodTrack, Overlay } from '../store'

export { initAudio, setMasterVolume, isAudioInitialized }

export function playMoodTrack(mood: MoodTrack): void {
  playTrack(mood)
}

export function stopMoodTrack(): void {
  stopCurrentTrack()
}

export function toggleOverlaySound(overlay: Overlay, active: boolean, volume: number): void {
  switch (overlay) {
    case 'binaural-alpha':
      active ? startBinaural('alpha', volume) : stopBinaural('alpha')
      break
    case 'binaural-theta':
      active ? startBinaural('theta', volume) : stopBinaural('theta')
      break
    case 'binaural-beta':
      active ? startBinaural('beta', volume) : stopBinaural('beta')
      break
    case 'brown-noise':
      active ? startNoise('brown', volume) : stopNoise('brown')
      break
    case 'white-pink-noise':
      active ? startNoise('pink', volume) : stopNoise('pink')
      break
    case 'rain-nature':
      // Rain will use noise as placeholder until we add samples
      active ? startNoise('white', volume) : stopNoise('white')
      break
  }
}

export function setOverlaySound(overlay: Overlay, volume: number): void {
  switch (overlay) {
    case 'binaural-alpha': setBinauralVolume('alpha', volume); break
    case 'binaural-theta': setBinauralVolume('theta', volume); break
    case 'binaural-beta': setBinauralVolume('beta', volume); break
    case 'brown-noise': setNoiseVolume('brown', volume); break
    case 'white-pink-noise': setNoiseVolume('pink', volume); break
    case 'rain-nature': setNoiseVolume('white', volume); break
  }
}
```

**Step 2: Build the SoundMixer component**

```tsx
// src/renderer/src/components/SoundMixer.tsx
import { useStore, type MoodTrack, type Overlay } from '../store'
import { initAudio, playMoodTrack, toggleOverlaySound, setOverlaySound, setMasterVolume } from '../audio/engine'

const MOOD_TRACKS: { id: MoodTrack; label: string }[] = [
  { id: 'lo-fi-jazz', label: 'Jazz' },
  { id: 'piano', label: 'Piano' },
  { id: 'xylophone', label: 'Xylo' },
  { id: 'electronic', label: 'Electronic' },
  { id: 'instrumental', label: 'Instrumental' },
  { id: 'atmospheric', label: 'Atmospheric' }
]

const OVERLAYS: { id: Overlay; label: string }[] = [
  { id: 'binaural-alpha', label: 'Alpha (10Hz)' },
  { id: 'binaural-theta', label: 'Theta (6Hz)' },
  { id: 'binaural-beta', label: 'Beta (20Hz)' },
  { id: 'brown-noise', label: 'Brown Noise' },
  { id: 'white-pink-noise', label: 'Pink Noise' },
  { id: 'rain-nature', label: 'Rain' }
]

export function SoundMixer(): React.JSX.Element {
  const activeMood = useStore((s) => s.sound.activeMood)
  const activeOverlays = useStore((s) => s.sound.activeOverlays)
  const overlayVolumes = useStore((s) => s.sound.overlayVolumes)
  const masterVolume = useStore((s) => s.sound.masterVolume)
  const setMoodTrack = useStore((s) => s.setMoodTrack)
  const toggleOverlay = useStore((s) => s.toggleOverlay)
  const setOverlayVolume = useStore((s) => s.setOverlayVolume)
  const storeMasterVolume = useStore((s) => s.setMasterVolume)

  const handleMoodChange = async (mood: MoodTrack): Promise<void> => {
    await initAudio()
    setMoodTrack(mood)
    playMoodTrack(mood)
  }

  const handleOverlayToggle = async (overlay: Overlay): Promise<void> => {
    await initAudio()
    const willBeActive = !activeOverlays.has(overlay)
    toggleOverlay(overlay)
    toggleOverlaySound(overlay, willBeActive, overlayVolumes[overlay])
  }

  const handleOverlayVolume = (overlay: Overlay, volume: number): void => {
    setOverlayVolume(overlay, volume)
    setOverlaySound(overlay, volume)
  }

  const handleMasterVolume = (volume: number): void => {
    storeMasterVolume(volume)
    setMasterVolume(volume)
  }

  return (
    <div className="w-full max-w-2xl space-y-4">
      <div className="border-t border-neutral-800 pt-4">
        <div className="text-xs text-neutral-500 uppercase tracking-widest mb-2">Base Track</div>
        <div className="flex flex-wrap gap-2">
          {MOOD_TRACKS.map((track) => (
            <button
              key={track.id}
              onClick={() => handleMoodChange(track.id)}
              className={`px-3 py-1.5 rounded text-sm font-medium transition-colors ${
                activeMood === track.id
                  ? 'bg-teal-600 text-white'
                  : 'bg-neutral-800 text-neutral-400 hover:bg-neutral-700'
              }`}
            >
              {track.label}
            </button>
          ))}
        </div>
      </div>

      <div>
        <div className="text-xs text-neutral-500 uppercase tracking-widest mb-2">Overlays</div>
        <div className="space-y-2">
          {OVERLAYS.map((overlay) => {
            const isActive = activeOverlays.has(overlay.id)
            return (
              <div key={overlay.id} className="flex items-center gap-3">
                <button
                  onClick={() => handleOverlayToggle(overlay.id)}
                  className={`w-8 h-8 rounded flex items-center justify-center text-sm transition-colors ${
                    isActive
                      ? 'bg-teal-600 text-white'
                      : 'bg-neutral-800 text-neutral-500 hover:bg-neutral-700'
                  }`}
                >
                  {isActive ? '\u25CF' : '\u25CB'}
                </button>
                <span className="text-sm text-neutral-300 w-28">{overlay.label}</span>
                <input
                  type="range"
                  min={0}
                  max={100}
                  value={overlayVolumes[overlay.id] * 100}
                  onChange={(e) => handleOverlayVolume(overlay.id, Number(e.target.value) / 100)}
                  className="flex-1 accent-teal-500"
                  disabled={!isActive}
                />
                <span className="text-xs text-neutral-500 w-10 text-right">
                  {Math.round(overlayVolumes[overlay.id] * 100)}%
                </span>
              </div>
            )
          })}
        </div>
      </div>

      <div className="flex items-center gap-3 pt-2">
        <span className="text-xs text-neutral-500 uppercase tracking-widest">Master</span>
        <input
          type="range"
          min={0}
          max={100}
          value={masterVolume * 100}
          onChange={(e) => handleMasterVolume(Number(e.target.value) / 100)}
          className="flex-1 accent-teal-500"
        />
        <span className="text-xs text-neutral-500 w-10 text-right">
          {Math.round(masterVolume * 100)}%
        </span>
      </div>
    </div>
  )
}
```

**Step 3: Add to App.tsx**

```tsx
// src/renderer/src/App.tsx
import { Timer } from './components/Timer'
import { TimerControls } from './components/TimerControls'
import { TaskInput } from './components/TaskInput'
import { FocusTip } from './components/FocusTip'
import { SoundMixer } from './components/SoundMixer'

function App(): React.JSX.Element {
  return (
    <div className="min-h-screen bg-[#0a0a0a] text-white flex flex-col items-center justify-center gap-8 p-8">
      <TaskInput />
      <FocusTip />
      <Timer />
      <TimerControls />
      <SoundMixer />
    </div>
  )
}

export default App
```

**Step 4: Verify visually and aurally**

```bash
npm run dev
```

Expected: Full UI with track selector and overlay toggles. Clicking a mood track plays audio. Toggling overlays layers sounds. Volume sliders work.

**Step 5: Commit**

```bash
git add src/renderer/src/components/SoundMixer.tsx src/renderer/src/audio/engine.ts src/renderer/src/App.tsx
git commit -m "feat: add SoundMixer component with mood tracks and overlay controls"
```

---

### Task 9: Bedrock AI Integration (Main Process)

**Files:**
- Create: `src/main/bedrock.ts`
- Modify: `src/main/index.ts`
- Create: `src/main/bedrock.test.ts`

**Step 1: Write the failing test for prompt construction and response parsing**

```ts
// src/main/bedrock.test.ts
import { describe, it, expect } from 'vitest'
import { buildPrompt, parseResponse } from './bedrock'

describe('Bedrock AI', () => {
  it('builds a prompt with the task description', () => {
    const messages = buildPrompt('Read chapter 5 of Designing Data-Intensive Applications')
    expect(messages.system).toContain('Pomodoro')
    expect(messages.system).toContain('scaffolding')
    expect(messages.system).toContain('active recall')
    expect(messages.user).toContain('Read chapter 5')
  })

  it('parses a valid AI response', () => {
    const raw = JSON.stringify({
      estimatedMinutes: 45,
      timerStructure: { workMinutes: 25, breakMinutes: 5, cycles: 2, longBreakMinutes: 15 },
      recommendedMood: 'piano',
      recommendedOverlays: ['binaural-alpha'],
      focusTips: ['Scan headings first.', 'Summarize after each section.']
    })
    const result = parseResponse(raw)
    expect(result.estimatedMinutes).toBe(45)
    expect(result.timerStructure.workMinutes).toBe(25)
    expect(result.focusTips).toHaveLength(2)
    expect(result.recommendedMood).toBe('piano')
  })

  it('throws on invalid JSON response', () => {
    expect(() => parseResponse('not json')).toThrow()
  })

  it('throws on response missing required fields', () => {
    const raw = JSON.stringify({ estimatedMinutes: 45 })
    expect(() => parseResponse(raw)).toThrow()
  })
})
```

**Step 2: Run test to verify it fails**

```bash
npx vitest run src/main/bedrock.test.ts
```

Expected: FAIL - module not found.

**Step 3: Implement the Bedrock client**

```ts
// src/main/bedrock.ts
import { BedrockRuntimeClient, InvokeModelCommand } from '@aws-sdk/client-bedrock-runtime'

const SYSTEM_PROMPT = `You are a focus and productivity assistant integrated into a Pomodoro timer app designed for people with ADHD.

Your job is to analyze a task the user wants to work on and provide:
1. An estimated time to complete the task
2. A suggested Pomodoro timer structure (work/break intervals and number of cycles)
3. A recommended background music mood
4. 1-2 actionable focus strategy tips based on learning science

LEARNING SCIENCE CONCEPTS TO APPLY:
- Scaffolding: Before diving deep, build a high-level mental map (scan titles, headings, summaries first)
- Active Recall: After each work block, try to recall key points without looking
- Spaced Repetition: For memorization tasks, suggest review intervals
- Interleaving: For practice/skill tasks, mix up problem types rather than blocking
- Chunking: Break large information into meaningful groups
- Feynman Technique: Explain concepts in simple terms to test understanding
- Elaborative Interrogation: Ask "why" and "how" questions while studying
- Pomodoro Technique: Default 25min work / 5min break, but adapt based on task type:
  - Deep reading/study: 15-20 min work blocks (attention fades faster)
  - Creative/coding work: 45-50 min blocks (flow state benefits)
  - Review/light tasks: 25 min standard blocks

MUSIC MOODS (pick one):
- lo-fi-jazz: Good for reading, writing, light creative work
- piano: Good for deep focus, studying, contemplation
- xylophone: Good for repetitive tasks, data entry, organizing
- electronic: Good for coding, technical work, high energy tasks
- instrumental: Good for writing, brainstorming, calm focus
- atmospheric: Good for deep thinking, complex problem solving, meditation

OVERLAY OPTIONS (suggest 0-2):
- binaural-alpha: 10Hz alpha waves for relaxed focus
- binaural-theta: 6Hz theta waves for creativity and insight
- binaural-beta: 20Hz beta waves for alertness and concentration
- brown-noise: For masking distractions
- white-pink-noise: For consistent background masking
- rain-nature: For calming atmosphere

Focus tips should be SPECIFIC to the task, not generic. Reference the actual task content. For example:
- For "Read chapter 5 of DDIA": "Scan the chapter headings and diagrams first to build a mental scaffold before reading paragraph by paragraph."
- For "Write API docs": "Start with the endpoint signatures and one-line descriptions — fill in details in the second pass."
- For "Study for math exam": "Alternate between problem types (interleaving) rather than doing all of one type — this builds flexible problem-solving."

RESPOND WITH ONLY A JSON OBJECT (no markdown, no backticks):
{
  "estimatedMinutes": <number>,
  "timerStructure": {
    "workMinutes": <number>,
    "breakMinutes": <number>,
    "cycles": <number>,
    "longBreakMinutes": <number>
  },
  "recommendedMood": "<mood-id>",
  "recommendedOverlays": ["<overlay-id>"],
  "focusTips": ["<tip1>", "<tip2>"]
}`

export interface AISuggestion {
  estimatedMinutes: number
  timerStructure: {
    workMinutes: number
    breakMinutes: number
    cycles: number
    longBreakMinutes: number
  }
  recommendedMood: string
  recommendedOverlays: string[]
  focusTips: string[]
}

export function buildPrompt(taskDescription: string): { system: string; user: string } {
  return {
    system: SYSTEM_PROMPT,
    user: `My task: ${taskDescription}`
  }
}

export function parseResponse(raw: string): AISuggestion {
  let parsed: any
  try {
    parsed = JSON.parse(raw)
  } catch {
    throw new Error(`Failed to parse AI response as JSON: ${raw.slice(0, 200)}`)
  }

  if (
    typeof parsed.estimatedMinutes !== 'number' ||
    !parsed.timerStructure ||
    typeof parsed.timerStructure.workMinutes !== 'number' ||
    !parsed.recommendedMood ||
    !Array.isArray(parsed.focusTips)
  ) {
    throw new Error('AI response missing required fields')
  }

  return parsed as AISuggestion
}

let client: BedrockRuntimeClient | null = null

function getClient(): BedrockRuntimeClient {
  if (!client) {
    client = new BedrockRuntimeClient({
      region: process.env.AWS_REGION || 'us-east-1'
    })
  }
  return client
}

export async function getTaskSuggestion(taskDescription: string): Promise<AISuggestion> {
  const { system, user } = buildPrompt(taskDescription)
  const bedrockClient = getClient()

  const command = new InvokeModelCommand({
    modelId: 'us.anthropic.claude-sonnet-4-6-v1',
    contentType: 'application/json',
    accept: 'application/json',
    body: JSON.stringify({
      anthropic_version: 'bedrock-2023-05-31',
      max_tokens: 1024,
      system,
      messages: [{ role: 'user', content: user }]
    })
  })

  const response = await bedrockClient.send(command)
  const responseBody = JSON.parse(new TextDecoder().decode(response.body))
  const text = responseBody.content[0].text

  return parseResponse(text)
}
```

**Step 4: Run tests to verify they pass**

```bash
npx vitest run src/main/bedrock.test.ts
```

Expected: All 4 tests pass.

**Step 5: Commit**

```bash
git add src/main/bedrock.ts src/main/bedrock.test.ts
git commit -m "feat: add Bedrock AI client with prompt construction and response parsing"
```

---

### Task 10: IPC Bridge

**Files:**
- Create: `src/main/ipc.ts`
- Modify: `src/main/index.ts`
- Modify: `src/preload/index.ts`

**Step 1: Create IPC handlers**

```ts
// src/main/ipc.ts
import { ipcMain } from 'electron'
import { getTaskSuggestion } from './bedrock'

export function registerIpcHandlers(): void {
  ipcMain.handle('get-task-suggestion', async (_event, taskDescription: string) => {
    try {
      const suggestion = await getTaskSuggestion(taskDescription)
      return { success: true, data: suggestion }
    } catch (error) {
      console.error('AI suggestion error:', error)
      return {
        success: false,
        error: error instanceof Error ? error.message : 'Unknown error'
      }
    }
  })
}
```

**Step 2: Register handlers in main/index.ts**

Add to `src/main/index.ts` (in the app.whenReady or equivalent setup):

```ts
import { registerIpcHandlers } from './ipc'

// Add after app.whenReady() or in the app initialization:
registerIpcHandlers()
```

**Step 3: Expose IPC in preload**

Update `src/preload/index.ts` to expose the invoke method. The electron-vite template likely already has `contextBridge` and `ipcRenderer` exposed. Verify the preload exposes:

```ts
import { contextBridge, ipcRenderer } from 'electron'

contextBridge.exposeInMainWorld('electron', {
  ipcRenderer: {
    invoke: (channel: string, ...args: any[]) => ipcRenderer.invoke(channel, ...args)
  }
})
```

**Step 4: Add type declarations for the renderer**

Create or update `src/renderer/src/env.d.ts`:

```ts
interface Window {
  electron: {
    ipcRenderer: {
      invoke(channel: string, ...args: any[]): Promise<any>
    }
  }
}
```

**Step 5: Wire TaskInput to use IPC**

Update the `handleSubmit` in `src/renderer/src/components/TaskInput.tsx`:

```tsx
const applyAISuggestion = useStore((s) => s.applyAISuggestion)

const handleSubmit = async (e: React.FormEvent): Promise<void> => {
  e.preventDefault()
  if (!input.trim() || isLoading) return
  setTask(input.trim())
  setLoading(true)
  try {
    const result = await window.electron.ipcRenderer.invoke('get-task-suggestion', input.trim())
    if (result.success) {
      applyAISuggestion(result.data)
    } else {
      console.error('AI suggestion failed:', result.error)
      setLoading(false)
    }
  } catch (error) {
    console.error('IPC error:', error)
    setLoading(false)
  }
}
```

**Step 6: Verify end-to-end**

```bash
npm run dev
```

Type a task, hit Enter. Should see loading spinner, then AI suggestion populates the timer and focus tips. Requires valid AWS credentials.

**Step 7: Commit**

```bash
git add src/main/ipc.ts src/main/index.ts src/preload/index.ts src/renderer/src/components/TaskInput.tsx src/renderer/src/env.d.ts
git commit -m "feat: wire IPC bridge between renderer and Bedrock AI"
```

---

### Task 11: Keyboard Shortcuts

**Files:**
- Modify: `src/renderer/src/App.tsx`

**Step 1: Add global keyboard handler**

```tsx
// src/renderer/src/App.tsx
import { useEffect } from 'react'
import { Timer } from './components/Timer'
import { TimerControls } from './components/TimerControls'
import { TaskInput } from './components/TaskInput'
import { FocusTip } from './components/FocusTip'
import { SoundMixer } from './components/SoundMixer'
import { useStore } from './store'
import { setMasterVolume, initAudio } from './audio/engine'

function App(): React.JSX.Element {
  const startTimer = useStore((s) => s.startTimer)
  const pauseTimer = useStore((s) => s.pauseTimer)
  const isRunning = useStore((s) => s.timer.isRunning)
  const masterVolume = useStore((s) => s.sound.masterVolume)
  const setStoreMasterVolume = useStore((s) => s.setMasterVolume)

  useEffect(() => {
    const handleKeyDown = async (e: KeyboardEvent): Promise<void> => {
      // Don't capture keys when typing in input
      if ((e.target as HTMLElement).tagName === 'INPUT') return

      switch (e.code) {
        case 'Space':
          e.preventDefault()
          if (isRunning) pauseTimer()
          else startTimer()
          break
        case 'Escape':
          useStore.getState().resetTimer()
          break
        case 'ArrowUp':
          e.preventDefault()
          const volUp = Math.min(1, masterVolume + 0.05)
          setStoreMasterVolume(volUp)
          await initAudio()
          setMasterVolume(volUp)
          break
        case 'ArrowDown':
          e.preventDefault()
          const volDown = Math.max(0, masterVolume - 0.05)
          setStoreMasterVolume(volDown)
          await initAudio()
          setMasterVolume(volDown)
          break
      }
    }

    window.addEventListener('keydown', handleKeyDown)
    return () => window.removeEventListener('keydown', handleKeyDown)
  }, [isRunning, masterVolume, startTimer, pauseTimer, setStoreMasterVolume])

  return (
    <div className="min-h-screen bg-[#0a0a0a] text-white flex flex-col items-center justify-center gap-8 p-8">
      <TaskInput />
      <FocusTip />
      <Timer />
      <TimerControls />
      <SoundMixer />
    </div>
  )
}

export default App
```

**Step 2: Verify**

```bash
npm run dev
```

Expected: Space pauses/resumes timer (when not in input), Escape resets, Up/Down adjusts volume.

**Step 3: Commit**

```bash
git add src/renderer/src/App.tsx
git commit -m "feat: add keyboard shortcuts (space, escape, arrow keys)"
```

---

### Task 12: Integration & Polish

**Files:**
- Modify: `src/renderer/src/App.tsx` (ensure sound starts/stops with timer)
- Modify: `src/renderer/src/components/Timer.tsx` (break notifications)

**Step 1: Connect sound playback to timer lifecycle**

Add an effect in `App.tsx` that starts the selected mood track when the timer starts and quiets it during breaks:

```tsx
// Add to App.tsx, inside the App function:
const activeMood = useStore((s) => s.sound.activeMood)
const isBreak = useStore((s) => s.timer.isBreak)

useEffect(() => {
  if (isRunning) {
    initAudio().then(() => {
      playMoodTrack(activeMood)
    })
  }
}, [isRunning, activeMood])
```

Import `playMoodTrack` from the audio engine.

**Step 2: Add break-mode volume reduction**

When `isBreak` changes to true, reduce master volume by 50%. When it goes back to false, restore:

```tsx
useEffect(() => {
  if (!isRunning) return
  if (isBreak) {
    setMasterVolume(masterVolume * 0.5)
  } else {
    setMasterVolume(masterVolume)
  }
}, [isBreak, isRunning])
```

**Step 3: Verify full flow**

```bash
npm run dev
```

Test: Enter a task → AI suggests → Start timer → Music plays → Timer reaches 0 → Break mode (softer sound) → Work resumes → Tips rotate.

**Step 4: Commit**

```bash
git add src/renderer/src/App.tsx
git commit -m "feat: connect sound playback to timer lifecycle with break volume reduction"
```

---

### Task 13: Final Testing & Cleanup

**Step 1: Run all tests**

```bash
npm test
```

Expected: All tests pass.

**Step 2: Run the app and do a full manual test**

```bash
npm run dev
```

Checklist:
- [ ] App opens with cursor in task input
- [ ] Typing a task and hitting Enter triggers AI call
- [ ] AI suggestion populates timer, tips, and mood
- [ ] Timer counts down correctly
- [ ] Focus tips display large then fade
- [ ] All 6 mood tracks play
- [ ] All overlay toggles work with volume control
- [ ] Binaural beats produce stereo difference (test with headphones)
- [ ] Keyboard shortcuts work (Space, Escape, Up/Down)
- [ ] Break transitions work with volume reduction
- [ ] Master volume control works

**Step 3: Commit any fixes**

```bash
git add -A
git commit -m "fix: address issues found during integration testing"
```
