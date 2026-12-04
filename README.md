# SystemVerilog-Packet-Router-Verification
SystemVerilog testbench that verifies a packet router using unpacked arrays and a queue-based scoreboard, including a router with an injected bug to prove the testbench catches errors.

# Packet Router Verification in SystemVerilog

> A testbench that checks whether a packet router sends every packet to the right place, and proves it can catch a faulty one.

**Status:** Project Based Learning (PBL) lab work | B.Tech Electronics Engineering

## Overview

A packet router is like a sorting office: each packet arrives with an address and must be delivered to the correct output. Verification is the job of proving it really does that every time, not just in the cases you thought of.

This project builds a **SystemVerilog verification environment** for a packet router. It uses **unpacked arrays** to model packet data and a **queue-based scoreboard** that remembers what was sent and compares it with what actually comes out.

## Features

- Packet data modeled with **unpacked arrays**
- **Queue-based scoreboard**: expected packets are queued on input and checked against outputs
- A router with an **injected bug** to confirm the testbench detects mismatches
- Pass/fail reporting from simulation

## How it works

```
Stimulus (packets) -> Router (DUT) -> Output
        |                                |
        +--> Scoreboard queue (expected) --> Compare --> PASS / FAIL
```

1. The testbench generates packets and drives them into the router.
2. Each packet is also pushed into a scoreboard queue as the *expected* result.
3. When the router outputs a packet, the scoreboard pops the matching expected one and compares them.
4. Any mismatch is reported as an error.
5. The same testbench is run on a **buggy router** to show that the errors are caught.


## Running the simulation

Use any SystemVerilog simulator (e.g., ModelSim/Questa, Vivado Simulator, or EDA Playground):

1. Add the design and testbench files to a new project.
2. Set the testbench as the top module.
3. Run the simulation and check the console for PASS / FAIL messages.


## Key learnings

- Unpacked arrays and queues for modeling data and tracking expected results
- Building a self-checking testbench with a scoreboard
- Why bug injection matters: a testbench is only trustworthy if it fails on bad designs

## Future scope

- Random packet generation and constrained-random testing
- Functional coverage to measure how much was tested
- Upgrading to a class-based, UVM-style environment

## Author

Khushi Girnare, B.Tech Electronics Engineering, YCCE Nagpur
