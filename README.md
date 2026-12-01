# patchlist

A plain-text format for describing how a music studio's gear is wired together: which cable runs from which jack on one device to which jack on another, and what it carries.

Status: early draft. Nothing is settled beyond the direction in `CLAUDE.md`.

## Idea

- One YAML file is the source of truth: the devices in the studio, and the connections between their jacks.
- People don't have to write it by hand. They can describe their wiring to any chat agent, which writes the file by following this format's documentation.
- Views are generated from the file: a table for checking, and later Mermaid, Graphviz, Pd or Max for Live patches for drawing.

```yaml
devices:
  BeatStep Pro: { brand: Arturia, model: BeatStep Pro }
  SR-16:        { brand: Alesis, model: SR-16 }

connections:
  - from: { device: BeatStep Pro, jack: MIDI OUT }
    to:   { device: SR-16, jack: MIDI IN }
```

## Licence

MIT. See `LICENSE`.
