# LightSolo

![Cover illustration](images/cover.png)

An educational Bitcoin solo miner for macOS. It connects directly to Bitcoin nodes, with no mining pool and no Bitcoin Core installation.

The goal is to learn how the protocol works. The chance of finding a block on a laptop is practically zero.

## Features

- Downloads block headers from the first block and checks the chain links, proof of work, difficulty and timestamps
- Starts mining only after two different nodes agree on the latest header
- Manual mode: one click performs one real hash attempt
- Processor limit from 0.1% to 25% of one core, with battery protection
- Local web dashboard and a native macOS menu bar widget

## Engineering highlights

- The Bitcoin peer-to-peer protocol is implemented over TCP using only the Python standard library.
- The dashboard is available only on the local computer, through a random private link.
- 16 automated tests pass.

## Built with

Python · Swift · SwiftUI · HTML

---
The source code is private. This page presents the project.
