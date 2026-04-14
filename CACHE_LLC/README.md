# Last Level Cache (LLC) Design with MESI Coherence and Pseudo-LRU Replacement

## Overview

This project implements a Last Level Cache (LLC) model designed for multi-core systems, focusing on cache coherence, efficient replacement policies, and realistic memory hierarchy behavior.

The cache is modeled as a set-associative structure with support for:
* MESI coherence protocol
* Pseudo-Least Recently Used (PLRU) replacement
* Write-allocate policy
* Multi-processor shared memory interactions

This project emphasizes both design and verification, making it representative of real-world CPU cache subsystems.
---
## Key Features
1. Cache Architecture
•	Configurable cache size (e.g., 16 MB)
•	16-way set associative design
•	Tag, valid, dirty, and coherence state bits per line
•	Address decomposition: Tag | Index | Offset

2. MESI Cache Coherence Protocol
Supports all four states:
1.	Modified (M)
2.	Exclusive (E)
3.	Shared (S)
4.	Invalid (I)
Handles:
•	Processor read/write requests
•	Snoop-based coherence (BusRd, BusRdX, Invalidate)
•	Ensures data consistency across multiple cores

3. Replacement Policy – Pseudo-LRU (PLRU)
•	Tree-based PLRU implementation for 16-way associativity
•	Efficient approximation of true LRU with reduced hardware cost
•	Dynamic update on every cache access

4.Read/Write Behavior
•	Write-once policy – Write through once and Write-allocate policy for every miss later
•	Hit/miss detection
•	Dirty bit handling and write-backs to memory
•	Cache line allocation and eviction

5. Verification & Testing
Directed and random test cases
Validation of:
•	MESI state transitions
•	Snoop hits and misses
•	Replacement correctness
•	Simulation automation via Makefile
---
How to Run
1. Load Simulator (QuestaSim / ModelSim)
If not available, add it using `addpkg` and select “Run and Exit”
2. Go to Project Directory
cd /u/username /current directory/---
3. make compile
4. make mode=1 input_file=TRACE_FILES/t0.din

Test Plan
1.Functionality Tests
•	Read/Write correctness
•	Cache hit/miss behavior

2.Coherence Tests
•	MESI state transitions
•	Multi-core interaction validation

3.Replacement Policy Tests
•	PLRU victim selection correctness

4.Boundary Conditions
•	Full cache scenarios
•	Repeated evictions and write-backs
---
Design Highlights
•	Modeled a realistic multi-core cache subsystem
•	Implemented hardware-efficient PLRU instead of true LRU
•	Designed MESI FSM for coherence correctness
•	Built a modular and scalable architecture
•	Automated simulation using Makefile for regression testing
---
Future Improvements
•	Extend to MOESI protocol
•	Add inclusive/exclusive cache hierarchy modeling
•	Integrate AXI-based memory interface
•	Develop UVM-based verification environment
---
 Skills Demonstrated
•	Computer Architecture (Cache Design, Memory Hierarchy)
•	SystemVerilog 
•	RTL Design
•	Cache Coherence Protocols (MESI)
•	Verification & Testbench Development
•	Debugging & Simulation (QuestaSim)
•	Makefile Automation
---
Author
THANMAI NEELAMPALLI
Graduate Student – Electrical and Computer Engineering
---
Notes
This project was developed as part of academic coursework and enhanced independently to reflect industry-relevant design and verification practices.
