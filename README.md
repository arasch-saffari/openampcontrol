<h1 align="center">OpenAmpControl</h1>

<p align="center">
  <strong>Desktop DSP control for the FFA-6004 DSP Gen 1</strong><br>
  An independent project for preparing a system offline and working with the amplifier from a Mac.
</p>

<p align="center">
  <a href="#a-linked-eq-edit">Watch the 12-second demo</a> ·
  <a href="#simulator-features">Features</a> ·
  <a href="#hardware-testing">Hardware testing</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

![OpenAmpControl simulator showing two inputs, four amplifier outputs and two auxiliary outputs](docs/screenshots/readme/simulator.png)

*The simulator uses sample channel names and synthetic meters. The blue outline marks a linked pair of subwoofer outputs.*

> **Repository update**<br>
> We’re reorganizing the OpenAmpControl repository. This preview shows the current interface and development progress. We’ll publish the source code here once the reorganization and review are complete.

I built OpenAmpControl for an amplifier I still take to shows. I wanted to prepare the DSP settings on the laptop I already bring, without keeping an old Windows machine in the rack.

## Simulator features

| Task | What you can do offline |
| --- | --- |
| Route inputs | Set the level of each input independently for all four amplifier outputs and both AUX outputs. |
| Shape a channel | Adjust crossover filters, ten bands of parametric EQ, delay and dynamics. |
| Edit linked channels | Check the old and new values for both channels before applying a change. |
| Prepare a show | Name channels, save a local profile, reopen it and review settings from supported AllControl preset files. |

### A linked EQ edit

At 125 Hz, a change from +3 to +5 dB affects both linked subwoofers. The simulator shows the old and new values side by side before applying the edit. The clip ends with a look at the routing matrix.

https://github.com/user-attachments/assets/ba14a5fc-5764-4db5-895f-42815e22300d

[Download the walkthrough](https://raw.githubusercontent.com/arasch-saffari/openampcontrol/main/docs/screenshots/readme/simulator-demo.mp4) · MP4 · 12 seconds · no audio

| Review both outputs | Check the six output mixes |
| --- | --- |
| [![EQ review showing both subwoofer channels before and after the edit](docs/screenshots/readme/peq-review.png)](docs/screenshots/readme/peq-review.png) | [![Routing matrix with two input sends per output](docs/screenshots/readme/routing.png)](docs/screenshots/readme/routing.png) |

## Hardware testing

Testing is underway on one FFA-6004 DSP Gen 1 connected over Ethernet to an Apple Silicon Mac. So far, bench tests have covered device discovery, reading the active DSP settings and selected reversible changes with independent readback.

The screenshots and video show the simulator. Verification of the physical outputs, preset recovery and the complete workflow on the amplifier is still in progress.

## Roadmap

1. **Verify the Mac workflow.** Check the signal paths on the amplifier, confirm preset recall and recovery, and repeat the workflow in the packaged app.
2. **Publish the source.** Finish reorganizing the repository and review the code, documentation and examples for public release.
3. **Expand desktop testing.** Complete hands-on simulator testing on Windows and Ubuntu.

OpenAmpControl is an independent project. This preview contains no application downloads.
