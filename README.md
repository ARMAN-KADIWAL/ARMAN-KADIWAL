<img width="100%" src="./assets/build-atlas/spectral/cover.svg" alt="Arman Kadiwal · Spectral Atlas" />

**Systems, security, and software.** I build small tools, test how they fail, and publish the evidence.

## Repository gallery

Open a cover to see the repository. [Jump to demos and proof](#demos-and-proof).

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/GhostDock"><img width="48%" src="./assets/build-atlas/spectral/ghostdock.svg" alt="GhostDock: Recovery, verified. 10-event simulation." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/backup-automation"><img width="48%" src="./assets/build-atlas/spectral/backup.svg" alt="Restore integrity: Same rows. Wrong data. 40-row SQLite fixture." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/python-deep-dive"><img width="48%" src="./assets/build-atlas/spectral/python.svg" alt="Python Deep Dive: From basics to capstone. 94 lab folders." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive"><img width="48%" src="./assets/build-atlas/spectral/linux.svg" alt="Linux Deep Dive: Practical sysadmin labs. 89 numbered labs." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-"><img width="48%" src="./assets/build-atlas/spectral/bash.svg" alt="Bash Scripting: Backups, logs, files. Automation labs." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-"><img width="48%" src="./assets/build-atlas/spectral/cissp.svg" alt="CISSP Study: Independent study. 8 security domains." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/extra_work_123hy"><img width="48%" src="./assets/build-atlas/spectral/android.svg" alt="Android Labs: Touch, motion, chat. Bounce Lab + ChatWave." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs"><img width="48%" src="./assets/build-atlas/spectral/c.svg" alt="C &amp; Data Structures: Search, sort, traverse. 20 C programs." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/ARMAN-KADIWAL"><img width="48%" src="./assets/build-atlas/spectral/source.svg" alt="Profile Source: See how this was built. Original SVG art." /></a>
</p>

## Demos and proof

Pick a card for the first demo, lab, or tracker. More evidence is linked below.

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/GhostDock#try-it-in-one-minute"><img width="48%" src="./assets/build-atlas/spectral/evidence-recovery.svg" alt="Recovery: open the GhostDock simulation" /></a>
  <a href="https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive#lab-index"><img width="48%" src="./assets/build-atlas/spectral/evidence-automation.svg" alt="Automation: browse the Linux labs" /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/python-deep-dive/actions/runs/46041721824"><img width="48%" src="./assets/build-atlas/spectral/evidence-software.svg" alt="Software: open the Python capstone CI run" /></a>
  <a href="https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-/blob/main/docs/PROGRESS.md"><img width="48%" src="./assets/build-atlas/spectral/evidence-security.svg" alt="Security and design: open the CISSP study tracker" /></a>
</p>

**Also explore:** [SQLite restore test](https://github.com/ARMAN-KADIWAL/backup-automation/blob/bfd56bca604638ce340b5f53af5694843e454fed/tests/test_core.py#L40) · [Bash labs](https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-#lab-index) · [Android release](https://github.com/ARMAN-KADIWAL/extra_work_123hy/releases/tag/bounce-lab-v1.0.0) · [C programs](https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs#programs) · [Profile artwork](./assets/build-atlas/)

*CISSP is independent study, not a certification. The GhostDock result is from a simulation, not a production AWS run.*

## GhostDock incident replay

The short version of the saved journal: **three failed probes, one local restart attempt, and a simulated replacement verified at 22 seconds**.

<img width="100%" src="./assets/build-atlas/spectral/incident-storyboard.svg" alt="GhostDock simulation storyboard: three probes failed at 1–3 seconds, a local restart was attempted at 3 seconds, and the replacement passed its check at 22 seconds." />

[Run the local demo](https://github.com/ARMAN-KADIWAL/GhostDock#try-it-in-one-minute) · [Read the event journal](https://github.com/ARMAN-KADIWAL/GhostDock/blob/62c1c6c57bd19d5c29d6a08061875d0d2092b5a2/docs/examples/simulated-recovery/events.jsonl) · [Explore the architecture](https://github.com/ARMAN-KADIWAL/GhostDock/blob/main/docs/architecture.md)

<details>
<summary><strong>Watch the full replay and inspect all ten journal entries</strong></summary>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 700px)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/replay-mobile-still.png" />
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/replay-still.png" />
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/replay-mobile.gif" />
  <img src="./assets/workbench/replay.gif" width="100%" alt="GhostDock simulated journal. Three health probes fail, one local restart is attempted, and the replacement application is verified at 22 seconds on the simulated clock. All ten entries are available below." />
</picture>

| Sequence | Demo clock | Recorded state |
| ---: | ---: | --- |
| 0 | 0 s | `CREATED` |
| 1 | 0 s | `WATCHING` |
| 2 | 1 s | `SUSPECT` |
| 3 | 2 s | `SUSPECT` |
| 4 | 3 s | `SUSPECT` |
| 5 | 3 s | `REPAIRING_LOCAL` |
| 6 | 5 s | `CLOUD_PREFLIGHT` |
| 7 | 5 s | `PROVISIONING` |
| 8 | 17 s | `VERIFYING_CLOUD` |
| 9 | 22 s | `RECOVERED_CLOUD` |

The demo records a successful application check through simulated AWS Systems Manager. Live EC2/SSM acceptance testing is still pending. [Validation notes](https://github.com/ARMAN-KADIWAL/GhostDock/blob/main/docs/validation.md)

</details>

## Contribution trail

<a href="https://github.com/ARMAN-KADIWAL#js-contribution-activity-description"><img width="100%" src="./assets/build-atlas/spectral/contribution-cover.svg" alt="Open the GitHub contribution calendar" /></a>

<a href="https://github.com/ARMAN-KADIWAL#js-contribution-activity-description">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/calendar-link.png" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake.svg" width="100%" alt="A snake follows my GitHub contribution calendar. Open the calendar." />
</picture>
</a>

[Browse all repositories](https://github.com/ARMAN-KADIWAL?tab=repositories) · [How the artwork is made](./docs/PROFILE_MAINTENANCE.md)
