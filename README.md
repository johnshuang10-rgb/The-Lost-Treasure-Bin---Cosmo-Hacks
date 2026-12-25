# The Lost Treasure Bin

**Cosmo Hacks 2026 — Middle/High School division**  
**Theme:** Tech for Student & Community Life  
**Live demo:** https://lost-treasure-bin-acme-7749.vercel.app/

School lost-and-found bins overflow while owners walk past. Digging through a pile is slow, embarrassing, and staff still cannot prove an item belongs to the person claiming it.

The Lost Treasure Bin turns that pile into a rescue mission: a real lost-and-found workflow wrapped in a fast 3D elemental racing game.

## The real workflow

1. A student finds an item, photographs it with a phone, taps the school room where it was found, and records a hidden detail only the owner would know.
2. The owner searches the Bin and starts a claim check.
3. A deterministic match score explains why an item may be theirs.
4. They must answer the hidden-detail question. A wrong answer keeps the item in the Bin.
5. A correct answer produces a pickup code and label, then stamps **TREASURE RETURNED**.
6. Unclaimed items enter a 30-day donate sweep instead of sitting forever.

No student names or accounts are needed for the demo workflow.

## The game

Race a fictional luxury car through five zones — **Dune, Water, Fire, Earth, and Air** — rescue eight lost items, and deliver them to the Treasure Bin.

- `W` / `S`: accelerate and brake
- `A` / `D`: steer
- `SPACE`: nitro boost
- `SHIFT`: drift
- `C`: chase, hood, and first-person cockpit cameras
- `P`: autopilot demo

The autopilot demo is built for judges: it drives, collects items, completes the hidden-detail claim, then fills the report-found form using a real-life hoodie photograph supplied by Johnson Huang.

## Technical highlights

- Three.js 3D spline track, original code-built luxury car, five AI rival racers
- Arcade vehicle physics: drifting, bumping, ramps, gravity, landing impact, suspension, crash damage and rust
- Intelligent bots with racing lines, overtaking, defending, avoidance, nitro use and recovery
- Procedural terrain and materials: noise, normal and roughness maps, displacement, texture splatting, ambient occlusion
- Clearcoat metal-flake paint, dynamic reflections, soft shadows, fog, bloom-style glow, ACES tone mapping
- Water caustics, bioluminescence, splash ripples, heat haze, god rays, volumetric-style drift smoke and motion-blur effects
- Realistic zone weather: no rain in the hot Dune or Fire zones; clouds build before rain elsewhere
- Sand builds on the car and is washed off in water or rain
- Deterministic claim rules, WebAudio sound, touch controls and a judge guide

Some advanced graphics terms are implemented as web-feasible procedural equivalents rather than literal photoscanned assets or full offline rendering.

## Run locally

Serve this folder with any static web server, then open `index.html` through that server. For example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

The shipped item images are embedded in `index.html` so the repository version runs without missing binary assets. Three.js is vendored in `vendor/three.module.js`, with a CDN fallback in the page.

## Built with

HTML, CSS, JavaScript, Three.js, Web Audio API, Vercel.

## Contribution

Johnson Huang, solo: concept, design direction, Blender item models, real-life hoodie photograph, demo footage, feedback, testing and final decisions.

## AI disclosure

AI tools assisted with coding, research, debugging, design critique and demo narration/music preparation. Johnson directed the concept and design, supplied original models, photograph and footage, tested the project and made final decisions. Claim matching uses deterministic rules in the code.

## Credits and licences

See [CREDITS.md](CREDITS.md). Original code is MIT licensed; Johnson's supplied images/models and third-party components remain under their respective rights and licences.
