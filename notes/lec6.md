# CSE301 – Computer Organization
## Lecture 6 — Memory Systems and Cache Performance
---

## 1. Characteristics of Memory Systems

### 1.1 Location

| Type | Description | Examples |
|---|---|---|
| Internal Memory | Directly accessible by the CPU. | CPU registers, cache, main memory |
| External Memory | Accessible by the CPU through an I/O module. | Secondary storage, disks, tapes |


### 1.2 Access Method

| Access Method | Organization of Data | Read/Write Mechanism | Access Time Depends On | Example |
|---|---|---|---|---|
| **Sequential** | Data is organized in a linear sequence. | Access proceeds through the data in order until the required item is reached. | The position of the required data and the amount of data that must be passed before reaching it. | Magnetic tape |
| **Direct** | Data is organized into individually addressable blocks or records. | The system moves to the required location, then accesses the data within that region. | The location of the required block and the time needed to position the read/write mechanism. | Magnetic disk |
| **Random** | Each memory location has a unique address and can be accessed independently. | The address is supplied directly to select the required location. | The memory access operation, rather than the location being accessed. Access time is approximately independent of location. | RAM (SRAM and DRAM) |
| **Associative** | Data is identified by its content rather than by a specific address. | The supplied search value is compared with stored contents, typically in parallel. | The comparison and selection circuitry. | Associative memory (CAM) |

### 1.3 Capacity

- **Internal memory:** Usually measured in bytes or words.
- **External memory:** Usually measured in bytes.

### 1.4 Unit of Transfer

| Memory Type | Unit of Transfer |
|---|---|
| Internal Memory | Number of bits transferred at a time. It is governed by the data bus width (number of data lines). |
| External Memory | A block of data, which is usually much larger than a word. |


### 1.5 Performance

Memory performance is mainly described using two measurements:

**1. Access Time**

The time required to perform a read or write operation.

It depends on the access method:

- **Random access:** Time between presenting an address and obtaining the data.
- **Non-random access:** Time required to position the read/write mechanism at the desired location.

**2. Cycle Time**

The total time required to complete one memory operation and prepare for the next operation.

`Cycle Time = Access Time + Recovery Time`

Where:

- Access time: Time needed to perform the memory operation.
- Recovery time: Additional time required before another operation can begin.

### 1.6 Physical Type


| Physical Type | Description | Examples |
|---|---|---|
| Semiconductor | Stores data using electronic circuits. | RAM, ROM |
| Magnetic | Stores data using magnetic properties. | Hard disks, magnetic tapes |
| Optical | Uses optical technology to read and store data. | CDs, DVDs |

### 1.7 Physical Characteristics


**A. Volatility**

- **Volatile:** Information is lost when the power is turned off.
- **Non-volatile:**  Information is retained even when power is removed.


**B. Erasability**

Erasability describes whether stored information can be erased.

### 1.8 Organization

Organization describes the physical arrangement of bits to form words.

<div class="page-break"></div>

## 2. Principle of Locality

### 2.1 The Memory Wall

CPU performance has increased faster than memory performance.

Ideally, we would like to have memory with:

- The speed of SRAM.
- The capacity of a disk.
- The low cost per GB of a disk.

However, these three properties cannot be achieved together using a single memory technology.

This problem is known as the **Memory Wall**.

### 2.2 Principle of Locality

Programs usually access only a small proportion of their address space at any particular time.

This behavior is called the **Principle of Locality**.

There are two main types of locality:

<div style="text-align:center">
  <img src="../images/lec6/Temporal and Spatial Locality.png" width="650"><br>
</div>

### 2.3 Memory Hierarchy and Locality

Memory hierarchy organizes storage components according to their speed, capacity, and cost.

<div style="text-align:center">
  <img src="../images/lec6/Memory Hierarchy Infographic.png" width="700"><br>
</div>

**Important Terms**

- **Block (Cache Line):** The unit of data transferred between memory levels. A block may contain multiple words.
- **Hit:** The requested data is present in the upper memory level.
- **Hit Ratio:** The fraction of accesses satisfied by the upper level.

`Hit Ratio = Number of Hits / Total Accesses`

- **Miss:** The requested data is absent, so the required block must be copied from the lower memory level.
- **Miss Ratio:** The fraction of accesses that result in misses.

`Miss Ratio = Number of Misses / Total Accesses`

`Miss Ratio = 1 - Hit Ratio`

- **Miss Penalty:** The time required to fetch the required block from the lower memory level.

---

## 3. Disk Storage, Sectors and Access Time

### 3.1 Disk Storage

Disk storage is a **non-volatile, rotating magnetic storage** technology.

A magnetic disk consists of:

- **Platters:** Circular surfaces used to store data.
- **Tracks:** Concentric circles on the disk surface.
- **Sectors:** Subdivisions of tracks that contain data.
- **Cylinder:** A collection of tracks at the same position across multiple disk surfaces.
- **Read/Write Heads:** Used to read and write information on the disk.

<div style="text-align:center">
  <img src="../images/lec6/Hard Disk Drive Structure Diagram.png" width="650"><br>
</div>

<div class="page-break"></div>

### 3.2 Disk Sectors

Each sector records:

<div style="text-align:center">
  <img src="../images/lec6/disk sectors.png" width="700"><br>
</div>

### 3.3 Disk Access Time

Accessing a disk sector involves several stages:
<div style="text-align:center">
  <img src="../images/lec6/Disk access time.png" width="700"><br>
</div>

For an idle disk, queuing delay is zero.

### 3.4 Disk Access Time Example

**Given:**

- Sector size = 512 bytes.
- Rotational speed = 15,000 RPM.
- Average seek time = 4 ms.
- Transfer rate = 100 MB/s.
- Controller overhead = 0.2 ms.
- Disk is idle.

