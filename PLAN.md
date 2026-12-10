# Time Zone Clock: Requirements and Plan

A web app that shows a real analog clock with colored "time zones" painted on the face, so a child with ADHD can see time passing as the minute hand moves through the colors. Based on the dry-erase clock practice (screen time, 10-minute warning, 5-minute future plan).

## 1. Goals

- Make time visible: the child should know where they are in the session at a glance, without reading numbers.
- Make transitions predictable: the warning and wind-down phases are visible from the start, so the end is never a surprise.
- Simple enough for a parent to set up in under 10 seconds.

## 2. Users

- **Child (viewer):** looks at the clock. Never needs to touch it.
- **Parent (setter):** picks duration or end time, starts the session.

## 3. Functional requirements

### 3.1 Clock face
- Real analog clock showing the current local time, always running.
- Large, bold numbers 1 to 12; minute tick marks around the edge.
- Clear hour hand (short, thick) and minute hand (long, thinner, contrasting color). Optional second hand, off by default to reduce distraction.
- Fills most of the screen; readable from across the room.

### 3.2 Colored zones
Painted as wedges on the clock face, starting at the current minute-hand position when the session starts:

| Zone | Default length | Color | Meaning |
|---|---|---|---|
| Main | 30 min (or remainder) | Warm yellow | Activity time (e.g. video games) |
| Warning | 10 min | Red | Last 10 minutes |
| Future plan | 5 min | Blue-gray | Turn off, get ready for next task |

- Zones are computed from real clock time, not a countdown. Example: start at 4:12 with 45 min → yellow 4:12 to 4:42, red 4:42 to 4:52, blue-gray 4:52 to 4:57.
- Zones are drawn on the minute track (the minute hand sweeps through them).
- Already-passed portion of a zone fades out, so only remaining time is colored.

### 3.3 Setting the time
Two ways, parent's choice:
- **Duration:** quick buttons (15, 30, 45, 60 min) plus a custom value.
- **End time:** pick a clock time (e.g. 5:00). App works backward: blue-gray is the last 5 min, red the 10 before that, yellow fills the rest from now.

Rules for session length:
- Maximum 60 min in v1 (zones would overlap if the minute hand laps the clock). End times more than 60 min away are rejected with a clear message.
- Minimum 5 min.
- Blue-gray is always the last 5 min. Red is 10 min whenever possible. Yellow gets the rest.
- Under 15 min: keep 5 min blue-gray, red gets whatever is left (up to 10), yellow is dropped. Example: 12 min = 7 red + 5 blue-gray.

### 3.4 Future plan note
- Optional text label (like the sticky note in the photo): "Shut off computer and start homework."
- Shown next to the clock, larger and highlighted once the blue-gray zone starts.

### 3.5 Presets
- Save named setups: "Video games" (45 min, note "Dinner next"), "Morning routine" (end time 7:45, note "Shoes on, out the door").
- One tap to start a preset. Stored in the browser (no account).

### 3.6 Session states
- Idle: plain clock, setup panel visible.
- Running: clock with zones, setup panel hidden, small Stop/Edit button.
- Finished: zones cleared, gentle "Time's up" message with the note.

### 3.7 Screen and cues
- v1: screen stays awake while a session is running (Wake Lock API). Needed because phones and tablets dim and lock.
- Soft chime at zone changes (off by default): two notes when red starts, three when blue-gray starts, a soft chord at the end. Added after v1.

## 4. Non-functional requirements

- Target device: a dedicated phone or tablet propped near the activity. Works in portrait and landscape; clock fills the screen.
- Touch-friendly setup controls (large buttons). Also works on desktop browsers.
- Add to Home Screen support so it opens full screen like an app.
- No login, no server, no data leaves the device.
- Works offline after first load (installable PWA, phase 2).
- Calm visual design: no flashing, no countdown digits by default.
- Survives page reload: running session is restored from browser storage.

## 5. Tech approach

- Single-page app: plain HTML, CSS, JavaScript. No framework needed.
- Clock drawn as SVG (sharp at any size, easy to paint wedges).
- Updates once per second from the device clock.
- Settings and presets in `localStorage`.
- Host for free on GitHub Pages from this repo.

## 6. Build plan

1. **Clock:** SVG analog clock with numbers, ticks, hands, ticking in real time.
2. **Zones:** draw the three wedges from a start time and duration; fade passed time.
3. **Setup panel:** duration buttons, custom duration, end-time picker, Start/Stop.
4. **Future plan note** and finished state.
5. **Persistence:** restore running session on reload; save presets.
6. **Phone/tablet polish:** wake lock, portrait and landscape layouts, Add to Home Screen, contrast check.
7. **Deploy** to GitHub Pages and test on the actual device your son uses.
8. **Phase 2:** offline support. (Chimes done.)

## 7. Decisions

1. Sessions capped at 60 min in v1.
2. Under 15 min: 5 min blue-gray is always kept.
3. Main zone color: warm yellow.
4. Red and blue-gray stay 10 and 5 min whenever possible.
5. Runs on a separate phone or tablet.
