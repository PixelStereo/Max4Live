# Max4Live

**Max for Live devices that connect Ableton Live to lights, video and the rest of the stage**, and the small Pixel Stereo tools around them: trigger Eos cues or Millumin columns from a MIDI clip, fire Live scenes over OSC, turn sound into OSC.

## Devices

- [`afol`](afol): amplitude follower
- [`noiz`](noiz): white and pink noise generator
- `pitchbend_send_osc.amxd`: sends the pitch bend over OSC
- `dev`: experiments with the Live API

## Tools, a folder each

Each one was a repository of its own; it came here with its whole history (its commits, authors and dates, rewritten into its folder).

| Folder | What | Was |
|---|---|---|
| [`dbap4totalmix`](dbap4totalmix) | Sound spatialisation (DBAP) on RME sound cards through TotalMix | PixelStereo/dbap4totalmix |
| [`osc4live`](osc4live) | Send OSC from Live scenes, trigger scenes and lists over OSC | PixelStereo/osc4live |
| [`sound2osc`](sound2osc) | Sound to OSC (amplitude and pitch) | PixelStereo/sound2osc |
| [`millumin-trigger-M4L`](millumin-trigger-M4L) | Launch a Millumin column from a MIDI clip | PixelStereo/millumin-trigger-M4L |
| [`Ableton-Scene-Trigger-M4L`](Ableton-Scene-Trigger-M4L) | Trigger Live scenes by name over OSC | PixelStereo/Ableton-Scene-Trigger-M4L |
| [`Eos-Cue-Trigger-M4L`](Eos-Cue-Trigger-M4L) | Fire Eos lighting cues and subs from MIDI clips | PixelStereo/Eos-Cue-Trigger-M4L |
| [`Eos-Cue-Trigger-Millumin`](Eos-Cue-Trigger-Millumin) | Eos cue trigger for Millumin | PixelStereo/Eos-Cue-Trigger-Millumin |

`git log -- <folder>` shows a tool's history. Their tags are prefixed by their folder (`dbap4totalmix/0.1.2`), and the branch
`Eos-Cue-Trigger-Millumin/wip/cplm-edit` is kept. A folder with a `LICENSE` of its own keeps it; the rest is under the `LICENSE` at the root (GPL-3.0).
