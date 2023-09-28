<html>
    <body>
        <h1>SYS-140 System Fundamentals</h1>
        <p><b>Data Types and Representation</b></p>
        <p><b>Binary to Decimal</b></p>
        <ul>
            <li>Binary is the computing language for computers/machines and can be used in a numerical format as 2^n starting at 0 and going 
            in sequential order from right to left, like a manga.</li>
        </ul>
        <p><b>Videos(Reading)</b></p>
        <ul>
            <li>Base 10 is a decimal radix using digits from 0-9.</li>
            <li>Base 2 is binary radix using digits from 0-1.</li>
            <li>Base 8 is an octal radix using digits from 0-7.</li>
            <li>Base 16 is a hexadecimal radix using digits from 0-9 and characters A, B, C, D, E, F.</li>
            <li>Java and C use either 0x or 0X, caps don't matter and if something is lowercase, it's the same as the uppercase version of 
            it.</li>
            <li>Most computers have switched over from a 32-bit to a 64-bit pattern.</li>
            <li>The rightmost bit is the least significant bit and the leftmost bit is the most significant bit.</li>
            <li>Computer programs use both negative and positive numbers.</li>
            <li>The most significant bit has a negative weight meaning if there is a 1 in the most significant bit, known as the sign bit, 
            the value is going to be negative.</li>
            <li>So, when the sign bit is 1, the value will be negative; when it's 0, the value will be positive.</li>
        </ul>
        <p><b>Processors</b></p>
        <ul>
            <li>Processor is also called Central Processing Unit(CPU) or Microprocessor.</li>
            <li>Processor speed measured in Gigahertz.</li>
            <li>Cache: A cache is a high-speed memory storage inside the processor that temporarily holds calculations, data, or 
            instructions</li>
            <li>Clocking: The speed of the processor is measured in Gigahertz.</li>
            <li>ALU: Preforms all Arithmetic and Logical Operations</li>
            <li>Busses: The term busses is used to describe the electronic line that runs throughout the CPU and outside of it. For the 
            buses inside the CPU, they are called internal data buses. When the CPU is trying to communicate with devices in the real world, 
            it uses the external data bus.</li>
            <li>Pipelines: The act of storing and prioritizing computer instructions and performing an instruction in multiple steps.</li>
            <li>Graphics Processing Unit (GPU): a processor designed to increase the speed of graphics rendering.<l/i>
            <li>Processor Cooling: reduces the heat build-up in the CPU and/or cools the CPU to a lower temperature.</li>
            <li>Chipsets: Allows certain features on the computer. It controls Motherboard memory, type of RAM, and motherboard 
            compatibility.</li>
        </ul>
        <p><b>Data Types and Representation</b></p>
        <ul>
            <li>ASCII: requires seven bits for each character.</li>
            <li>EBCDIC: 8-bit coding system that has 4 zone bits. EBCDIC stands for Extended Binary Coded Decimal Interchange Code.</li>
            <li>Data isn't deleted, just overwritten. When you hit delete, it's just removed from the storage system. If you want to get it back, you have to stop the disk and search for it.</li>
        </ul>
        <p><b>CPU Processors</b></p>
        <ul>
            <li>The clock sends out pulses to tell each program how fast it can run</li>
            <li>Limit the pulses to prevent overheating.</li>
            <li>More frequency means faster transferring,</li>
            <li>The limit is heat for the clock.</li>
            <li>CPU cooling is the hardest part.</li>
            <li>
<img width="185" alt="Screenshot 2023-09-11 at 1 10 55 PM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/348bea4b-c5a5-48a0-bdab-90253969488e">
            </li>
            <li>There are 5 steps to the clock cycle: Instruction Fetch, Instruction Decode, Opened Fetch, Execute, and Store.</li>
            <li>
