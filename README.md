<picture>
  <source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/afterlight/hero-compact.svg" />
  <img src="./assets/afterlight/hero.svg" width="100%" alt="Arman Kadiwal, Afterlight Portfolio. A violet and mint orbit animates around the AK monogram. Systems, security, and software." />
</picture>

I build tools that verify whether a service recovered and whether a backup restored the right data. I document what was tested, what was simulated, and what’s still open.

[**Systems & recovery**](#systems--recovery) · [**Software & interfaces**](#software--interfaces) · [**Security & portfolio**](#security--portfolio) · [**GhostDock replay**](#ghostdock-incident-replay)

## Public repository index

### Systems & recovery

<img src="./assets/afterlight/systems.svg" width="100%" alt="" />

**01. [GhostDock](https://github.com/ARMAN-KADIWAL/GhostDock)** · *Python / AWS*  
Checks application identity after a restart instead of assuming a successful command means recovery. [Run the simulation](https://github.com/ARMAN-KADIWAL/GhostDock#try-it-in-one-minute) · [Read the architecture](https://github.com/ARMAN-KADIWAL/GhostDock/blob/main/docs/architecture.md)

**02. [Backup Automation](https://github.com/ARMAN-KADIWAL/backup-automation)** · *Python / SQLite*  
The restore test changes one order while keeping the row count the same. A content hash catches the mismatch. [Run the restore demo](https://github.com/ARMAN-KADIWAL/backup-automation#single-command-demo) · [Read the test](https://github.com/ARMAN-KADIWAL/backup-automation/blob/bfd56bca604638ce340b5f53af5694843e454fed/tests/test_core.py#L40)

**03. [Linux Deep Dive](https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive)** · *Linux / system administration*  
89 numbered labs rebuilt, including one manual lab. Foundation exercises are tracked separately. [Browse the lab index](https://github.com/ARMAN-KADIWAL/Linux-Deep-Dive#lab-index)

**04. [Bash Script Deep Dive](https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-)** · *Bash / automation*  
Nine supplied labs cover shell fundamentals, backups, log rotation, and file maintenance. [Browse the lab index](https://github.com/ARMAN-KADIWAL/Bash-Script-Deep-Dive-#lab-index)

### Software & interfaces

<img src="./assets/afterlight/software.svg" width="100%" alt="" />

**05. [Python Deep Dive](https://github.com/ARMAN-KADIWAL/python-deep-dive)** · *Python / testing*  
94 lab folders covering fundamentals, automation, Flask, networking, and more. The capstone CI recorded **11 passing tests** and **97.58% line coverage**. [Open the capstone](https://github.com/ARMAN-KADIWAL/python-deep-dive/tree/main/Lab%20100) · [See the recorded CI run](https://github.com/ARMAN-KADIWAL/python-deep-dive/actions/runs/46041721824)

**06. [Android Experiments](https://github.com/ARMAN-KADIWAL/extra_work_123hy)** · *Kotlin / Android*  
Bounce Lab explores touch and motion; ChatWave explores local conversations, search, and reactions. [Bounce Lab release](https://github.com/ARMAN-KADIWAL/extra_work_123hy/releases/tag/bounce-lab-v1.0.0) · [ChatWave](https://github.com/ARMAN-KADIWAL/extra_work_123hy#android-project-chatwave)

**07. [Turbo C Data Structures](https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs)** · *C / algorithms*  
20 college programs covering searches, sorts, and data structures. [View the program list](https://github.com/ARMAN-KADIWAL/TurboC-Data-Structures-Programs#programs)

### Security & portfolio

<img src="./assets/afterlight/security.svg" width="100%" alt="" />

**08. [CISSP Study Portfolio](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-)** · *Information security / independent study*  
An eight-domain study roadmap, with exercises and a progress tracker. This is preparation, not a certification claim. [Open the tracker](https://github.com/ARMAN-KADIWAL/Certified-Information-Systems-Security-Professional-CISSP-/blob/main/docs/PROGRESS.md)

**09. [Afterlight Profile Source](https://github.com/ARMAN-KADIWAL/ARMAN-KADIWAL)** · *SVG / motion design*  
This portfolio’s source: self-hosted animations, responsive artwork, accessible motion settings, and a contribution workflow. [Browse the art](./assets/afterlight/) · [Read the maintenance notes](./docs/PROFILE_MAINTENANCE.md)

## GhostDock incident replay

Three failed probes. One local restart attempt. A simulated EC2 replacement is verified at **22 seconds on the demo clock**. The replay follows the saved journal, not a live production run.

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

## Contribution trail

<a href="https://github.com/ARMAN-KADIWAL#js-contribution-activity-description">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/main/assets/workbench/calendar-link.png" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/ARMAN-KADIWAL/ARMAN-KADIWAL/output/snake.svg" width="100%" alt="A snake follows my GitHub contribution calendar. Open the calendar." />
</picture>
</a>

[Browse all repositories](https://github.com/ARMAN-KADIWAL?tab=repositories) · [How the artwork is made](./docs/PROFILE_MAINTENANCE.md)
