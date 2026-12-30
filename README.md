<div align="center">

<img src="docs/icon.png" width="96" alt="">

# Vitals

[![BloodPkg](https://bloodpkg.org/badge/2ntlaks/vitals.svg)](https://bloodpkg.org/pkg/2ntlaks/vitals/)

**See what your PC is doing, in plain words.**

A tiny Windows system monitor that pours your memory into a blood vial.<br>
Written entirely in [Blood](https://github.com/anomalyco/blood).

<img src="docs/demo.gif" width="860" alt="Vitals in use: pointing at layers of the vial, clicking an app to see what closing it would free, switching to dark mode, and shrinking to the mini strip">

</div>

Task Manager gives you numbers. Vitals gives you a sentence: what is going on, which app is behind it, and what closing that app would change.

## What it does

| | |
|---|---|
| **Plain-English headline** | "Memory is getting tight", followed by the app responsible and what you would gain without it. |
| **The vial** | The whole tube is your memory. Every red layer is an app, yellow is Windows and everything else, and the empty top is free. |
| **Rewind** | Point at the chart to see processor and memory use, the busiest app and the change in memory since the preceding reading. When memory rises, Vitals shows which app grew most at the same time. |
| **Quiet apps** | Finds apps that hold memory without doing anything, and suggests the largest one to close. |
| **Try before you close** | Click an app to see where memory would land without it. Closing takes two clicks and works like the app's own X button, so it can still ask you to save. |
| **Growth** | "up 320 MB" compares an app with its first reading. The headline calls out growth after three consecutive rises of at least 32 MB per minute. Ten such rises totalling at least 500 MB flag a possible leak. Normal work can cause this too. |
| **Mini mode** | A small strip that floats above your other windows. |
| **Made for sharing** | **Hide names** swaps app names for "App 1", "App 2". **Copy picture** puts a clean image on your clipboard. |

It also shows processor cores, graphics, disk space, internet speed, battery and uptime, in a light or dark theme that follows Windows.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/dark.png">
  <img src="docs/light.png" width="860" alt="Vitals: a headline about memory, a five-minute chart, a vial with one layer per app, and a list of apps">
</picture>

<br>

<img src="docs/mini.png" width="300" alt="Mini mode: processor, memory and graphics figures above the vial lying on its side">
</div>

## Light on your machine

A monitor should not be the thing slowing you down.

| | Measured |
|---|---|
| Program size | Under 300 KB, one file, nothing to install |
| Processor use | about 0.13% of the machine |
| Memory (private) | about 15 MB |

<sub>Release build on a Ryzen 7 PRO 250 (16 threads) with Windows 11, window open and pointer elsewhere. It animates while you point at it, which costs a little more.</sub>

## Download

Get **Vitals.exe** from the [latest release](https://github.com/2Ntlaks/vitals/releases/latest) and double-click it. There is nothing to install, and deleting the file removes it.

- Needs 64-bit Windows 10 or 11 and a processor from about 2015 or later (one with AVX2).
- The program is not code-signed, so Windows may show "Windows protected your PC" the first time. If you are happy to run it, choose **More info**, then **Run anyway**. If you would rather not, build it yourself below.
- Each release lists the file's SHA-256, so you can check your copy with `Get-FileHash Vitals.exe`.

## Build it

You need 64-bit Windows 10 or 11 and [Blood](https://github.com/anomalyco/blood) 0.0.26, with the Clang and Windows libraries its Windows guide asks for. Vitals has no other dependencies.

```powershell
git clone https://github.com/2Ntlaks/vitals
cd vitals
blood test
blood build vitals.main -o Vitals.exe
.\Vitals.exe
```

Blood is pre-alpha and changes between versions, so other releases may need small edits.

## Using it

| Do this | To |
|---|---|
| Click an app, or press <kbd>Up</kbd> / <kbd>Down</kbd> | See what closing it would free |
| Confirm **Close this app** | See the measured memory change and space available two seconds after the app exits. Other apps can affect the result. Vitals waits up to 30 seconds for confirmation. |
| Point at the chart | Rewind |
| Point at the yellow layer | See what is in it |
| Drag the top bar | Move the window |
| Click the mini strip | Return to the full window |
| <kbd>Esc</kbd> | Clear the selection, or leave mini mode |

## How it works

```mermaid
flowchart LR
    W["Windows<br>process, core, network<br>and graphics tables"] -->|once a second| S["scan.blood<br>bytes to apps"]
    S --> M["meter.blood<br>five minutes of history"]
    M --> T["story.blood<br>numbers to words"]
    M --> V["view.blood<br>the page"]
    T --> V
    V --> P["paint.blood<br>GDI+"]
    P --> D["main.blood<br>window and input"]
```

- **No C, no unsafe blocks.** Every Windows function is declared in [`win.blood`](win.blood) and allow-listed in [`package.blood`](package.blood).
- **One question for all processes.** A single system call returns every process, so Vitals does not open each one every second.
- **The logic is testable.** Table parsing and wording are plain functions, covered in [`logic_tests.blood`](logic_tests.blood).

## Good to know

- Vitals makes no network requests and saves nothing to disk.
- It never force-quits anything. Windows' own parts, and apps without a window, cannot be closed from it.
- App memory is the private working set, the figure Task Manager shows. Processor use can differ slightly from Task Manager, which also accounts for clock speed.
- "Quiet" means very little processor use since Vitals opened. An app can be quiet and still matter to you.
- Names come from the programs themselves, so a few may look unfamiliar.

## License

[MIT](LICENSE)
