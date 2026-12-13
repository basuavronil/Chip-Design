
<img width="1024" height="768" alt="WhatsApp Image 2026-12-12 at 11 20 43" src="https://github.com/user-attachments/assets/31ccb402-56b1-4721-a7f7-c3fec11ccf24" />   
      
# CPU Internal Architecture: Detailed Explanation

This guide explains each block in the CPU architecture diagram, excluding AXI and the peripherals.

---

## Table of Contents

1. [CPU (Central Processing Unit)](#1-cpu-central-processing-unit)
2. [CU (Control Unit)](#2-cu-control-unit)
3. [ALU (Arithmetic Logic Unit)](#3-alu-arithmetic-logic-unit)
4. [Internal Bus (Control, Data, Address)](#4-internal-bus-control-data-address)
5. [Registers](#5-registers)
6. [L1 / L2 Cache](#6-l1--l2-cache)
7. [How It All Works Together](#7-how-it-all-works-together)
8. [What the Diagram Simplifies or Leaves Out](#8-what-the-diagram-simplifies-or-leaves-out)

---

## 1. CPU (Central Processing Unit)

The CPU is the part of the computer that runs programs. A program is a list of instructions stored in memory, such as *"add these two numbers"*, *"load this value"* or *"jump to that address"*. The CPU repeats one loop billions of times per second:

```
Fetch → Decode → Execute → (Memory Access) → Write Back
```

Every block inside the CPU box exists to support this loop.

---

## 2. CU (Control Unit)

The CU does not compute anything itself. It decides what everyone else does and when.

### 2.1 Decodes Instructions

An instruction arrives as a binary pattern, e.g. `0x00A50533` (RISC-V `add x10, x10, x10`). The CU splits it into fields:

| Field | Purpose |
|---|---|
| **Opcode** | Which operation (add, load, branch, ...) |
| **Source operands** | Which registers/values to read |
| **Destination** | Where to put the result |
| **Immediate** | A constant value encoded inside the instruction |

### 2.2 Directs Data Flow

After decoding, the CU sends **control signals**, for example:

- Enable register R1 to put its value on the bus
- Tell the ALU to perform ADD (not SUB)
- Tell register R3 to capture the result
- Tell memory to read or write

Each of these is a wire carrying a *"do this now"* signal. A real CPU has hundreds of them.

### 2.3 Generates Timing Signals

Everything is synchronized to a **clock**, a square wave at e.g. 3 GHz. The CU:

- Sequences operations so each step happens on the correct clock edge
- Handles **stalls**, e.g. *"wait, the data isn't back from memory yet"*

### 2.4 Two Ways to Build a CU

| Type | How it works | Pros / Cons | Used in |
|---|---|---|---|
| **Hardwired** | Fixed logic gates / finite-state machine | Fast, less flexible | RISC (ARM, RISC-V) |
| **Microprogrammed** | Each instruction triggers a micro-program stored in an internal ROM | Flexible, slower | Historically x86 (complex instructions) |

### 2.5 The CU ↔ ALU Connection

- **CU → ALU:** which operation to perform (ADD, SUB, AND, ...)
- **ALU → CU:** **status flags** (Zero, Negative, Carry, Overflow), which the CU uses for branch decisions, e.g. *"if the result was zero, jump"*

---

## 3. ALU (Arithmetic Logic Unit)

The ALU is **combinational logic**: inputs go in and the result comes out in the same cycle. It has no memory of its own.

### 3.1 Arithmetic Operations (+, −, ×, ÷)

- **Addition:** built from full adders (ripple-carry, or carry-lookahead for speed)
- **Subtraction:** `A + (two's complement of B)`, which reuses the same adder
- **Multiply / Divide:** often separate, slower units that take several cycles (divide is especially slow)

### 3.2 Logic Operations (AND, OR, NOT, XOR)

These are bitwise operations:

```
  1100
AND 1010
--------
  1000
```

They are used for masking bits, setting/clearing flags, and similar tasks.

### 3.3 Comparison

A comparison is a **subtraction where the result is discarded** and only the **flags** are kept:

| Flag | Meaning | Typical use |
|---|---|---|
| **Z (Zero)** | Result was 0 | A == B |
| **N (Negative)** | Result's top bit is 1 | A < B (signed) |
| **C (Carry)** | Carry out of top bit | Unsigned overflow / A < B (unsigned) |
| **V (Overflow)** | Signed overflow | Result doesn't fit in the register |

### 3.4 Shifts and Rotates

`<<`, `>>` and rotate operations are usually handled in the ALU or in a **barrel shifter** next to it.

### 3.5 ALU Interface

```
         Operand A    Operand B
             │            │
             ▼            ▼
        ┌────────────────────┐
 Op ───►│        ALU         │───► Flags (Z, N, C, V)
Select  └────────────────────┘
                  │
                  ▼
               Result
```

> **Note:** Modern CPUs have **several ALUs**, plus separate **FPUs** (floating-point units) and **SIMD/vector units** (SSE/AVX, NEON). The diagram shows the simplified single-ALU model.

---

## 4. Internal Bus (Control, Data, Address)

A **bus** is a shared set of wires that the blocks use to talk to each other. It has three logical parts.

### 4.1 Data Bus

- Carries the **actual values**: operands, results, instructions
- **Bidirectional**: a register can write onto it or read from it
- Its width (32-bit, 64-bit) is a big part of what "a 64-bit CPU" means

### 4.2 Address Bus

- Carries **"which location"**: a memory address or register number
- **One-directional** (CPU → memory)
- Its width sets how much memory can be addressed:
  - 32-bit address → 2³² = **4 GB**
  - 48-bit address (typical x86-64 in practice) → 2⁴⁸ = **256 TB**

### 4.3 Control Bus

Carries the CU's commands and status lines:

- Read / Write
- Clock
- Interrupt request
- Bus grant / bus request
- Ready / Wait
- Reset

### 4.4 Why "Internal"?

| Internal Bus | System Bus (AXI) |
|---|---|
| Lives **inside** the CPU | Connects the CPU to the **outside world** |
| Connects CU, ALU, registers, cache | Connects to DRAM, DMA, peripherals |
| Very fast, very wide | Slower, standardized protocol |

> **Note:** In real modern CPUs, the "internal bus" is a set of **dedicated point-to-point paths** (register file read ports, bypass/forwarding networks) rather than one literal shared bus. The shared bus is the textbook model.

---

## 5. Registers

Registers are tiny storage cells, each holding one word (e.g. 64 bits), built from **flip-flops** inside the CPU.

- **Fastest** storage in the system (accessed in under 1 cycle)
- **Very few** of them (roughly 16–32 general-purpose registers)

### 5.1 PC (Program Counter)

> Holds the **address of the next instruction** to fetch.

- After each fetch it is normally incremented by the instruction size (e.g. **+4 bytes** on 32-bit RISC)
- **Branches and jumps** overwrite the PC with a new address. This is how `if`, loops and function calls work at the hardware level
- On a **function call**, the old PC is saved (to a link register or the stack) so the CPU can return later
- On **reset**, the PC is loaded with a fixed **reset vector** address, where boot code starts
- Also called the **Instruction Pointer (IP / RIP)** on x86

### 5.2 IR (Instruction Register)

> Holds the **instruction currently being decoded/executed**.

Flow:

```
PC ──► address to memory ──► instruction returns ──► IR ──► CU decodes it
```

The IR keeps the instruction **stable** while the CU works on it, even after the PC has moved on to the next address.

### 5.3 MAR (Memory Address Register)

> Holds the **address of the memory location** the CPU wants to access.

- Every memory read or write starts by placing the address in the MAR
- The MAR **drives the address bus**

Examples:

| Situation | What goes into MAR |
|---|---|
| Instruction fetch | Value of **PC** |
| Load `LDR R1, [R2]` | Value in **R2** |
| Store `STR R1, [R2]` | Value in **R2** |

### 5.4 MDR (Memory Data Register)

> Holds the **data being transferred to or from memory**.
> Also called **MBR (Memory Buffer Register)**.

**Read:**
```
Memory ──► MDR ──► IR   (if it's an instruction)
                └──► GPR (if it's data)
```

**Write:**
```
GPR ──► MDR ──► Memory
```

**MAR and MDR together** form the CPU's interface to memory:

| Register | Holds |
|---|---|
| **MAR** | *Where* (the address) |
| **MDR** | *What* (the data) |

They act as a **buffer** between the fast CPU core and slow memory. This is why, in the diagram, the Registers block connects to the System Bus: MAR and MDR are the registers that face memory.

### 5.5 Accumulator / General Purpose Registers (GPRs)

**Accumulator (ACC)**
- Used in older CPUs (8085, 6502)
- One main register where all ALU results "accumulate"
- Example: `ADD B` means `ACC = ACC + B`

**General Purpose Registers (GPRs)**
- Modern CPUs have many interchangeable registers:

| Architecture | GPRs |
|---|---|
| x86-64 | RAX, RBX, RCX, RDX, ... R15 (16 total) |
| ARM64 | X0 – X30 (31 total) |
| RISC-V | x0 – x31 (32 total; x0 is always zero) |

- They hold variables, intermediate results, function arguments, return values and pointers
- Any of them can be an ALU input or output
- The compiler decides which variable lives in which register (**register allocation**). This matters a lot for speed, because a register is around **100× faster** than DRAM

### 5.6 Other Registers Real CPUs Have (Not Shown in the Diagram)

| Register | Purpose |
|---|---|
| **Status / Flags register** (PSW, CPSR, RFLAGS) | Stores the Z/N/C/V flags from the ALU |
| **SP (Stack Pointer)** | Points to the top of the stack |
| **Link Register / Frame Pointer** | Used for function calls and returns |
| **Control / System registers** | Interrupt enable, privilege mode, page-table base, etc. |

---

## 6. L1 / L2 Cache

> *High-speed temporary SRAM storage for fast data access*

### 6.1 Why Cache Exists

- The CPU runs at **~3–5 GHz**
- DRAM takes **~60–100 ns** to respond, which is **200–400 clock cycles** of waiting
- **Cache** is a small, fast memory close to the core that keeps **copies of recently used data**, so most accesses never have to go to DRAM

### 6.2 Why SRAM?

| | **SRAM** (Static RAM) | **DRAM** (Dynamic RAM) |
|---|---|---|
| Cell | ~6 transistors per bit | 1 transistor + 1 capacitor per bit |
| Speed | Very fast | Slow |
| Refresh needed | No | Yes (periodically) |
| Density / Cost | Large, expensive per bit | Dense, cheap per bit |
| Used for | **Cache** | **Main memory** |

### 6.3 The Memory Hierarchy

| Level | Typical Size | Latency | Notes |
|---|---|---|---|
| Registers | ~1 KB total | < 1 cycle | Inside the core |
| **L1** | 32–64 KB per core | ~4 cycles | Usually split into **L1-I** (instructions) and **L1-D** (data) |
| **L2** | 256 KB – 2 MB per core | ~12–15 cycles | Unified (instructions + data) |
| L3 *(not shown)* | 8–64+ MB shared | ~40 cycles | Shared by all cores |
| DRAM | GBs | ~200–400 cycles | Main memory |

```
Faster, smaller, more expensive
        ▲
        │   Registers
        │   L1 Cache
        │   L2 Cache
        │   L3 Cache
        │   DRAM
        │   SSD / Disk
        ▼
Slower, larger, cheaper
```

### 6.4 Key Cache Concepts

**Cache Line**
- Data moves in blocks, typically **64 bytes**, not single bytes
- Reading one byte brings its 63 neighbours along too

**Locality** (why caches work at all)
- **Temporal locality:** data used now will likely be used again soon (e.g. loop variables)
- **Spatial locality:** data near what you used will likely be used soon (e.g. array elements)

**Hit / Miss**
- **Hit:** the data is in cache and arrives fast
- **Miss:** the CPU must fetch from the next level, which is slow

**Address Breakdown: Tag | Index | Offset**

```
┌───────────┬───────────┬──────────┐
│    Tag    │   Index   │  Offset  │
└───────────┴───────────┴──────────┘
  Is it the    Which set   Which byte
  right line?  to look in  in the line
```

**Associativity**
- **Direct-mapped:** each address can go in exactly 1 place
- **N-way set associative:** each address can go in N places within a set
- **Fully associative:** any address can go anywhere

**Replacement Policy**
- Decides which line to evict when the cache is full
- Usually **LRU (Least Recently Used)** or an approximation of it

**Write Policies**

| Policy | Behaviour |
|---|---|
| **Write-through** | Writes go to the cache **and** the next level immediately |
| **Write-back** | Writes stay in cache (line marked **dirty**) and go out only on eviction. Most common |

**Cache Coherence** (multi-core)
- If Core 0 modifies a value that Core 1 also has cached, a protocol such as **MESI** (Modified, Exclusive, Shared, Invalid) keeps the copies consistent

### 6.5 The Arrows in the Diagram

| Connection | Meaning |
|---|---|
| **Internal Bus / ALU ↔ Cache** | The core reads and writes data **through the cache**, not directly to DRAM |
| **Cache ↔ AXI Interconnect** | On a **miss** or when **evicting a dirty line**, the cache uses the system bus to reach DRAM (the cache acts as the AXI master) |

---

## 7. How It All Works Together

### Example: Executing `ADD R3, R1, R2` (R3 = R1 + R2) stored at address `0x1000`

#### Step 1: Fetch
1. PC (`0x1000`) → **MAR**
2. CU asserts **Read** on the control bus
3. Cache is checked:
   - **Hit** → instruction returns immediately
   - **Miss** → cache fetches the line from DRAM via AXI
4. Instruction → **MDR** → **IR**
5. PC = PC + 4 → `0x1004`

#### Step 2: Decode
- **CU** reads the IR:
  - Opcode = `ADD`
  - Sources = `R1`, `R2`
  - Destination = `R3`

#### Step 3: Execute
1. CU enables **R1** and **R2** onto the internal data bus → ALU inputs A and B
2. CU sends the **ADD** select signal
3. **ALU** computes the sum and updates the flags

#### Step 4: Memory Access
- Not needed for `ADD`
- A `LOAD` / `STORE` would use **MAR / MDR** and the **cache** here

#### Step 5: Write Back
- ALU result → **R3**

The loop then repeats with PC = `0x1004`.

### Summary Flow

```
 ┌──────┐   ┌─────┐   ┌───────┐   ┌─────┐   ┌──────┐
 │  PC  │──►│ MAR │──►│ Cache │──►│ MDR │──►│  IR  │
 └──────┘   └─────┘   └───────┘   └─────┘   └──┬───┘
                                               │
                                               ▼
                                           ┌──────┐
                                           │  CU  │ (decode)
                                           └──┬───┘
                                              │ control signals
                                              ▼
              ┌──────┐   ┌──────┐         ┌──────┐
              │  R1  │──►│      │         │      │
              └──────┘   │ ALU  │────────►│  R3  │
              ┌──────┐   │      │         │      │
              │  R2  │──►│      │         └──────┘
              └──────┘   └──────┘
```

### Pipelining (Real CPUs)

In real CPUs these stages **overlap**, like an assembly line:

```
Cycle:     1     2     3     4     5     6     7
Instr 1:   IF    ID    EX    MEM   WB
Instr 2:         IF    ID    EX    MEM   WB
Instr 3:               IF    ID    EX    MEM   WB
```

High-end CPUs are also:
- **Superscalar:** issue several instructions per cycle
- **Out-of-order:** execute instructions as soon as their inputs are ready, not strictly in program order

---

## 8. What the Diagram Simplifies or Leaves Out

| Missing Block | Purpose |
|---|---|
| **Pipeline registers** (IF/ID, ID/EX, EX/MEM, MEM/WB) | Hold intermediate results between pipeline stages |
| **MMU + TLB** | Translate **virtual addresses** (what programs see) to **physical addresses**; sits between the core and the cache/bus |
| **Branch Predictor** | Guesses which way branches will go so the pipeline doesn't stall |
| **Flags / Status Register** | Stores ALU condition flags |
| **Stack Pointer** | Manages the call stack |
| **FPU / Vector (SIMD) Units** | Floating-point and parallel data operations |
| **Interrupt Controller Interface** | Lets external devices interrupt the CPU |
| **L3 Cache** | Large shared cache across cores |

> **Note on MAR/MDR:** These are mostly a **teaching abstraction**. In modern cores, the **Load/Store Unit (LSU)** together with the **L1 Data Cache** plays this role.

---

## Quick Reference Summary

| Block | One-Line Role |
|---|---|
| **CU** | Decodes instructions and drives control and timing signals |
| **ALU** | Performs arithmetic, logic and comparison operations; produces flags |
| **Internal Bus** | Carries data, addresses and control signals between CPU blocks |
| **PC** | Address of the next instruction |
| **IR** | The instruction currently being executed |
| **MAR** | Address of the memory location being accessed |
| **MDR** | Data being read from or written to memory |
| **ACC / GPRs** | Fast temporary storage for operands and results |
| **L1 / L2 Cache** | Fast SRAM copies of recently used memory, hiding DRAM latency |

   
   
