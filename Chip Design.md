<img width="1132" height="1713" alt="image" src="https://github.com/user-attachments/assets/d2e68d91-6293-4041-a464-cdbb706aaf25" />
   
# S and M ports on the bus interconnect
 
- **S = Slave port:** requests come **in** from a master (CPU, GPU, DSP, I/O DMA).
- **M = Master port:** requests go **out** to a slave (memory controller, SRAM, APB bridge, control registers).
 
The names are from the interconnect's point of view. The number (0, 1, 2...) only tells the ports apart.
 
**Example:** CPU → **S0** (in) → interconnect → **M0** (out) → memory controller

 
# Why each SoC subsystem uses the protocols it does
 
This guide walks through every block in the SoC diagram and explains which protocol sits on each side of it, and why.
 
## The main idea
 
**A protocol is chosen for a link, not for a block.** A block that sits between two different worlds needs a different protocol on each side.
 
- **Upstream** means the side facing the CPU and the other masters, where requests come from.
- **Downstream** means the side facing memory, devices or the chip's pins, where requests go.
 
Four questions decide almost every choice:
 
1. **Is there a cache that others must snoop?** If yes, use ACE (or CHI in larger systems).
2. **Does the block need to see data that may be in the CPU's caches?** If yes, but nobody needs to snoop it, use ACE-Lite.
3. **Does it need high bandwidth, but no coherency?** Use AXI.
4. **Is it slow and simple, such as control registers?** Use APB.
 
Once a link leaves the chip, AMBA no longer applies. AMBA is designed for on-chip wiring, so off-chip links use standards such as DDR, PCIe, USB, SPI or I2C.
 
## Summary
 
| Subsystem | Upstream side | Downstream side |
|---|---|---|
| CPU cores | None (requests start here) | ACE |
| GPU / NPU | AXI or APB, for control registers | ACE-Lite, for data |
| DSP / ISP | AXI or APB, for control registers | ACE-Lite, for data |
| Bus interconnect | ACE, ACE-Lite | AXI |
| Memory controller | AXI | DFI to the PHY, then DDR / LPDDR |
| On-chip SRAM / ROM | AXI | Simple SRAM signals |
| AXI-to-APB bridge | AXI | APB |
| Peripherals | APB | UART, SPI, I2C |
| I/O interface | AXI for control, ACE-Lite for DMA | PCIe, USB |
| Clock, reset and power | APB, for control registers | Clock, reset and low-power handshake signals |
 
## CPU cores
 
**Protocol: ACE towards the interconnect.**
 
The CPU is where most requests begin, so it has no upstream bus in this diagram. Inside it, the core, L1 and L2 talk through private internal signals rather than an AMBA bus, because an L1 access must finish in a few cycles and a general-purpose protocol would add delay.
 
The CPU needs ACE because it has caches that can hold the newest copy of a piece of data. If the CPU changes a value from 5 to 10, the 10 may exist only in its cache while DRAM still holds 5. When another master reads that address, the interconnect must be able to ask the CPU for the latest copy. Plain AXI cannot do this, because it has no channel for sending a question into a master.
 
ACE adds three channels for that purpose:
 
- **AC** carries the snoop address into the CPU.
- **CR** carries the CPU's response.
- **CD** carries the data, if the CPU has the latest copy.
 
Normal reads and writes still use the AXI channels (AR, R, AW, W, B) that are part of ACE. This is why the CPU's arrow points both ways: it sends requests and also receives snoops.
 
## GPU / NPU
 
**Protocols: ACE-Lite for data, and AXI or APB for control.**
 
The GPU has two separate relationships with the system. As a **master**, it reads and writes large amounts of data, such as textures, frame buffers and neural network weights. As a **slave**, it is programmed by the CPU, which writes to its control registers to say what to do and when to start.
 
For data, it uses ACE-Lite. The CPU often prepares data that the GPU then reads, and that data may still be in the CPU's caches. ACE-Lite lets the GPU mark its request as shareable, so the interconnect checks the CPU's caches first. Without this, software would have to clean the CPU caches before starting each GPU job.
 
It does not use full ACE here because the diagram assumes that nobody needs to snoop the GPU's own caches. Leaving out the AC, CR and CD channels saves area, power and verification effort. If the GPU had caches that hardware had to keep coherent, it would need full ACE or CHI.
 
For control, a simple register interface is enough, because the CPU writes only a few small values per job. This path is not drawn in the diagram, to keep it readable.
 
## DSP / ISP
 
**Protocols: ACE-Lite for data, and AXI or APB for control.**
 
The DSP processes signals such as audio, and the ISP processes camera images. Like the GPU, each is a master for its data and a slave for its configuration.
 
