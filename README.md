# Max4Live

**Max for Live devices that connect Ableton Live to lights, video and the rest of the stage**, and the small Pixel Stereo tools around them: trigger Eos cues or Millumin columns from a MIDI clip, fire Live scenes over OSC, turn sound into OSC.

## Max4Live simple device

- [`afol`](afol): amplitude follower
- [`noiz`](noiz): white and pink noise generator

## Send OSC from Ableton Live

- [`pitchbend_send_osc`](pitchbend_send_osc): sends the pitch bend over OSC
- [`millumin-trigger-M4L`](millumin-trigger-M4L) | Launch a Millumin column from a MIDI clip
- [`Eos-Cue-Trigger-M4L`](Eos-Cue-Trigger-M4L) | Fire Eos lighting cues and submaster from MIDI clips

## Control Ableton by receiving OSC in Ableton Live

- [`Ableton-Scene-Trigger-M4L`](Ableton-Scene-Trigger-M4L) | Trigger Live scenes by name over OSC

## Totalmix project (need Jamoma Max Package)

- [`dbap4totalmix`](dbap4totalmix) | Sound spatialisation (DBAP) on RME sound cards through TotalMix

## Not a Max4Live, simple Max Patch that launch Millumin columns from Eos lighting cues

- [`Eos-Cue-Trigger-Millumin`](Eos-Cue-Trigger-Millumin) | Eos cue trigger for Millumin

## Tools, a folder each

Each one was a repository of its own; it came here with its whole history (its commits, authors and dates, rewritten into its folder).

`git log -- <folder>` shows a tool's history. Their tags are prefixed by their folder (`dbap4totalmix/0.1.2`), and the branch
`Eos-Cue-Trigger-Millumin/wip/cplm-edit` is kept.
