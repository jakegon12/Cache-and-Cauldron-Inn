# The Cache & Cauldron Inn

An educational browser simulation of a three-level cache hierarchy, presented as a humorous tavern and dungeon game.

## Development

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Run automated tests:

```bash
npm test
```

## Current status

This is the initial project scaffold. The next implementation milestone is to complete the cache model and hierarchy lookup before expanding the browser interface.

## Planned areas

- `src/cache.js`: address decomposition, cache sets, and LRU behavior
- `src/hierarchy.js`: L1/L2/L3/main-memory lookup and inclusive fills
- `src/statistics.js`: hit rates, misses, cycles, and averages
- `src/scenarios.js`: educational preset sequences
- `src/encounters.js`: deterministic themed encounters
- `src/main.js`: browser controls and rendering
- `tests/`: automated behavior tests
