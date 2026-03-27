# RideScore — 90-Second Technical Demo Script

A tight, screen-recording-ready walkthrough of the RideScore dashboard.
Target runtime: ~90 seconds.

---

**[0:00–0:10] Hook**
Open on the live dashboard at `ridescore.vercel.app`.
"This is RideScore — a two-wheeler driving-behavior scoring system that runs an
entire IMU signal-processing pipeline in the browser. No server, no ML framework."

**[0:10–0:30] The India problem**
Hit Play to start the ride replay.
"Indian roads throw potholes and speed breakers that look exactly like aggressive
riding to a raw accelerometer. Watch the FFT panel — our Spectral Energy Ratio
splits rider dynamics under 5 Hz from road vibration above 10 Hz."

**[0:30–0:55] The pipeline live**
Point at the waveform and orientation displays.
"Raw IMU comes in at 50 Hz. A Madgwick AHRS filter recovers lean angle in real
time. A 128-sample ring buffer feeds the FFT, which classifies the surface as
SMOOTH, MODERATE, or ROUGH — and reduces scoring penalties when road energy
dominates."

**[0:55–1:15] The score**
Highlight the score gauge and sub-score bars.
"Six sub-scores — speed, braking, cornering, throttle, road awareness, hazard —
are crash-weighted from MoRTH 2023 fatality data, where 68% of two-wheeler deaths
trace back to overspeeding. They combine into one EMA-smoothed behavior score."

**[1:15–1:30] Close**
Switch to the 'For OEMs' view.
"The whole pipeline runs in under a millisecond per cycle and fits in 15 KB Flash
on a Cortex-M4 — ready for firmware-only deployment on OBD-2B bikes today.
That's RideScore."

---

### Recording checklist
- 1080p, browser zoom at 100%, hide bookmarks bar.
- Pre-load the page so data is cached before recording.
- Start the replay paused; press Play on cue at 0:10.
- Keep cursor movements deliberate — point, don't wave.
