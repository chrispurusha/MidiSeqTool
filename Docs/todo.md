MidiSeqTool - TODO

One line per item, grouped by area. Measurements, reasoning and completed work go in findings.md.

ON HOLD since 2026-09-12 (design.md, top). When resuming: the listener first (design §9.2).

General
- Elektron devices seem to not change latency alignment when applying calculated value
- For devices which have a driver for re-sampling different sample rates, we might need to just sync with host sample rate. Possibly need a switch for that, or select a sample rate option as host-sync.
## First steps (design.md §8)
- SynthLib: the MIDI output (done for VST3) - push it, and pull it into the siblings; the AU half (a MIDI processor) later
- §8.1: learn 4 bars, pass them through, then replay them with a ratchet after every note; checked in Live through the two-track "MIDI From" routing (§5.2)

## Inline in Live - Max for Live (design §12)
- Confirm the Max SDK's licence, the scheduler granularity in Max for Live, and that [midiout] in a MIDI Effect device passes CCs and bend
- Pass-through external (.mxo, universal, ad-hoc signed, via a do-max script) in a MIDI Effect device, with a live.observer reading the playing clip's loop length
- Then msqLoop.c inside the external, its pass length taken from Live instead of the fixed 4 bars

## Direction (design §9)
- Split the loop learner into a listener (rolling history, grid, density, key, loop length) and generators, before adding more generators
- Controller input: map CCs onto hidden parameters (IMidiMapping) - a SynthLib contract question
- Controller output for Live: a virtual CoreMIDI port of the plug-in's own, since Live drops VST3 CC output
- Generators to try: echo/continuation, call and response, fills, euclidean and Markov patterns from nothing
- Call and response (design §9.4): phrase end by rest or by bar count, an answer transformed from the call under Similarity/Length/Density/Register
- Melodic step generator (design §10): root + 12-note mask (presets, or learned), range, 303-style steps (gate/accent/slide/octave), Generate and Modify, seeded
- Undo and redo (owner 2026-12-14: every app and plug-in needs them): learnt parts and settings, through SynthLib's shared stack when built (SynthLib `TODO.md`); G2Alike's `undo.c` is the model
