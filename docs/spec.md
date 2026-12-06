# The patchlist format

**Draft.** This is the design so far: what's settled, what real files have shown, and what's still open. Nothing here is final syntax yet, and there is no validator. For writing a file, start with [the agent brief](agent-brief.md), which gives the rules in short.

## A file

Illustrative: the jack names are not checked against the devices' manuals.

```yaml
devices:
  "BeatStep Pro":   { brand: "Arturia", model: "BeatStep Pro" }
  "SR-16":          { brand: "Alesis", model: "SR-16" }
  "Drum Bus Mixer": { brand: "ART", model: "MX822" }
  "Computer":       {}
  "MIDIHub":        { brand: "Blokas", model: "MIDIHub" }
  "Patchbay A":     { type: "patchbay", points: 24, normalling: "half", overrides: { 7: "thru" } }

connections:
  - from: { device: "BeatStep Pro", jack: "MIDI OUT" }      # no type: an ordinary cable
    to:   { device: "SR-16", jack: "MIDI IN" }

  - type: usb
    host:       { device: "Computer", jack: "USB 1" }
    peripheral: { device: "MIDIHub", jack: "USB" }

  - from: { device: "SR-16", jack: "LEFT/MONO" }
    to:   { device: "Patchbay A", jack: "REAR TOP 1" }
```

## Settled decisions

### Core model: nets

- A **net** is an unordered set of ends joined electrically. An end is a device, a jack and an optional role (`in`, `out`; omitted for two-way jacks such as USB).
- Direction belongs to the end (ultimately to the jack), not to the connection. Within one net, every `out` drives every `in`. This is the electronics netlist model; Pd and Max likewise put direction on inlets and outlets.
- Everything people write is shorthand that a normaliser expands to nets. Views, agent tools and emitters only ever see nets.

### File shape

- A studio is described in one YAML file, its source of truth; the cable-type, device-type and device libraries (see Layers) are separate. The file has explicit fields and no mini-language inside strings. Rejected: compact strings such as `BeatStep Pro: MIDI OUT -> SR-16: MIDI IN` (jack names contain `/` and `:`, so the string needs its own parser that YAML doesn't check), and Mermaid as the source (no formal grammar, no maintained parser).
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

- What a cable carries is not part of the cabling. Signal kind (MIDI, line audio, CV, USB) is a property of the jack, and sometimes of its setting; it will live in the device library. Content (clock, notes, transport) is device configuration and out of scope.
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

- **Authoring:** a person describes their cabling to any chat agent, which writes the file from the documented format. No custom agent needed. The published docs must therefore list the cable types, device types and their end names, give the jack-naming rule and include example files; a schema or validator comes later. The first draft of these docs is [`agent-brief.md`](agent-brief.md).
- **Views are generated, one way:** source file → normaliser → nets → one emitter per view (table, Mermaid, Graphviz, Pd, Max for Live). Edits made in a generated view are lost on regeneration; storing layout or importing back are later options. Emitters turn device keys into identifiers without spaces; the spec must state that rule and what happens when two keys collide.
- **Linking to outside data:** a program that links devices to outside data (manuals, a product database) should key on `model` (or brand + model), not the device key. Two units of one model have different keys but share the same outside data, so matching on keys would report both as missing. Devices with no `model` have no such link. The link is by name only, so renaming either side breaks it silently unless the program checks.
- **Licence:** MIT.

## Findings from real files

The first real file (Dec 2, 2026) was written from dictation: 9 devices and 28 cables (a MIDI chain, drum machine outputs, a half-normalled patchbay, a mixer and its effects loop). There is no validator yet, so it was checked by hand: it parses, every end names a declared device, and no jack is used twice. What it showed:

- **An inverted patchbay reverses point numbers as well as rows.** Turning a rack unit over rotates it 180°, so the maker's point 1 ends up on the right: on a 24-point row, the nth point from the left is point 25 − n. `mounted: "inverted"` covers this, but a dictating agent has to convert every point the person names, and a slip is silent. Check one point against the panel before converting the rest.
- **People relabel.** Here the owner's labels covered the printed ones, so the file names jacks by labels nobody can see. These labels are a plain reversal, which `mounted` explains; a relabelling that isn't would need its own field.
- **Some jacks have no printed label** (common on pedals). Proposed convention: `IN` and `OUT`, with a comment saying so. The agent brief should state it, or each agent will invent names.
- **Adapters don't show.** A 1/8" TRS MIDI jack used through a DIN adapter is recorded as the jack, with the adapter in a comment. That's enough for an adapter supplied with the device; a generic TRS-to-DIN adapter raises the type A/B question (see hard cases).
- **Cable colour** helps trace cables in the rack but has no field, so it went into comments, which no tool reads.
- **Snakes are real now:** TRS snakes between the patchbay and DI boxes. Until a `snake` type exists, each channel is a `simple` entry, which loses the fact that they are one cable.
- **Device settings decide what the cabling means.** A drum machine's effect send carries one drum alone because of its per-sound send levels; a MIDI router's routing lives in its software. The file says what feeds which jack, not what travels on it, as "No signal type on connections" predicted. Such settings went into comments for now.
- **Placeholders.** Unknown printed numbers were first written with a visible `?` (`REAR TOP ? 6`) rather than a best guess, so a wrong guess couldn't pass as checked. A validator should reject `?` in a jack name.

Using the file with a question-answering program (Dec 6, 2026) showed more:

- **Comments hold much of what the person knows, and no program reads them:** labels marked `# unverified`, adapters, cable colours, and the unfinished second leg of a Y-cable (`# TODO`). A program answering from the file then states an unconfirmed left/right or point number as fact.
- **A Y-cable whose second leg isn't known yet** can only be a `custom` cable with one end missing, plus a comment.

## Open decisions

- **Permanent cabling vs per-session patches.** The patchbay is where the line runs: rear cables are permanent, front patch cords are per session. Undecided whether v1 covers patch cords at all, and if so, whether they go in the same file.
- **Patchbay details.** The vocabulary of normalling modes (full, half, thru), which row is the source, and how per-point settings are expressed. To be checked against real units.
- **Slug rule** for emitters, including collisions.
- **A writer tool.** Agreed in principle: a small MCP server, separate from the programs that only read the file, with edit operations such as `add_connection`, `remove_connection` and `add_device`. Every write is checked by the normaliser, and nothing is overwritten silently. Its home is open: inside patchlist or a separate project. Build it only once real files have settled the format.
- **Unverified ends.** A way to mark a jack name or a whole connection as not yet checked (for example `verified: false`), so a program reading the file can say "not confirmed" instead of stating a guess. Today it can only go in a comment.
- **Notes and attributes.** Whether devices and connections get an optional free-text `note`, and connections an optional `color` (or `label`) for tracing cables. Comments hold this today, out of every program's reach.
- **Device settings.** Where settings that decide what a cable carries should live, if anywhere: a notes field on the device, or a separate file.

Later: the device library (each model's jacks, their order, roles and signal kinds; ModularGrid is a precedent) and the format of the cable-type and device-type libraries. Pd and Max output need the device library for port numbers.

## Hard cases still to test

TRS MIDI type A vs B, jacks whose function depends on a setting, USB hubs, snakes with competing pinouts, panels relabelled by their owner.