Calculate the average read time.

<div class="answer-area" style="--lines:6;"></div>

## 4. SRAM Technology

### 4.1 What is SRAM?

**Static Random Access Memory (SRAM)** is a volatile semiconductor memory technology primarily designed for speed, with capacity as a secondary consideration.

### 4.2 SRAM Characteristics

<div style="text-align:center">
  <img src="../images/lec6/SRAM.png" width="700"><br>
</div>


### 4.3 SRAM Memory Organization

The basic organization includes:

<div style="text-align:center">
  <img src="../images/lec6/SRAM Memory Organization Diagram.png" width="700"><br>
</div>


## 5. DRAM Technology

### 5.1 What is DRAM?

**Dynamic Random Access Memory (DRAM)** is a volatile semiconductor memory technology that stores each bit as an electrical charge in a capacitor.

Unlike SRAM, DRAM requires periodic refreshing to maintain stored information.

### 5.2 DRAM Storage Mechanism

A typical DRAM cell consists of:

<div style="text-align:center">
  <img src="../images/lec6/DRAM.png" width="650"><br>
</div>

### 5.3 DRAM Characteristics

- Data is stored as a charge in a capacitor.
- A single transistor is used to access the charge.
- Has higher latency than SRAM.
- Must be periodically refreshed because the stored charge gradually leaks away.
- Refreshing involves reading the contents and writing them back.
- Refreshing is performed on a DRAM row.


### 5.4 DRAM Refreshing

Because the capacitor gradually loses its charge, DRAM must periodically refresh its stored data.

The refresh process involves:

1. Reading the contents of a DRAM row.
2. Restoring the stored charge.
3. Writing the data back.

Without refreshing, the stored information may be lost.

### 5.5 DRAM Memory Organization

The organization includes:

<div style="text-align:center">
  <img src="../images/lec6/DRAM Memory Organization Diagram.png" width="670"><br>
</div>


## 6. Advanced DRAM Organization and Performance Factors

### 6.1 Advanced DRAM Organization


<div style="text-align:center">
  <img src="../images/lec6/burst mode.png" width="670"><br>
</div>

### 6.2 Double Data Rate (DDR) DRAM

<div style="text-align:center">
  <img src="../images/lec6/DDR.png" width="670"><br>
</div>

### 6.3 Quad Data Rate (QDR) DRAM

<div style="text-align:center">
  <img src="../images/lec6/QDR.png" width="700"><br>
</div>

### 6.4 DRAM Performance Factors

**1. Row Buffer**

- Allows several words to be read and refreshed in parallel.
- Reduces the need to access the same row repeatedly.
- Helps improve memory access efficiency.

**2. Synchronous DRAM (SDRAM)**

- Allows consecutive accesses in bursts without sending each address separately.
- Synchronizes memory operations with a clock.
- Improves memory bandwidth.

**3. DRAM Banking**

- Divides memory into multiple independent banks.
- Allows simultaneous access to multiple DRAM banks.
- Improves memory bandwidth by overlapping memory operations.

### 6.5 Increasing Memory Bandwidth

**Memory Bandwidth** is the amount of data that can be transferred between memory and the processor per unit of time.


**Example:**  
- Cache block size = 4 words.
- DRAM width = 1 word.
- 1 bus cycle for address transfer.
- 15 bus cycles per DRAM access.
- 1 bus cycle per data transfe

Find the miss penality and bandwidth for each of the following schemes:

<div style="text-align:center">
  <img src="../images/lec6/row buffer and bus.png" width="700"><br>
</div>

#### A. One-Word-Wide Memory

<div class="answer-area" style="--lines:4;"></div>

#### B. Four-Word-Wide Memory

<div class="answer-area" style="--lines:4;"></div>

#### C. Four-Bank Interleaved Memory

<div class="answer-area" style="--lines:4;"></div>

---

## 7. Measuring Cache Performance and Bandwidth

### 7.1 Components of CPU Time

CPU time can be divided into two main components:

**1. Program Execution Cycles**

- Cycles required to execute the program.
- Includes cache hit time.

**2. Memory Stall Cycles**

- Additional cycles caused mainly by cache misses.
- The CPU may need to wait while the required block is fetched from the next memory level.

Therefore:

`Total CPU Cycles = Program Execution Cycles + Memory Stall Cycles`

### 7.2 Memory Stall Cycles

Under the simplifying assumptions:

`Memory Stall Cycles = Memory Accesses × Miss Rate × Miss Penalty`


### 7.3 Cache Performance Example

**Given:**

- Instruction cache miss rate = 2%.
- Data cache miss rate = 4%.
- Miss penalty = 100 cycles.
- Base CPI (ideal cache) = 2.
- Load and store instructions = 36% of all instructions.

Calculate the actual CPI and comapre it to ideal.

<div class="answer-area" style="--lines:8;"></div>

### 7.6 Average Memory Access Time (AMAT)

Hit time is also important when evaluating cache performance.

**Average Memory Access Time (AMAT)** considers both:

- Time required to access data when it is present in the cache.
- Additional time required when a cache miss occurs.

The formula is:

`AMAT = Hit Time + (Miss Rate × Miss Penalty)`

Where:

- **Hit Time:** Time required to access data in the cache.
- **Miss Rate:** Fraction of memory accesses that result in a miss.
- **Miss Penalty:** Additional time required to fetch data from the lower memory level.

**Example**

Given:

- CPU clock cycle = 1 ns.
- Hit time = 1 cycle.
- Miss penalty = 20 cycles.
- Instruction cache miss rate = 5%.

Calculate AMAT.

<div class="answer-area" style="--lines:4;"></div>