ACE-Lite is useful when these blocks share buffers with the CPU. For example, the ISP writes a finished image to memory and the CPU then reads it. If the CPU holds an old copy of that buffer in its cache, a coherent write from the ISP causes that stale copy to be invalidated, so the CPU reads the new image.
 
This is the block where the choice is most open. An ISP often streams data straight to DRAM and rarely shares it with the CPU in small pieces. In that case plain AXI is a reasonable choice, with software doing the cache maintenance once per frame. ACE-Lite makes the software simpler; AXI makes the hardware simpler.
 
## Bus interconnect
 
**Protocols: ACE and ACE-Lite upstream, AXI downstream.**
 
The interconnect is the clearest example of a block with different protocols on each side, because joining different kinds of blocks is its whole job. It is not "an AXI block" or "an ACE block". It is hardware with many ports, and each port matches what is connected to it.
 
Its **upstream ports** face the masters. These need coherency support, because this is where caches exist and where shared data is requested. The CPU gets an ACE port, and the GPU, DSP and I/O DMA get ACE-Lite ports.
 
Its **downstream ports** face memory and devices. These use AXI, because there is no cache to snoop on that side. By the time a request leaves a downstream port, the coherency question has already been answered: the interconnect has snooped the CPU, and is going to memory because it still needs to.
 
The interconnect does three jobs:
 
- **Routing:** it decodes the address to choose the destination.
- **Arbitration:** it decides who goes first when several masters want the same slave.
- **Coherency:** it sends snoops, collects the responses and returns the latest data.
 
ACE wires alone do not create coherency. This logic inside the interconnect does.
 
## Memory controller
 
**Protocols: AXI upstream, DFI and then DDR / LPDDR downstream.**
 
The memory controller is a translator between two very different languages. On the chip, a master simply says "read 64 bytes from this address". A DRAM chip does not understand that. It has banks, rows and columns, and it needs a sequence of commands with strict timing.
 
**Upstream, it uses AXI** for these reasons:
 
- **Bursts** fetch a whole cache line with one address.
- **Outstanding transactions** let new requests arrive while DRAM is still working on old ones.
- **Transaction IDs** let the controller complete unrelated requests out of order, so it can serve rows that are already open first.
 
It does not need ACE, because it has no cache that other masters must snoop.
 
**Downstream, it uses DFI** to connect to the DDR PHY. DFI is a standard interface that lets a controller from one supplier work with a PHY from another. The PHY then drives the actual **DDR or LPDDR** signals to the external chip. AXI cannot be used here, because it needs hundreds of wires and has no idea of rows, refresh or the precise signal timing of an off-chip link.
 
## On-chip SRAM and ROM
 
**Protocols: AXI upstream, simple SRAM signals downstream.**
 
On-chip SRAM is small, fast memory for data that must be reached quickly. ROM usually holds the first code the CPU runs after reset.
 
**Upstream, it uses AXI** so that any master can reach it through the interconnect with the same kind of request it uses for DRAM. No coherency support is needed on this port, because the SRAM is a destination and does not hold cached copies of another memory.
 
**Downstream, the memory array needs only basic signals:** an address, a chip enable, a write enable, write data and read data. A small SRAM controller sits between the two and turns AXI bursts into individual array accesses. There is no row activation or refresh, so it is far simpler than a DRAM controller.
 
The original diagram labels this block "Cache, ROM". L1 and L2 belong inside the CPU cluster, not here. If this block does include a cache, it would be a system-level cache on the memory side.
 
## AXI-to-APB bridge
 
**Protocols: AXI upstream, APB downstream.**
 
This block exists only because its two sides use different protocols. The interconnect speaks AXI, and slow peripherals speak APB, so something has to convert between them.
 
**Upstream, it is an AXI slave.** It accepts a request like any other destination.
 
**Downstream, it is the APB master.** It turns each request into a simple two-phase APB transfer: a setup phase, then an access phase. It also uses the upper address bits to select the right peripheral.
 
The benefit is cost. Without the bridge, every UART, SPI and I2C block would need a full five-channel AXI interface. With it, that complexity is paid for once and shared by all of them. It also isolates the slow devices, so their timing and power do not burden the fast bus.
 
## Peripherals: UART, SPI and I2C
 
**Protocols: APB upstream, serial protocols downstream.**
 
**Upstream, they use APB** because the CPU only reads and writes a few registers, such as "set the baud rate" or "send this byte". APB has no bursts and no overlapping transfers, and that is an advantage here: it needs few gates and little power. A UART at 115,200 baud moves about 11.5 kilobytes per second, so a high-performance bus would be wasted on it.
 
