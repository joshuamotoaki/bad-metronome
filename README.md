# Imperfect Drummer

A metronome that simulates an unstable human drummer. The tempo gradually drifts up and down within a configurable range, helping musicians practice staying in sync when the beat isn't perfectly steady.

## Usage

Open `index.html` in any browser. No install needed.

## Controls

- **Target BPM** - Base tempo (40-240)
- **Drift %** - How much the tempo can wander (0-20%)
- **Pattern** - Subdivision per beat:
  - Single (1 hit)
  - Taka (2 hits)
  - Takita (3 hits/triplets)
  - Takadimi (4 hits/16ths)
- **Sound** - Click sound type (Taka, Wood, Hi-Hat, Rim, Kick, Tone, Click)

## How the drift works

Each beat, the tempo nudges randomly by a small amount, constrained within the drift range. There's also a slight pull back toward the target BPM, simulating a drummer who speeds up, notices, and tries to correct. This creates natural-feeling tempo fluctuation rather than random jumps.
