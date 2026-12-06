# patchlist

A plain-text format for a music studio's hardware and cabling: its devices, and which cable runs from which jack on one to which jack on another.

**Status: draft.** The core is in use, but nothing is final yet, and there's no validator. Feedback is welcome.

```yaml
devices:
  "BeatStep Pro": { brand: "Arturia", model: "BeatStep Pro" }
  "SR-16":        { brand: "Alesis", model: "SR-16" }

connections:
  - from: { device: "BeatStep Pro", jack: "MIDI OUT" }
    to:   { device: "SR-16", jack: "MIDI IN" }
```

## The idea

- **A YAML file** lists the devices in a studio and the cables between their jacks, named as printed on the panels.
- **You don't have to write it by hand.** Describe your cables to a chat app and have it write the file: paste in [the agent brief](docs/agent-brief.md) first.
- **Other things are made from it:** a table for checking, answers about your setup, and later diagrams and Pd or Max patches.

## More

- [The agent brief](docs/agent-brief.md): the rules in short, for a chat app writing a file.
- [The format](docs/spec.md): the design so far, what real files have shown, and what's still open.

## Licence

MIT. See [`LICENSE`](LICENSE).
