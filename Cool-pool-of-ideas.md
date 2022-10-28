A section to throw in ideas that would be cool to have in **Animatron**.
Open an issue for each idea that needs further discussion (and add a link to it!).

***
- [ ] **Camera feed**
- [ ] **MIDI In**: I don't see a use for MIDI Out
- [ ] **MIDI triggers** (chords to do multiple frames, create multiple nodes, ...)
- [x] **Animation sequences, ranged loops and modifiers**: [#37](https://github.com/loopier/animatron/issues/37)

- [ ] **Image format**: can it load and use formats other than sprites? PNGs, animated GIFs, movie files, JPGs, Webp, ...?
- [ ] **shaders** (blur, etc) - changing in live coding
- [ ] **Audio interaction interaction/reaction** 
- [ ] **Audio triggering** - sounds (e.g. footsteps for walkers, other animation-linked or event sounds?)
- [ ] Support **{1..5} notation** in commands `(/create om{1..5} om-walk)`
- [ ] **Named Arguments** - We talked about OSC commands with optional arguments, and where you can get ambiguity with positional (when combined with optional) arguments... One possible solution is to use named arguments, so OSC args would be sent as strings, with the arg name followed by colon and then the value. Essentially, args could be a dictionary rather than positional (or some combination). In the extreme, one could send a JSON string with the arguments... As an example:
```
/scale myActor scale:0.5 dur:4
/scale myActor sx:0.5 sy:2
```
- [ ] **LFOs** - I've been thinking that it would be cool to be able to replace the `time` argument of some commands with "functions", like `lfo`s.

- The syntax may look something like `/lfo/1 /sine fq amp rangemin rangemax` to declare an LFO, then `/scale/x anactor /lfo/1` to use it.

- I guess that making a timed transition would be something like
`/lfo/1 /line rate end` -- `end` being the final value
`/scale anactor /lfo/1 0.5`-- this would make a transition for `x` and jump for `y`

- The address for the `/lfo/1` could actually be anything, so we could have named functions like `/fast`, `/slow` or whatever with a def:
`/lfo/1 /line 0.2 1 0.5`

- [ ] **OSC messages as arguments of other OSC messages** : Not sure about this, but is related to the `LFO` idea: being able to pass another OSC message as a parameter. Something like a callback? Maybe this could be used to create the sequences of animations (?). *Not at all sure it's worth the headache!*

- [ ] **Tween/Interpolation functions for animations**: decide the frame rate with a *wave-shape*. This way the same frames can be used with different timings.

- [ ] **Masks** : use actors as masks of other actors