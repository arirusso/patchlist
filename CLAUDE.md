# patchlist

A notation for how a music studio's gear is wired together, meant to be published as a standard later. Design started Nov 23, 2026.

## Relationship to studio-agent

The two are closely related for now. studio-agent (a Q&A agent over studio gear manuals) is the first consumer, and real questions from it should shape this format. But patchlist must stand on its own: elsewhere in this repo, write about consumers in general ("a program that needs X would …"). studio-agent's own decisions, such as where it keeps the file, belong in its repo.

This section is temporary: remove it once patchlist stands on its own, at the latest before it is published.

## Sketch of a file

Illustrative only: jack names are not checked against the manuals, and nothing here is final syntax.

```yaml
devices:
  BeatStep Pro:   { brand: Arturia, model: BeatStep Pro }
  SR-16:          { brand: Alesis, model: SR-16 }
  Drum Bus Mixer: { brand: ART, model: MX822 }
  Computer:
  MIDIHub:        { brand: Blokas, model: MIDIHub }
  Patchbay A:     { type: patchbay, points: 24, normalling: half, overrides: { 7: thru } }

connections:
  - from: { device: BeatStep Pro, jack: MIDI OUT }      # no type = simple
    to:   { device: SR-16, jack: MIDI IN }

  - type: usb
    host:       { device: Computer, jack: USB 1 }
    peripheral: { device: MIDIHub, jack: USB }

  - from: { device: SR-16, jack: LEFT/MONO }
    to:   { device: Patchbay A, jack: REAR TOP 1 }
```

## Settled decisions

### Core model: nets

- A **net** is an unordered set of ends joined electrically. An end is a device, a jack and an optional role (`in`, `out`; omitted for two-way jacks such as USB).
- Direction belongs to the end (ultimately to the jack), not to the connection. Within one net, every `out` drives every `in`. This is the electronics netlist model; Pd and Max likewise put direction on inlets and outlets.
- Everything people write is shorthand that a normaliser expands to nets. Views, agent tools and emitters only ever see nets.

### File shape

