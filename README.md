# Max4Live

**Max for Live devices that connect Ableton Live to lights, video and the rest of the stage**, and the small Pixel Stereo tools around them: trigger Eos cues or Millumin columns from a MIDI clip, fire Live scenes over OSC, turn sound into OSC.

## Devices

- [`afol`](afol): amplitude follower
- [`noiz`](noiz): white and pink noise generator
- [`pitchbend_send_osc.amxd`](pitchbend_send_osc.amxd): sends the pitch bend over OSC

## Tools, a folder each

Each one was a repository of its own; it came here with its whole history (its commits, authors and dates, rewritten into its folder).

| Folder | What |
|---|---|---|
| [`dbap4totalmix`](dbap4totalmix) | Sound spatialisation (DBAP) on RME sound cards through TotalMix | 
| [`osc4live`](osc4live) | Send OSC from Live scenes, trigger scenes and lists over OSC | 
| [`sound2osc`](sound2osc) | Sound to OSC (amplitude and pitch) | 
| [`millumin-trigger-M4L`](millumin-trigger-M4L) | Launch a Millumin column from a MIDI clip | 
| [`Ableton-Scene-Trigger-M4L`](Ableton-Scene-Trigger-M4L) | Trigger Live scenes by name over OSC | 
| [`Eos-Cue-Trigger-M4L`](Eos-Cue-Trigger-M4L) | Fire Eos lighting cues and subs from MIDI clips | 
| [`Eos-Cue-Trigger-Millumin`](Eos-Cue-Trigger-Millumin) | Eos cue trigger for Millumin | 


`git log -- <folder>` shows a tool's history. Their tags are prefixed by their folder (`dbap4totalmix/0.1.2`), and the branch
`Eos-Cue-Trigger-Millumin/wip/cplm-edit` is kept.
