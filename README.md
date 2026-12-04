<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/field-notes/compact-dark.svg" />
  <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/field-notes/compact-light.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/field-notes/wide-dark.svg" />
  <img src="./assets/field-notes/wide-light.svg" width="100%" alt="Arman Kadiwal. Systems Field Notes: Python, systems, and security. An animated schematic of the GhostDock simulated incident shows failed probes, a local restart, and a verified replacement." />
</picture>

I build tools that answer two questions: **Did the service actually recover? Did the backup restore the right data?** I keep the demos, logs, and tests in the repo so you can check the answer yourself.

[Featured work](#featured-work) · [Learning tracks](#learning-tracks) · [Android experiments](#android-experiments) · [Contribution trail](#contribution-trail)

## Featured work

### 01 · GhostDock: verify the service, not the restart

A clean exit code tells me a restart command ran. GhostDock checks the app’s HTTP response for the expected identity instead. In this **simulation**, three probes fail, a local restart is attempted, and a simulated EC2 replacement is verified at **22 seconds on the demo clock**.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 700px)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/replay-mobile-still.png" />
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/replay-still.png" />
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/replay-mobile.gif" />
  <img src="./assets/workbench/replay.gif" width="100%" alt="GhostDock simulated journal. Three health probes fail, one local restart is attempted, and the replacement application is verified at 22 seconds on the simulated clock. All ten entries are available below." />
</picture>

[Run the local demo](https://github.com/ARMAN-KADIWAL/GhostDock#try-it-in-one-minute) · [Read the event journal](https://github.com/ARMAN-KADIWAL/GhostDock/blob/62c1c6c57bd19d5c29d6a08061875d0d2092b5a2/docs/examples/simulated-recovery/events.jsonl) · [Explore the architecture](https://github.com/ARMAN-KADIWAL/GhostDock/blob/main/docs/architecture.md)

<details>
<summary><strong>Inspect the ten journal entries</strong></summary>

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

### 02 · Backup Recovery Tester: catch the change a row count misses

One order changes by **0.50** in a 40-row SQLite fixture. The row count still matches; the saved content hash catches the mismatch.

[Run the restore demo](https://github.com/ARMAN-KADIWAL/backup-automation#single-command-demo) · [Read the tamper test](https://github.com/ARMAN-KADIWAL/backup-automation/blob/bfd56bca604638ce340b5f53af5694843e454fed/tests/test_core.py#L40)

### 03 · Python Deep Dive: 94 labs and a tested capstone

The portfolio goes from Python fundamentals to Flask, networking, and typing. The Task Manager capstone recorded **11 passing tests** and **97.58% line coverage** in its linked CI run.

[Browse the labs](https://github.com/ARMAN-KADIWAL/python-deep-dive) · [Open the capstone](https://github.com/ARMAN-KADIWAL/python-deep-dive/tree/main/Lab%20100) · [Read verification notes](https://github.com/ARMAN-KADIWAL/python-deep-dive/blob/main/docs/VERIFICATION.md) · [See the CI run](https://github.com/ARMAN-KADIWAL/python-deep-dive/actions/runs/46041721824)

## Learning tracks

- **Information security:** [CISSP study portfolio](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-) and [progress tracker](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-/blob/main/docs/PROGRESS.md). Independent study across eight domains, not a certification claim.
- **Linux and Bash:** [Linux Deep Dive](https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive) and [Bash Script Deep Dive](https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-) for operating-system fundamentals and shell automation.
- **Data structures:** [C exercises](https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs), from stacks and queues to trees and graphs.

## Android experiments

**Bounce Lab** turns a tap or drag into a bubble that falls, squashes on landing, and rebounds. **ChatWave** explores local conversations, search, and reactions.

[Try the Bounce Lab release](https://github.com/ARMAN-KADIWAL/extra_work_123hy/releases/tag/bounce-lab-v1.0.0) · [Read the canvas code](https://github.com/ARMAN-KADIWAL/extra_work_123hy/blob/main/android-bounce-lab/app/src/main/java/com/example/bouncelab/MainActivity.kt) · [Explore ChatWave](https://github.com/ARMAN-KADIWAL/extra_work_123hy#android-project-chatwave)

## Contribution trail

<a href="https://github.com/ARMAN-KADIWAL#js-contribution-activity-description">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/calendar-link.png" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake.svg" width="100%" alt="A snake follows my GitHub contribution calendar. Open the calendar." />
</picture>
</a>

[Browse all repositories](https://github.com/ARMAN-KADIWAL?tab=repositories) · [How the artwork is made](./docs/PROFILE_MAINTENANCE.md)
