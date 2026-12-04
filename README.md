# Arman Kadiwal

I write Python and Bash. Two things I test: whether a service actually came back, and whether a restore brought back the right data.

[Projects](#repository-gallery) · [Full incident replay](#ghostdock-incident-replay)

<img width="100%" src="./assets/casebook/two-traces.svg" alt="Two animated traces from Arman's repos. Simulated GhostDock recovery: failed probes, one restart, verification, and a successful replacement at 22 seconds. SQLite test: after an update the row count still matches, but the content hash does not." />

### GhostDock · what the log says

The restart wasn't enough. The simulated replacement passed the application check. [Read the journal](https://github.com/ARMAN-KADIWAL/GhostDock/blob/62c1c6c57bd19d5c29d6a08061875d0d2092b5a2/docs/examples/simulated-recovery/events.jsonl) · [Run the demo](https://github.com/ARMAN-KADIWAL/GhostDock#try-it-in-one-minute)

### Backup Automation · what the row count missed

**40 rows before. 40 after.** The test flags a content-hash mismatch. [Read the test](https://github.com/ARMAN-KADIWAL/backup-automation/blob/bfd56bca604638ce340b5f53af5694843e454fed/tests/test_core.py#L40)

## Repository gallery

Each card opens its repo.

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/GhostDock"><img width="48%" src="./assets/build-atlas/ghostdock.svg" alt="GhostDock: Recovery, verified. 10-event simulation." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/backup-automation"><img width="48%" src="./assets/build-atlas/backup.svg" alt="Restore integrity: Same rows. Wrong data. 40-row SQLite fixture." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/python-deep-dive"><img width="48%" src="./assets/build-atlas/python.svg" alt="Python Deep Dive: From basics to capstone. 94 lab folders." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive"><img width="48%" src="./assets/build-atlas/linux.svg" alt="Linux Deep Dive: Practical sysadmin labs. 89 numbered labs." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-"><img width="48%" src="./assets/build-atlas/bash.svg" alt="Bash Scripting: Backups, logs, files. Automation labs." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-"><img width="48%" src="./assets/build-atlas/cissp.svg" alt="CISSP Study: Independent study. 8 security domains." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/extra_work_123hy"><img width="48%" src="./assets/build-atlas/android.svg" alt="Android Labs: Touch, motion, chat. Bounce Lab + ChatWave." /></a>
  <a href="https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs"><img width="48%" src="./assets/build-atlas/c.svg" alt="C &amp; Data Structures: Search, sort, traverse. 20 C programs." /></a>
</p>

<p align="center">
  <a href="https://github.com/ARMAN-KADIWAL/ARMAN-KADIWAL"><img width="48%" src="./assets/build-atlas/source.svg" alt="Profile Source: See how this was built. Original SVG art." /></a>
</p>

<details>
<summary>Text index and quick links</summary>

**Systems and automation**
- [GhostDock](https://github.com/ARMAN-KADIWAL/GhostDock) · Application health checks and a simulated recovery path.
- [Backup Automation](https://github.com/ARMAN-KADIWAL/backup-automation) · Backup and restore verification.
- [Linux Deep Dive](https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive#lab-index) · 89 numbered sysadmin labs. Foundation exercises are tracked separately.
- [Bash Script Deep Dive](https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-#lab-index) · Shell practice, backups, log rotation and file maintenance.

**Programming and experiments**
- [Python Deep Dive](https://github.com/ARMAN-KADIWAL/python-deep-dive) · 94 lab folders, including a Task Manager capstone with [11 passing tests](https://github.com/ARMAN-KADIWAL/python-deep-dive/actions/runs/46041721824).
- [Android experiments](https://github.com/ARMAN-KADIWAL/extra_work_123hy) · Touch and motion in [Bounce Lab](https://github.com/ARMAN-KADIWAL/extra_work_123hy/releases/tag/bounce-lab-v1.0.0), and local conversations in [ChatWave](https://github.com/ARMAN-KADIWAL/extra_work_123hy#android-project-chatwave).
- [C and data structures](https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs#programs) · 20 college programs covering searching, sorting, and data structures.

**Study and profile**
- [CISSP study notes](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-) · Eight-domain [study tracker](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-/blob/main/docs/PROGRESS.md) for independent study, not a certification.
- [Profile source](https://github.com/ARMAN-KADIWAL/ARMAN-KADIWAL) · This README, previous [profile artwork](./assets/build-atlas/) and the contribution workflow.

</details>

## Demos and proof

The recovery trace above is a simulation, not a production benchmark. The backup result comes from a SQLite test fixture: the row count matches, but the contents don't.

- [Python capstone CI run](https://github.com/ARMAN-KADIWAL/python-deep-dive/actions/runs/46041721824)
- [Linux lab index](https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive#lab-index) · [Bash lab index](https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-#lab-index)
- [Android release](https://github.com/ARMAN-KADIWAL/extra_work_123hy/releases/tag/bounce-lab-v1.0.0) · [C exercises](https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs#programs) · [CISSP study tracker](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-/blob/main/docs/PROGRESS.md)

## GhostDock incident replay

```text
01–03s  Three failed probes
03s     One local restart attempt
22s     Replacement passed the application check
```

These are simulated times from the [saved journal](https://github.com/ARMAN-KADIWAL/GhostDock/blob/62c1c6c57bd19d5c29d6a08061875d0d2092b5a2/docs/examples/simulated-recovery/events.jsonl), not a production recovery benchmark.

<details>
<summary>Full recording and all 10 journal entries</summary>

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

</details>

## Contribution trail

<a href="https://github.com/ARMAN-KADIWAL#js-contribution-activity-description"><img width="100%" src="./assets/build-atlas/contribution-cover.svg" alt="Open the GitHub contribution calendar" /></a>

<details>
<summary>Animated contribution calendar</summary>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/calendar-link.png" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake.svg" width="100%" alt="A snake follows my GitHub contribution calendar. Open the calendar." />
</picture>

</details>
