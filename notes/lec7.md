# CSE301 – Computer Organization
## Lecture 7 — Cache Mapping and Advanced Cache Concepts
---

## 1. Cache Mapping

A cache mapping function determines where a block of main memory can be placed in the cache.


<table class="tutorial-table">
<tr>
    <th></th>
    <th>Direct Mapping</th>
    <th>Associative Mapping</th>
    <th>Set Associative Mapping</th>
</tr>
<tr>
    <th>Schematic</th>
    <td><img src="../images/lec6/DirectCache.png" width="200"></td>
    <td><img src="../images/lec6/AssocCache.png" width="175"></td>
    <td><img src="../images/lec6/SetAssocCache.png" width="200"></td>
</tr>
<tr>
    <th>Address format</th>
    <td><img src="../images/lec6/DirectMapping.png" width="200"></td>
    <td><img src="../images/lec6/AssociativeMapping.png" width="200"></td>
    <td><img src="../images/lec6/SetAssociative.png" width="200"></td>
</tr>
<tr>
    <th>Memory Size ≡ No. of addressable units</th>
    <td> 2<sup>s+w</sup> word</td>
    <td>2<sup>s+w</sup> word</td>
    <td>2<sup>s+w</sup> word</td>
</tr>
<tr>
    <th>Block size ≡ Line size</th>
    <td>2<sup>w</sup> word</td>
    <td>2<sup>w</sup> word</td>
    <td>2<sup>w</sup> word</td>
</tr>
<tr>
    <th>No. of blocks in MM</th>
    <td>2<sup>s</sup> block</td>
    <td>2<sup>s</sup> block</td>
    <td>2<sup>s</sup> block</td>
</tr>
<tr>
    <th>No. of cache lines</th>
    <td>2<sup>r</sup> line</td>
    <td>undet. </td>
    <td>k * 2<sup>d</sup> line</td>
</tr>
<tr>
    <th>Cache size</th>
    <td>2<sup>r</sup> x 2<sup>w</sup> word</td>
    <td>undet. </td>
    <td>k x 2<sup>d</sup> x 2<sup>w</sup> word</td>
</tr>
<tr>
    <th>Cache Sets</th>
    <td> - </td>
    <td> - </td>
    <td> 2<sup>d</sup> set</td>
</tr>
<tr>
    <th>Tag Size</th>
    <td>s-r bit</td>
    <td>s bit</td>
    <td>s-d bit</td>
</tr>
<tr>
    <th>Pros & Cons</th>
    <td style="text-align: left">+ Simple Addressing <br>
    + Fixed Location<br>
    + Fast Access<br>
    - Cache miss frequently happen
    </td>
    <td style="text-align: left">+ Cache hit rate is much better <br>
    - Harder to implement comparison circuit <br>
    - Slow access
    </td>
    <td>
    -
    </td>
</tr>

</table>

---

### 2. Replacement Algorithms

* **Direct Mapping:**
  No replacement needed — each memory block maps to a fixed cache line.

* **Associative & Set-Associative Mapping:**
  When a replacement is required:

  1. **Least Recently Used (LRU):** Replace the block that has not been used for the longest time.
  2. **First In First Out (FIFO):** Replace the oldest block in the cache (based on entry time).
  3. **Least Frequently Used (LFU):** Replace the block accessed the least number of times (counter-based).
  4. **Random:** Replace a randomly chosen block.

---

## 3. Read/Write Policies

**Read Policy**  

* **Read Hit:**

  * Data is read directly from the cache.

* **Read Miss:**

  1. **Read-through:** Read directly from memory while loading the block in the cache.
  2. **No Read-through:** Load the word from memory into cache and read.


**Write Policy**  

* **Write Hit:**

  1. **Write-through:** Write data to both cache and main memory immediately (word-by-word).
  2. **Write-back:** Write data to cache only; update memory later **only when the block is replaced** (block-by-block). Use a **dirty bit** to track changes.

* **Write Miss:**

  1. **Write-Allocate**
  2. **No-write-Allocate**
---

## 4. Cache Coherency

### 4.1 Cache Coherency with Multiple CPUs

Consider a multiple-CPU organization:

- Several CPUs share the same main memory.
- Each CPU has its own cache.

<div style="text-align:center">
  <img src="../images/lec7/mutliCPU.png" width="650"><br>
</div>


### 4.2 Cache Coherency Definition

