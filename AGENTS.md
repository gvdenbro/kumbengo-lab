# Kumbengo Lab

Kora tablature site for learning pieces. Astro + React frontend, Python MIDI→kora generator.

## Navigation

- Piece YAMLs: `src/content/pieces/` (schema + validation in `src/content.config.ts`, `src/lib/piece.ts`)
- Kora tunings (single source of truth — generator reads this too): `src/data/tunings.yaml`
- MIDI converter + tests: `tools/midi2kora.py`, `tools/test_midi2kora.py`
- Player logic + tests (playback, regions, lookahead): `src/lib/player-logic.ts`, `src/lib/player-logic.test.ts`

## Commands

```bash
npm test                 # TS/vitest (node, via mise)
uv run --with pytest --with mido --with pyyaml --with rapidfuzz pytest tools/ -q   # Python
```

Note: `tools/midi2kora.py` is a PEP 723 script — pytest needs the `--with` flags above to resolve its imports.