**Downstream, they use serial protocols** because these signals leave the chip, where every pin costs money and board space:
 
- **UART** uses two data wires and no shared clock. It is common for debug consoles.
- **SPI** typically uses four wires and is faster. It is common for flash chips, displays and sensors.
- **I2C** uses two wires and can address many devices on the same pair. It is common for sensors and power chips.
 
So a UART block is really a converter: it takes a parallel byte from APB and sends it out one bit at a time.
 
## I/O interface: PCIe and USB
 
**Protocols: AXI and ACE-Lite on the chip side, PCIe and USB on the outside.**
 
This block has **two** connections to the interconnect, because it plays two roles.
 
**As a slave, it uses AXI.** The CPU writes to its registers to configure it. With PCIe, the CPU can also use this path to reach the memory and registers of the attached device.
 
**As a master, it uses ACE-Lite.** An attached device such as an SSD or network card moves data directly to and from DRAM without the CPU copying it. This is called DMA. The buffers may also be in the CPU's caches, so ACE-Lite keeps them coherent in hardware. Full ACE is not needed, because the block has no cache that others must snoop.
 
**On the outside, it uses PCIe or USB.** These are high-speed serial links designed for connectors, cables and board traces. They use differential pairs, clock recovery, scrambling or line coding, and error detection with retry. On-chip AXI has none of these, because on-chip wires are short and reliable.
 
## Clock, reset and power management
 
**Protocols: APB for control, dedicated signals for everything else.**
 
This block supports the whole chip rather than carrying data. The PLL multiplies the slow, stable clock from the crystal oscillator into the fast clocks that the subsystems need. The PMU controls which blocks are powered and at what voltage.
 
**For control, it typically uses APB**, because software only writes occasional settings, such as "change the CPU frequency" or "turn off the GPU".
 
**For its outputs, it uses dedicated signals.** Clocks and resets are plain wires, distributed with great care so that they arrive on time. To switch a block off safely, Arm systems can use the AMBA low-power interfaces, **Q-Channel** and **P-Channel**. These are small handshakes that ask a block whether it is idle before its clock or power is removed. Turning it off in the middle of a transaction could lock up the bus.
 
## External DRAM
 
**Protocol: DDR or LPDDR.**
 
DRAM is made with a different manufacturing process from the SoC and is a separate chip, so the link must cross package pins and either board traces or a short stacked connection. DDR standards are defined by JEDEC, which means that memory from different suppliers can work with the same controller. Data moves on both edges of a strobe signal, which doubles the data rate for a given clock frequency. LPDDR is the low-power version used in phones and other battery-powered devices.
 
## Off-chip devices: sensors, displays and hosts
 
**Protocol: whatever the external device supports.**
 
Here the SoC does not get a free choice, because it must match the device. A temperature sensor may support only I2C, a small display may use SPI, and a laptop connects over USB. This is the main reason an SoC includes so many different interfaces.
 
## Tracing one request through the protocols
 
A CPU read that misses in every cache shows how the protocols join up:
 
1. The core checks L1 and L2 using **internal signals**, and misses.
2. The CPU sends the request to the interconnect over **ACE**.
3. The interconnect finds no newer copy, so it sends an **AXI** read to the memory controller.
4. The controller turns this into DRAM commands and passes them to the PHY over **DFI**.
5. The PHY drives them to the DRAM chip over **DDR**.
6. The data returns along the same path in reverse.
 
It is one request, but four standard protocols, each suited to its own part of the journey.
 
## Interview questions on this topic
 
**Why not use one protocol everywhere?**
Because the needs are too different. ACE on a UART would waste area and power, and APB on DRAM would be far too slow.
 
**Why does one block have two protocols?**
Either it is a translator between two worlds, like the memory controller, or it plays two roles, like PCIe, which is a slave for configuration and a master for DMA.
 
**Why does coherency stop at the interconnect?**
Because all the caches that need snooping are on the upstream side. Memory is the final destination and has nothing to be snooped.
 
**When would you replace ACE with CHI?**
When there are many CPU clusters. CHI is packet-based and suits mesh networks, so it scales better than ACE.
 
## One-paragraph answer to remember
 
"Each link uses the simplest protocol that meets its needs. The CPU uses ACE because its caches must be snooped. The GPU, DSP and I/O DMA use ACE-Lite because they need to see the CPU's latest data but are not snooped themselves. Memory and SRAM use AXI because they need bandwidth but have no caches to snoop. Slow peripherals use APB because it is small and low power. Blocks at the edge of the chip have a second protocol on the other side, such as DDR, PCIe or I2C, because on-chip buses are not designed to leave the chip."
 
