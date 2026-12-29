<p align="center"><img src="images/cover.png" alt="Illustration of a laptop connected to a blockchain network" width="720"></p>

<h1 align="center">LightSolo</h1>

<p align="center">A small Bitcoin miner built to learn how the network really works.</p>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-standard_library_only-3776AB?logo=python&logoColor=white">
<img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white">
<img alt="macOS" src="https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white">
</p>

## Overview

Most mining programs connect to a pool or to a full Bitcoin installation. LightSolo does neither. It speaks the Bitcoin network protocol itself, checks the chain of block headers, builds its own block and tries to solve it.

> **This is a learning project, not a way to earn money.** The chance of a laptop finding a block is practically zero, and the dashboard shows that chance openly.

## Dashboard

The interface is in Arabic and runs only on the user's own computer.

![LightSolo dashboard](images/dashboard.png)

<details>
<summary><b>Phone-sized layout</b></summary>
<br>
<img src="images/mobile.png" alt="LightSolo dashboard in a narrow window" width="360">
</details>

*Screenshots use demo values.*

## Features

- Continuous mining, or manual mode where one click makes one real attempt
- Processor limit from 0.1% to 25% of a single core
- Pauses on battery power unless the user allows it
- Saved statistics: speed, total attempts, best result and probability
- Native macOS menu bar control and a desktop widget in three sizes

## How it works

```mermaid
flowchart LR
    A[Find Bitcoin nodes] --> B[Download block headers]
    B --> C[Verify every header]
    C --> D{Two nodes agree?}
    D -- No --> A
    D -- Yes --> E[Build a block]
    E --> F[Try hashes]
    F --> G[Broadcast a solution]
```

## Engineering challenges

**Speaking the Bitcoin protocol.** The connection, handshake and messages are written directly over TCP, without a Bitcoin library.

**Trusting no single node.** Each header is checked for its link to the previous one, its proof of work, its difficulty and its time. Mining starts only when two different nodes agree on the latest header.

**Staying light.** The miner works in short bursts and rests between them to respect the processor limit.

**Protecting the local dashboard.** It listens only on the local computer. Each start creates a new random access link, and requests without it are refused.

## Testing

16 automated tests cover known real blocks, address formats, block building, network messages, saved statistics and dashboard access.

## Limits

LightSolo checks block headers, not every transaction, so it is not a full Bitcoin node. It builds blocks that contain only the reward transaction.

## Technology

Python standard library · Swift · SwiftUI · HTML, CSS and JavaScript

---

<sub>The source code is private. I can walk through it in an interview. © 2026 Ahmed Bakroon. All rights reserved.</sub>
