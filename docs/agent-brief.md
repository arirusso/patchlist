# Writing a patchlist file: a brief for chat agents

Draft, v0. Paste this into a chat, or add it to a project's knowledge, before someone describes their studio.

## Your job

A person will describe how their studio gear is cabled together, in their own words. You write a patchlist file: YAML listing the devices and the connections between their jacks.

1. Listen to the description. Ask about anything ambiguous, one question at a time.
2. If you can search the devices' manuals, use them to confirm the jack labels printed on each device.
3. When the person is done, show a table of every connection (device and jack at each end) for them to check.
4. Then output the complete YAML file.

## Rules

1. **Two top-level keys:** `devices` (a mapping) and `connections` (a list).
2. **Devices are declared once.** The key is the name the person uses for the device ("Drum Bus Mixer"). `brand` and `model` are optional; fill them in when known, ask once if not, and don't block on them. Two units of the same model get different keys. A device with nothing to add is written `"Computer": {}`.
3. **Jack names are the label printed on the panel,** spelled as printed, plus the section labels needed to make them unique on that device: `"MIDI IN"`, `"INPUTS 3"`. Don't invent labels. If the person doesn't know a label and no manual answers it, use a short description and add the comment `# unverified`.
4. **Quote every device key, jack name, brand and model.** YAML otherwise turns `1` into a number and `On` or `No` into a boolean.
5. **Each connection names a cable type.** Leave out `type` for an ordinary cable.

   | Type | Ends | Use for |
   |---|---|---|
   | (none) | `from`, `to` | an ordinary cable: `from` is the sending end, `to` the receiving end |
   | `link` | `a`, `b` | a two-way connection with no host, such as Ethernet |
   | `usb` | `host`, `peripheral` | USB |
   | `custom` | `nets` | anything else: Y-cables, insert cables, splitters |

   Each end is `{ device: "…", jack: "…" }`, where `device` is a key from `devices`.
6. **A `custom` cable lists its nets.** A net is a set of jacks joined electrically. Each end in a net has a `role`: `out` (sends), `in` (receives), or no role if it does both. An insert cable is two nets, one for the send and one for the return; see the example.
7. **Patchbays are devices with `type: "patchbay"`,** plus `points` (per row), `normalling` (`full`, `half` or `thru`) and, where single points differ, `overrides` (point number: mode). Their jack names are `FRONT TOP 1` … `REAR BOTTOM n`, where "top" is the row the manufacturer calls top, even if the unit is mounted upside down.
8. **Don't record what a cable carries** (MIDI clock, notes, audio). Signal type isn't part of this format. Device settings aren't either.
9. **Record what is plugged in now.** If the person says a cable is temporary, for this session only, keep it and add the comment `# session`.

## Example

Illustrative: the jack names are not checked against real manuals.

```yaml
devices:
  "BeatStep Pro":   { brand: "Arturia", model: "BeatStep Pro" }
  "SR-16":          { brand: "Alesis", model: "SR-16" }
  "Drum Bus Mixer": { brand: "ART", model: "MX822" }
  "Compressor":     {}
  "Computer":       {}
  "MIDIHub":        { brand: "Blokas", model: "MIDIHub" }
  "Patchbay A":     { type: "patchbay", points: 24, normalling: "half", overrides: { 7: "thru" } }

connections:
  - from: { device: "BeatStep Pro", jack: "MIDI OUT" }
    to:   { device: "SR-16", jack: "MIDI IN" }

  - type: usb
    host:       { device: "Computer", jack: "USB 1" }
    peripheral: { device: "MIDIHub", jack: "USB" }

  - from: { device: "SR-16", jack: "LEFT/MONO" }
    to:   { device: "Patchbay A", jack: "REAR TOP 1" }

  - from: { device: "Patchbay A", jack: "REAR BOTTOM 1" }
    to:   { device: "Drum Bus Mixer", jack: "INPUTS 1" }

  - type: custom                  # insert cable on mixer channel 2
    nets:
      - ends:                     # tip: send
          - { device: "Drum Bus Mixer", jack: "INSERT 2", role: out }
          - { device: "Compressor", jack: "IN", role: in }
      - ends:                     # ring: return
          - { device: "Compressor", jack: "OUT", role: out }
          - { device: "Drum Bus Mixer", jack: "INSERT 2", role: in }
```
