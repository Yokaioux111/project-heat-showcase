![Project Heat — Computer vision portfolio](assets/cover.png)

# Project Heat

**Real-time computer vision · Working prototype · Independent project**

I built Project Heat to study how reliably a system can follow a moving object on screen. The challenge is keeping track of the same object as its apparent size changes, nearby objects cross its path, or it briefly disappears.

## Selected annotations

These three examples come from my labeled dataset. Each panel shows an enlarged detail with its two reference boxes and class IDs. The panels use different magnifications to keep small annotations legible.

| Sample 01 | Sample 02 | Sample 03 |
| :---: | :---: | :---: |
| ![Reference detail 01, classes 2 and 3](assets/detail-01.png) | ![Reference detail 02, classes 2 and 3](assets/detail-02.png) | ![Reference detail 03, classes 0 and 1](assets/detail-03.png) |

The boxes reproduce the supplied annotations. They illustrate the labeling task and provide no measure of model accuracy.

## What I built

- A working prototype that detects and tracks objects in real time.
- An interactive dashboard for reviewing behavior during a session.
- Repeatable tests for comparing tracking behavior across revisions.

## Current focus

A correct detection in one frame can still lead to a missed selection a few frames later. I am investigating those sequences to improve tracking consistency and measure the delay between an event and the system’s response.

## Portfolio only

This repository presents selected examples of my work. I keep the source code, system architecture, hardware design, trained models and full dataset private. This showcase contains no implementation files or build instructions.
