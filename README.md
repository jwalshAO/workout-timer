# Workout Timer

Audio-first interval timer for circuit workouts. Single static HTML file — runs in any modern browser.

**Live:** https://jwalshao.github.io/workout-timer/

## Features

- Build a library of named exercises
- Save named workouts: pick exercises, set work / rest / cycles / inter-cycle rest
- Audio-driven run screen with spoken countdown:
  - 5-second pre-roll: *"Up next, [exercise], starting in… Three… Two… One"*
  - End of work: *"Three… Two… One… Up next, [next exercise]"*
  - Or *"Rest for N seconds"* between cycles, *"Workout complete"* at the end
- 1-second pacing on each spoken number — no rushed mumble
- Voice picker + speech-rate slider
- Wake Lock keeps the screen on during a workout

## iPhone setup for best voice

Settings → Accessibility → Spoken Content → Voices → English → download a **Premium** or **Enhanced** voice (e.g. *Samantha Premium*, *Evan Premium*). Then open the app, tap the Voice tab, and pick that voice.

(Note: iOS Siri voices aren't exposed to web apps. Premium / Enhanced are the best web-accessible quality.)

## Tech

- Single `index.html`, no build step
- Web Speech API for voice
- Web Audio API (currently unused after the spoken-countdown switch — kept for possible future beep mode)
- Wake Lock API
- localStorage for persistence — each device has its own library
