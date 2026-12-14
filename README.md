<h1 align="center">OpenAmpControl</h1>

<p align="center">
  <strong>Desktop DSP control for the FFA-6004 DSP Gen 1</strong><br>
  An independent project for preparing a system offline and working with the amplifier from a Mac.
</p>

<p align="center">
  <a href="#simulator-walkthrough">Video walkthrough</a> ·
  <a href="#screenshot-gallery">Screenshot gallery</a> ·
  <a href="#simulator-features">Features</a> ·
  <a href="#hardware-testing">Hardware testing</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

[![OpenAmpControl simulator showing two inputs, four amplifier outputs and two auxiliary outputs](docs/screenshots/readme/overview.png)](docs/screenshots/readme/overview.png)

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

## Simulator walkthrough

Follow a linked EQ change from draft to confirmation, compare the output crossovers, and preview a new input mix in the routing matrix. The walkthrough also opens the local profile and the acoustic delay calculator.

[**Open the video**](https://raw.githubusercontent.com/arasch-saffari/openampcontrol/main/docs/screenshots/readme/simulator-walkthrough.mp4) · MP4 · 38 seconds · silent screen recording

## Screenshot gallery

Select any screenshot to view it at full size.

| Channel DSP | Linked EQ review |
| --- | --- |
| [![Output channel DSP with EQ curve and band controls](docs/screenshots/readme/channel-dsp.png)](docs/screenshots/readme/channel-dsp.png) | [![Confirmation dialog comparing the old and new EQ values for both linked outputs](docs/screenshots/readme/peq-review.png)](docs/screenshots/readme/peq-review.png) |

| Crossover overview | Routing matrix |
| --- | --- |
| [![Crossover settings for all six outputs](docs/screenshots/readme/crossovers.png)](docs/screenshots/readme/crossovers.png) | [![Routing matrix showing the two input sends per output](docs/screenshots/readme/routing-matrix.png)](docs/screenshots/readme/routing-matrix.png) |

| Local profile | Acoustic calculator |
| --- | --- |
| [![Local profile controls and channel names](docs/screenshots/readme/local-profile.png)](docs/screenshots/readme/local-profile.png) | [![Acoustic delay calculator showing distance and time](docs/screenshots/readme/calculator.png)](docs/screenshots/readme/calculator.png) |

## Hardware testing

Testing is underway on one FFA-6004 DSP Gen 1 connected over Ethernet to an Apple Silicon Mac. So far, bench tests have covered device discovery, reading the active DSP settings and selected reversible changes with independent readback.

The screenshots and video show the simulator. Verification of the physical outputs, preset recovery and the complete workflow on the amplifier is still in progress.

## Roadmap

1. **Verify the Mac workflow.** Check the signal paths on the amplifier, confirm preset recall and recovery, and repeat the workflow in the packaged app.
2. **Publish the source.** Finish reorganizing the repository and review the code, documentation and examples for public release.
3. **Expand desktop testing.** Complete hands-on simulator testing on Windows and Ubuntu.

OpenAmpControl is an independent project. This preview contains no application downloads.