**Cache coherency** means maintaining consistent data across all caches that contain copies of shared memory locations.

### 4.3 Cache Coherency Solutions

**1. Bus Watching with Write-Through**

- Each cache controller monitors the bus.
- If another master, such as another CPU, updates a memory location, the cache invalidates its corresponding cached copy.

**2. Hardware Transparency**

- Additional hardware ensures that when one CPU updates a word in its cache, the update is written to main memory and reflected in other caches.

**3. Non-Cacheable Memory**

- Only a portion of main memory is shared.
- That portion is marked as non-cacheable.

---

## 5. Multilevel Caches

### 5.1 Purpose

The main goal of multilevel caches is to **reduce cache miss penalty**.

Instead of relying on a single cache, the system uses multiple cache levels between the CPU and main memory.

### 5.2 Cache Levels

**L1 Cache (Primary Cache)**

- Attached directly to the CPU.
- Small but fast.
- Focuses on minimizing hit time.

**L2 Cache (Secondary Cache)**

- Services misses from the primary cache.
- Larger and slower than L1.
- Still faster than main memory.
- Focuses on reducing accesses to main memory.

**L3 Cache**

- Some high-end systems include an additional cache level.
- Provides another level between L2 and main memory.

**Main Memory**

- Services L2 cache misses.

<Insert multilevel cache hierarchy diagram here>

### 5.3 Multilevel Cache Example

**Given:**

- CPU base CPI = 1.
- Clock rate = 4 GHz.
- Miss rate per instruction = 2%.
- Main memory access time = 100 ns.

**Case 1: Primary Cache Only**

<div class="answer-area" style="--lines:8;"></div>

**Case 2: Add an L2 Cache**

Given:

- L2 access time = 5 ns.
- Global miss rate to main memory = 0.5%.


<div class="answer-area" style="--lines:8;"></div>

### 5.4 Multilevel Cache Considerations

**Primary Cache (L1)**

- Focuses on minimizing hit time.

**Secondary Cache (L2)**

- Focuses on achieving a low miss rate to avoid main memory access.
- Its hit time has less overall impact than L1 hit time.

**Results**

- L1 is usually smaller than a single-level cache.
- L1 block size is usually smaller than L2 block size.
- Higher cache levels reduce the number of accesses to slower memory levels.


---

## 6. Cache Addressing

<table class="tutorial-table">
<tr>
    <th></th>
    <th>Logical (Virtual) Cache</th>
    <th>Physical Cache</th>
</tr>
<tr>
    <th>Addressing</th>
    <td>Uses <b>virtual addresses</b></td>
    <td>Uses <b>physical addresses</b></td>
</tr>
<tr>
    <th>Access Path</th>
    <td>CPU accesses cache <b>before MMU translation</b></td>
    <td>CPU accesses cache <b>after address translation</b></td>
</tr>
<tr>
    <th>Speed</th>
    <td>Faster access</td>
    <td>Slightly slower (translation required)</td>
</tr>
<tr>
    <th>Context Switch</th>
    <td>Must flush cache on each context switch</td>
    <td>No flush needed</td>
</tr>
<tr>
    <th>Application Sharing</th>
    <td>Same virtual addresses can be used by different processes</td>
    <td>Physical addresses are unique across all memory</td>
</tr>
<tr>
    <th>Pros & Cons</th>
    <td style="text-align: left">
        + Faster access before MMU <br>
        - Requires flushing on context switch <br>
        - Can cause aliasing issues
    </td>
    <td style="text-align: left">
        + Safe, no flush needed <br>
        - Slightly slower due to translation
    </td>
</tr>
<tr>
<th>Schematic</th>
    <td><img src="../images/lec6/logicalCache.png" width="300"></td>
    <td><img src="../images/lec6/physicalCache.png" width="300"></td>
</tr>

</table>

---

## 7. Software Optimization via Blocking

### 7.1 Interactions with Software

Cache misses depend on memory access patterns.

Memory access patterns are influenced by:

- Algorithm behavior.
- Compiler optimization for memory access.

Therefore, software can improve cache utilization by accessing data in a way that takes advantage of locality.

### 7.2 Software Optimization via Blocking

**Goal:** Maximize accesses to data before it is replaced in the cache.

Blocking divides data into smaller blocks so that the program can perform several operations on the same data before moving to another block.

This improves data reuse and reduces unnecessary cache misses.
