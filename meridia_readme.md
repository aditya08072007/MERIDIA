# MERIDIA // PS-7 — 3D Ground Station Pass Scheduler

Interactive Three.js + Tailwind CSS satellite ground-station pass booking, conflict/turnaround validation, automatic rerouting, and dynamic scenario command console.

## Features
- **Real 3D Earth & Starfield**: Three.js orbital scene with NASA 2048px textures, cloud layer, and multi-spectral stars.
- **12U CubeSat Hardware Model**: Aluminum cage frame, gold MLI foil bus, dual payload cameras, S-band dish, and solar wings.
- **Booking & Constraint Engine**: Validates RF bands (`S-Band`, `X-Band`, `Ka-Band`), terrain masks, 5-minute turnaround buffers, weather outages, and emergency preemption.
- **12-Hour UTC Gantt & Audit Log**: Live station outage/storm toggles, JSON scenario import/export, and decision logs.

## GitHub Pages Deployment
1. Upload `index.html`, `README.md`, and `.gitignore` to a new GitHub repository.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch** (`main` / `/root`) and save.