- One YAML file is the source of truth, with explicit fields and no mini-language inside strings. Rejected: compact strings such as `BeatStep Pro: MIDI OUT -> SR-16: MIDI IN` (jack names contain `/` and `:`, so the string needs its own parser that YAML doesn't check), and Mermaid as the source (no formal grammar, no maintained parser).
- Two top-level keys: `devices` (a mapping) and `connections` (a list).
- **Device keys, jack names, brands and models are strings.** YAML changes the type of some unquoted values. A YAML 1.2 loader such as `ruamel.yaml` fixes only the booleans:

  | Unquoted value | YAML 1.1 (PyYAML) | YAML 1.2 |
  |---|---|---|
  | `On`, `Off`, `Yes`, `No` | boolean | string |
  | `1` | int | int |
  | `1.10` | float 1.1 | float 1.1 |

  So loaders must turn these fields back into strings, whichever YAML version they use, and the docs tell writing agents to quote them. Patchbay `overrides` keys are point numbers, so integers are correct there.

### Devices

- Declared once in `devices`. The key is the device's readable name and also its id; ends refer to it by that key. A rename is a find-and-replace, which the agent maintaining the file can do.
- `brand` and `model` are optional. They are the key into a device library later, which will own their canonical spelling. A device with neither (`Computer:`) is valid; its jacks are then free text and can't be checked, so validation warns rather than fails.
- Two devices of the same model are told apart by their keys (`Drum Bus Mixer`, `Keys Mixer`).
- Duplicate keys: the YAML spec forbids them, but PyYAML silently keeps the last one. The loader or validator must reject them.
- No separate `name` field in v1.

### Jack names

- The label printed on the panel, plus the section labels needed to make it unique on that device: `MIDI IN`, `INPUTS 3`, `REAR TOP 1`.
- Free text until a device library holds canonical names; after that, the file must match the library.

### No signal type on connections

- What a cable carries is not part of the wiring. Signal kind (MIDI, line audio, CV, USB) is a property of the jack, and sometimes of its setting; it will live in the device library. Content (clock, notes, transport) is device configuration and out of scope.
- The same cable can carry audio, CV or gate, so the cable can't say.
- Cost: v1 files have topology only. A program that needs signal kind must get it elsewhere, for example from jack names or the device's documentation, at extra cost per question. An optional signal hint on an end can be added if real use shows the need.
- A signal hint would answer signal-kind questions ("what feeds audio into the mixer?"), not content questions ("what carries clock to the drum machine?"). A hint would say `midi`, not `clock`; content depends on device settings, so a program answering such questions needs another source, such as the device's documentation or configuration, whatever this format does.

### Cable types

- A connection may name a `type`, which defines its end names and how they expand to nets. Types are data in a cable-type library, not grammar, so adding one needs no parser change.
- v1 types:

  | Type | Ends | For |
  |---|---|---|
  | none / `simple` | `from`, `to` | most cables; `from` is `out`, `to` is `in` |
  | `link` | `a`, `b` | two-way links with no host/device asymmetry (Ethernet, MIDI 2.0) |
  | `usb` | `host`, `peripheral` | USB; data goes both ways, but host vs peripheral is a real asymmetry |
  | `custom` | raw nets | anything not yet in the library |

- One cable may carry several nets. An insert Y-cable is two nets (tip: send, ring: return). Splitters, snakes and breakouts are the same idea.
- Add `insert-y`, `splitter`, `snake` and others only when a real cable needs them. Stereo pairs are two `simple` entries for now.
- Rejected: list-valued `from`/`to`. Lists on both ends need a pairing rule: zip silently swaps routes when one list is reordered, and product invents routes (an insert would gain INSERT→INSERT).

### Device types

- Same pattern as cable types: data, not grammar. A device type describes connections inside the device, so path-finding can go through it, and can generate the device's jack names.
- Most gear is an endpoint and needs no type. Types are for pass-through devices: patchbay, MIDI thru box, USB hub, passive mult.
- v1 type: `patchbay`, with `points`, a default `normalling` mode and per-point `overrides` (many patchbays set normalling per point, for example with flippable cards). It generates `FRONT TOP 1` … `REAR BOTTOM n`.
- Patchbay jack names follow the unit's own rows (what the manufacturer calls top), not how it is mounted, so normalling rules and manual references stay correct on an inverted unit. Mounting can be an optional note (`mounted: inverted`).

### Layers

| Layer | Example | Who sees it |
|---|---|---|
| Typed cable in the file | `type: usb` | people, dictating agents |
| Cable-type library | `usb` → one net, `host` and `peripheral` ends | the normaliser |
| Device in the file | `Patchbay A: { model: … }` | people, dictating agents |
| Device library (a model) | a specific 48-point patchbay | the normaliser, validators |
| Device type (generic) | `patchbay` with `points` | the normaliser |
| Nets | ends with roles | views, tools, emitters |

### Around the format

- **Authoring:** a person describes their wiring to any chat agent, which writes the file from the documented format. No custom agent needed. The published docs must therefore list the cable types, device types and their end names, give the jack-naming rule and include example files; a schema or validator comes later. The first draft of these docs is `docs/agent-brief.md`; keep it in step with this file.
- **Views are generated, one way:** source file → normaliser → nets → one emitter per view (table, Mermaid, Graphviz, Pd, Max for Live). Edits made in a generated view are lost on regeneration; storing layout or importing back are later options. Emitters turn device keys into identifiers without spaces; the spec must state that rule and what happens when two keys collide.
- **Linking to outside data:** a program that links devices to outside data (manuals, a product database) should key on `model` (or brand + model), not the device key. Two units of one model have different keys but share the same outside data, so matching on keys would report both as missing. Devices with no `model` have no such link. The link is by name only, so renaming either side breaks it silently unless the program checks.
- **Licence:** MIT. Hosting: private GitHub repo for now.

## Open decisions

- **Permanent wiring vs per-session patches.** The patchbay is where the line runs: rear cables are permanent, front patch cords are per session. Undecided whether v1 covers patch cords at all, and if so, whether they go in the same file.
- **Patchbay details.** The vocabulary of normalling modes (full, half, thru), which row is the source, and how per-point settings are expressed. To be checked against real units.
- **Slug rule** for emitters, including collisions.

Later: the device library (each model's jacks, their order, roles and signal kinds; ModularGrid is a precedent) and the format of the cable-type and device-type libraries. Pd and Max output need the device library for port numbers.

## Hard cases still to test

TRS MIDI type A vs B, jacks whose function depends on a setting, USB hubs, snakes with competing pinouts.

## Workflow

Changes reach `main` only through pull requests that the maintainer reviews. Personal notes for Claude Code live in `CLAUDE.local.md`, which is git-ignored; keep anything about the maintainer there, not in tracked files. Commits written by Claude Code carry a `Co-Authored-By: Claude` trailer.
