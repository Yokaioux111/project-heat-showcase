![Project Heat — Computer vision portfolio](assets/cover.png)

# Project Heat

**Embedded systems · Real-time computer vision · Working prototype**

I built Project Heat to study how reliably a system can follow a moving object on screen. The challenge is keeping track of the same object as its apparent size changes, nearby objects cross its path, or it briefly disappears.

## Embedded systems overview

I built a standalone embedded prototype that follows moving objects on screen. My main engineering challenge was keeping the system responsive while it tracks motion, checks whether an action is still valid and reports its behavior to the operator.

```mermaid
flowchart TB
    H(["PROJECT HEAT · Embedded prototype"])
    H --- V["Real-time vision<br/>Follow objects across frames"]
    H --- C["Embedded control<br/>Respond within timing limits"]
    H --- O["Operator interface<br/>Monitor and pause a session"]
    V --- T["Validation · Replay sessions and measure response time"]
    C --- T
    O --- T
    classDef hero fill:#10141B,color:#FF984F,stroke:#FF8846,stroke-width:2px
    classDef area fill:#1B2635,color:#FAFAF9,stroke:#688098
    classDef test fill:#10313B,color:#A2F3F8,stroke:#66E1ED
    class H hero
    class V,C,O area
    class T test
```

The diagram groups engineering responsibilities. Hardware connections and internal data paths remain private.

One example is a delayed observation. Even if the original detection was correct, the object may have moved by the time the system can respond. I use repeatable tests to check that the prototype rejects stale observations and that the operator can interrupt a session.

## Selected annotations

I estimate that the full collection contains **more than 25,000 samples**. Each of the three panels below shows an enlarged detail with its two reference boxes and class IDs. The panels use different magnifications to keep small annotations legible.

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

This repository presents selected examples of my work. I keep the source code, detailed system architecture, hardware design, trained models and full dataset private. This showcase contains no implementation files or build instructions.
