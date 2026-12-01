# Skill

A collection of agent skills.

## Contents

- [`reelforge.zip`](./reelforge.zip) — Archive containing the **reelforge** skill and Remotion + Three.js reel generation engine.

### About `reelforge`

`reelforge` is an AI agent skill (with MIT license) for creating animated 9:16 reels:
- **Reference measurement (`tools/refmeasure.py`):** Analyzes a reference reel at 30 fps (cuts, camera moves, lighting, pacing, and sound) to build a style playbook.
- **Script, voice & 3D rendering (`tools/reel.mjs`, `src/`):** Generates scripts, records voiceovers (via ElevenLabs), builds 3D shots with Remotion + Three.js, mixes audio (`tools/mix.py`), and runs quality checks (`tools/qa.py`, `tools/whistle.py`).
- **Included example:** `reels/trading-demo/` with 14 3D places under `src/places/trading/`.

#### Quick Setup

```bash
unzip reelforge.zip
cd reelforge
npm install
pip install -r requirements.txt
```

See `reelforge/README.md` and `reelforge/SKILL.md` inside the archive for full requirements and usage instructions.
