<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:ff512f,100:dd2476&amp;height=200&amp;section=header&amp;text=Robotics%20Project%20Showreel&amp;fontSize=46&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=36&amp;desc=Demonstration%20and%20competition%20footage%20%C2%B7%20Git%20LFS&amp;descAlignY=58&amp;descSize=17" alt="Robotics Project Showreel" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Videos-6-FF512F?style=for-the-badge" alt="Videos: 6">
  <img src="https://img.shields.io/badge/Git_LFS-F64935?style=for-the-badge&amp;logo=gitlfs&amp;logoColor=white" alt="Git LFS">
  <img src="https://img.shields.io/badge/Robocon-2023-E52D27?style=for-the-badge" alt="Robocon: 2023">
  <img src="https://img.shields.io/badge/Format-MP4-555555?style=for-the-badge" alt="Format: MP4">
</p>

Demonstration and competition footage for the robotics projects in this account.
Each video is the working proof for a repository that holds the design files — the
CAD, firmware and PCB sources live there; the evidence that any of it ran lives
here.

All files are stored with **Git LFS**.

## 🎞️ Previews

Click a preview to open the full video.

<table>
<tr>
<td align="center" width="33%"><a href="Demostration%20Videos/Competition%20Video-International%20Competition.mp4"><img src="previews/international.gif" alt="ABU Robocon 2023 — international final" width="100%"></a><br><sub>ABU Robocon 2023 — international final</sub></td>
<td align="center" width="33%"><a href="Demostration%20Videos/Competition%20Video-Domestic%20competition.mp4"><img src="previews/domestic.gif" alt="Robocon 2023 — Chinese national competition" width="100%"></a><br><sub>Robocon 2023 — Chinese national competition</sub></td>
<td align="center" width="33%"><a href="Demostration%20Videos/Drone-Demostration%20Video.mp4"><img src="previews/drone.gif" alt="Chiyu A-60 agricultural spraying drone" width="100%"></a><br><sub>Chiyu A-60 agricultural spraying drone</sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" width="33%"><a href="Demostration%20Videos/A%20calligraphy%20robot-Domostration%20Video.mp4"><img src="previews/calligraphy.jpg" alt="Brush calligraphy robot" width="100%"></a><br><sub>Brush calligraphy robot</sub></td>
<td align="center" width="33%"><a href="Demostration%20Videos/A%20seesaw%20robot-Domostration%20Video.mp4"><img src="previews/seesaw.gif" alt="Seesaw balancing robot" width="100%"></a><br><sub>Seesaw balancing robot</sub></td>
<td align="center" width="33%"><a href="Demostration%20Videos/Flexible%20exoskeleton%20device-Demostration%20Video.mp4"><img src="previews/exoskeleton.gif" alt="Flexible exoskeleton device" width="100%"></a><br><sub>Flexible exoskeleton device</sub></td>
</tr>
</table>

## 🎬 Index

| Video | Project | Sources |
|---|---|---|
| `Competition Video-International Competition.mp4` | ABU Robocon 2023, *Casting Flowers over Angkor Wat* — international final | [`Robocon2023-Elephant-Robot`](https://github.com/pengyu-jing/Robocon2023-Elephant-Robot) |
| `Competition Video-Domestic competition.mp4` | Robocon 2023 — Chinese national competition | [`Robocon2023-Elephant-Robot`](https://github.com/pengyu-jing/Robocon2023-Elephant-Robot) |
| `Drone-Demostration Video.mp4` | Chiyu A-60 agricultural spraying quadcopter, 50 L tank, ~90 kg class | *no public repository* |
| `A calligraphy robot-Domostration Video.mp4` | Brush calligraphy robot — 3R arm on a lead-screw linear stage | [`Calligraphy-Writing-Robot`](https://github.com/pengyu-jing/Calligraphy-Writing-Robot) |
| `A seesaw robot-Domostration Video.mp4` | Seesaw balancing robot — three-wheel differential drive, nine-axis IMU | *no public repository* |
| `Flexible exoskeleton device-Demostration Video.mp4` | Flexible exoskeleton device | *no public repository* |

## 📁 Repository structure

```
Demostration Videos/           all six clips, MP4, Git LFS
.gitattributes                 LFS tracking rules
```

Flat by design: this is an index, not a project. Nothing here is built or run —
the directory exists so that each source repository can link to a stable URL for
its footage rather than embedding large binaries of its own.

## 📥 Getting the files (Git LFS)

This repository tracks its files with Git LFS, and `.gitattributes` itself was
committed *through* the LFS filter — the rule is `* filter=lfs diff=lfs merge=lfs
-text`, and `*` matches `.gitattributes` too. On clone, Git reads the pointer text
as attribute rules, prints

```
https://git-lfs.github.com/spec/v1 is not a valid attribute name: .gitattributes:1
```

and then skips the smudge filter entirely — so every file arrives as a pointer
stub even when `git-lfs` is installed. Recover the real content with:

```sh
git clone git@github.com:pengyu-jing/Robotics-Project-Showreel.git
cd Robotics-Project-Showreel
git lfs install --local
git lfs pull                       # or --include="<path>" for one file
```

To fetch a single clip instead of all six:

```sh
git lfs pull --include="Demostration Videos/Drone-Demostration Video.mp4"
```

A pointer stub is a short text file starting with
`version https://git-lfs.github.com/spec/v1`; if you see that where a source file
or a video should be, the pull has not run.

To fix this permanently, exclude `.gitattributes` from its own wildcard — add a
line such as `.gitattributes -filter -diff -merge text` after the `*` rule and
re-commit it as a plain file.

## 🔗 Related repositories

- [`Robocon2023-Elephant-Robot`](https://github.com/pengyu-jing/Robocon2023-Elephant-Robot) — ABU Robocon 2023 R2 robot: swerve chassis, ring launchers, 17 in-house PCBs
- [`Calligraphy-Writing-Robot`](https://github.com/pengyu-jing/Calligraphy-Writing-Robot) — brush calligraphy robot: STM32F405, bus servos, linear stage

## 📝 Note on filenames

The directory and several files spell it *Demostration* / *Domostration* rather
than *Demonstration*. The names are left as they are because they are already
linked from elsewhere; renaming them would rewrite LFS pointers and break those
links.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:dd2476,100:ff512f&amp;height=110&amp;section=footer" alt="" width="100%">
</p>