<img width="618" alt="Screenshot 2023-09-11 at 1 16 41 PM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/d6b216bb-5244-46be-8f51-ccff4ef8bc49">
            </li>
            <li>As you go up, the faster it gets. The computer is guessing what information is going to be used and moves information throughout L1, L2, and L3.</li>
            <li>Registers are high-speed storage space within the processor. It can temporarily hold data as instructions are decoded and executed.</li>
            <li>Operations are done at separate times. It runs so quickly that we believe that it is all happening at the same time, but in reality, it's spending very minimal milliseconds on each process.</li>
            <li>Flags help us to understand the situation and track.</li>
            <li></li>
        </ul>
        <p><b>Memory</b></p>
        <ul>
            <li>There are two main types of memory, random-Access Memory(RAM) and Read-Only Memory(ROM).</li>
            <li>Ram is found on adapters, it can be changed, it's volatile( data leaves when there is no power), holds running applications, it's found on the motherboard, and stores part of the running OS.</li>
            <li>ROM is also found on adapters, but it can't be changed and it retains data even when there is no power.</li>
            <li>There are two major types of RAM, Dynamic RAM(DRAM) and Static RAM(SRAM).</li>
            <li>DRAM is cheaper than SRAM, but it's slower. DRAM has a refresh, the refresh is one of the reasons why DRAM is slower. Dram also leaks out information over time  and the information, 1's and 0's, are overwritten periodically to the memory chip by the refresh process.</li>
            <li> Most memory on the motherboard is DRAM, but a tiny amount of SRAM can be located in the processor, outside, in the process or house, and sometimes on the motherboard.</li>
            <li>SRAM is also known as cache memory.</li>
            <li>Memory physical packaging has evolved from a Dual In-line Package(DIP) and was used for DRAM on the oldest motherboards. Single In-line Memory Module(SIMM) is what came next. Next came the Dual In-line Memory Module(DIMM) which is what is still used today. It has 168, 184, 240, or 288 pins.</li>
            <li>
<img width="585" alt="Screenshot 2023-09-13 at 10 49 52 AM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/b3b72bc8-c228-4264-90e7-76dad83ff13d">
            </li>
            <li>The chipset determines if a motherboard supports faster memory chips.</li>
            <li>DDR#-n: n/2 = front side bus</li>
            <li>PC#-n: n = theoretical bandwidth of the memory chip in MB/s.</li>
            <li>
<img width="690" alt="Screenshot 2023-09-13 at 11 15 39 AM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/ceb05e09-ba71-43f6-b1b8-95828ee630db">
            </li>
            <li>Virtual Memory: method of using a hard drive space as if it were RAM. allows for larger applications to run and run multiple applications simultaneously.</li>
            <li>Swap File: block of hard drive space that is used like RAM by applications</li>
            <li>Pages: memory spaces divided into 4KB blocks of memory</li>
            <li>Task manager is used to monitor memory usage. Task Manager has graphs that visually demonstrate the CPU and memory usage.</li>
            <li>In use: Amount of memory currently being used</li>
            <li>Modified: Memory that holds data that must be written to the drive before the memory location can be used by something else.</li>
            <li>Standby: Amount of memory that is cached and currently is not being used.</li>
            <li>Free: Available memory to be used.</li>
            <li>Flash Memory: type of nonvolatile, solid-state memory that continues to hold data even when the computer is turned off.</li>
        </ul>
        <p><b>Storage</b></p>
        <ul>
            <li>Hard drives store more data than flash drives and move data quicker than tape drives.</li>
            <li>Hard drives can be placed in external enclosures and connected using a variety of ports.</li>
            <li>Old SSDs use DRAM and newer SSDs use nonvolatile flash memory.</li>
            <li>Write Amplification: the minimum amount of memory storage space affected by a write request.</li>
            <li>Wear leveling: a technique used to erase and write data using all of the memory blocks instead of the same memory block repeatedly.</li>
            <li>NAND Flask Memory: retains data even when the device is powered off</li>
            <li>SLCs store 1 bit in every block and are superior to MLCs, but more expensive. MLCs store more than 1 bit per block and are slower than SLCs.</li>
            <li>Two major hard drive interfaces: integrated drive electronics(IDE) or enhanced IDE(EIDE) and Small computer system interface(SCSI).</li>
            <li>Parallel ATA(or IDE)(PATA) can only support two devices. Serial ATA(SATA): point-to-point bus that only supports a single connection back to a controller.</li>
            <li>Cluster: the smallest amount of space reserved for one file and is made up of a specific number of sectors.</li>
            <li>Cylinder: On a stack of hard drive platters, the same numeric concentric tracks of all platters.</li>
            <li>Sector: the smallest amount of storage space on a disk or platter, holding 512 bytes of data.</li>
            <li>Drive Array: the use of two or more hard drives configured for speed, redundancy, or both.</li>
        </ul>
        <p><b>Secondary Storage</b></p>
        <ul>
            <li>Hard drive Interface: IDE(basically gone), SATA(Popular), M2(New) (SCSI(Servers)</li>
            <li>Hard drive Internals: Lots of internal parts, Magnetic head reads disk, Each part in the ring it a tract and every section within it is a sector. Problem is that it requires time because the disk is moving and the head is moving.</li>
            <li>Limitations: Speed and space is limited. Solution is to use more disks.</li>
        </ul>
    </body>
</html>