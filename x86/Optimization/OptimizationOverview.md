# Assembly Optimization Overview

**NOTE**: *All code examples use NASM assembly syntax, 64-bit (Linux).*

Written by Braeden H. 2026 (For personal reference)

*A brief overview of basic general x86 optimization topics.*

## General Concepts

A collection of concepts and information to help conceptualize the magical world of x86 CPU-level optimizations.

1. **Dependencies**

    Dependencies aren't something you think about often when talking about bare-metal assembly, but instructions actually do have dependencies, and it's an important concept when talking about assembly optimization. Here are the types of dependencies:

    - **True Dependencies**: These dependencies occur when one instruction depends on a value modified or written by the previous instruction, such as a write that depends on a previous read instruction. For example:
        ```x86asm
        MOV EAX, 10
        ADD EBX, EAX
        ```
        The `ADD` instruction depends on the value written by the previous `MOV` instruction, so it must wait until `MOV` finishes executing.

        **How to avoid this**: *Re-order the instructions so that they do not occur directly after the last. Most assembly instructions are not entirely position-dependent, and you can move them around quite a bit.*

    - **Anti Dependencies**: Anti-dependencies occur when an instruction doesn't *directly* require a value from a previous instruction, but the previous instruction still interferes with execution of the current instruction due to memory access.
        ```x86asm
        ADD EBX, EDX
        MOV EDX, 0
        ```
        Here the `MOV` instruction is blocked by the previous `ADD`, despite not actually depending on any new value.

        **How to avoid this**: *Always ensure memory write operations finish completely before attempting to read or write at that location.* 

    **Why to avoid dependencies**: If multiple sequential instructions have no dependencies, they can be executed in parallel as modern processors have multiple execution pipelines. This can give you a not-so-dramatic boost in execution speed if done correctly.

2. **Instruction Encoding**

    'Instruction encoding' refers to the way that raw x86 machine code is formatted. The x86 instruction set has a very complicated encoding spec, it is optimized for a CPU to understand, and is hard to conceptualize, so I will spare some details.

    Essentially, a smaller instruction encoding is better, it means the CPU has less bytes to 'fetch' in order to run a full *fetch-step-execute* cycle. 

    **Register Encoding**: Registers each have their own unique 'alias' in the encoding which makes them take up less bytes than their literal value. 
    - 8-bit registers take fewer bytes than their 32 or 64-bit counterparts, so use smaller registers when possible.
    - Instructions that use implied register arguments (such as `MOVSX` or I/O instructions like `IN`/`OUT`) can completely omit the register code.

    **Immediate Encoding**: An 'immediate' is a literal value, like when you load a register with a numerical value. 
    - Avoid 64-bit immediate register loads as much as possible, as this requires a whopping 10-byte instruction encoding. 
    - If optimizing for size, opt for instructions that do not require an immediate argument, and try to use registers when possible. If absolutely required, see if you can get away with a smaller immediate operation.


## Simple Optimization Strategies

These strategies can be easily implemented as you write assembly, after you get the habit down for using these, they will come naturally and work their way into your coding style.

1. **Out of Order Execution**
    
    Pretty much all modern x86 processors don't execute instructions from a single pipeline, but rather 2 or more pipelines  simultaneously. To take advantage of this, if you order instructions so that they dont depend on the value of the last, they can be executed in parallel. This is a simple optimization that should **always** be applied.

2. **Using LEA Instead of Arithmetic**
    
    The `LEA` (load effective address) instruction is heavily optimized on modern processors. You can use this instruction to perform basic arithmetic operations instead of instructions like `ADD`, `SUB`, `MUL`, etc.
    
    **Example:** `LEA RDX, [RDX+10]` instead of `ADD RDX, 10`.

3. **Never Decrement or Increment**
    
    While working in 64-bit, and especially in performance-critical loops, you should often supplement an increment or decrement for an arithmetic instruction (or `LEA`). Here is why you should avoid these instructions:
    - They cause a partial update to the flag register, which requires the processor do a 'partial update'. On a lot of x86 machines, this causes a *false-dependency* and this comes with a teensy weensy performance penalty.
    - On 64-bit mode specifically, these instructions have a larger instruction encoding size than their `ADD` and `SUB` counterparts, due to their original opcode being repurposed for extension registers.
    - Incrementing a memory access directly requires the processor to read the value before modifying and writing it (for some reason?). The `ADD` and `SUB` instructions are much more direct, and faster for these accesses. 
    - The only real reason to use these instructions over their arithmetic counterparts is the `INC` and `DEC` instructions do not set the carry flag, which can be useful for re-ordering instructions in *rare edge cases*, and `INC` and `DEC` also have a slightly smaller instruction encoding than `ADD` or `SUB` due to the immediate. 
  
4. **Memory Alignment**
    
    Defined memory should always align to your target bit size, on 64-bit architectures, align all possible memory to 64-bits, and 32-bits on 32-bit architectures. Failure to do so results in cache-misses and memory misalignment exceptions which cause latency.

5. **Loop Unrolling**

    Another stupid simple one. To get rid of loop overhead, opt for hard-coding multiple iterations of the same operation instead of logic to iterate with a counter. When a loop requires dynamic iteration counts, opt to use `REP` instead for predictable branching behaviour as branch prediction is a CPU optimization.

6. **Avoid Conditional Branches when Critical**

    When developing performance-critical code, try to avoid conditional branches as much as possible. Ideally, make all instructions unconditional unless conditional logic is absolutely required.

## Advanced Optimization Strategies

### CPU Cache Optimizations

**NOTE:** *Bear with me, I have no idea what the fuck I'm talking about here (starting to get it now).*

**NOTE:** *All Cache instructions fetch 64-BYTES on x64, 32-BYTES on i386.*

1. **L1, L2, and Write Cache Preloading**
    
    With the `prefetcht0`, `prefetcht1`, and `prefetcht2` instructions, you can pre-load the closest cache in memory, L1, and L2, respectively. This is useful if you are not accessing memory in a linear fashion and the CPU will not be able to predict the next memory access. For example, for a linear copy (such as `REP MOVSB`) the CPU will automatically assume the next memory access is also linear and load caches accordingly, but if you're grabbing a bunch of different memory addresses that don't have any structured consistency, the CPU may need assistance loading the cache. `prefetcht0` is best for data that is being used repeatedly, you want the most accessed data to be in the closest cache in memory. 
    
    the `prefetchw`, `prefetchwt1`, and `prefetchwt2` (prefetch write) instructions pull the memory into cache but also mark it to be modified via memory access. Use this before an unpredicteable write instruction to avoid cache misses. The respective cache used is the same as the `prefetcht` instructions.
    
    **Important:** *If you pre-load the cache too early, the CPU will automatically dump the cache after an undefined amount of cycles. Load the cache too late, and the CPU won't access the memory fast enough and will hit a pipeline fail. Both of these cause latency.*

2. **Low-Level Cache Preloading**

    The `prefetchnta` (prefetch non-temporal) instruction does the same thing as the other prefetch instructions, except it specifically pulls into a low-level cache (sometimes bypassing L1/2) that has a more minimal impact on the overall processor and currently cached data. This is good for single, one-off accesses that will be discarded after use (like file copies, temporary variables, things like that). 
    
3. **Flushing the Cache**

    Taking manual control of loading the cache is a great way to optimize, however you can take this further with the `clflush` (cache-line flush) and `clflushopt` (clflush optimized) instructions to flush the cache as well. These instructions forcefully flush data from the cache lines and completely dump the data from the cache. If the cache line contains modified data, it is then written back into memory. Use `clflushopt` in high-performace code when you know a certain memory region is **not** going to be accessed again. This frees up the cache for further cache optimizations. This is not completely necissary, you won't get a ton of cache misses if you don't flush, prioritize fetching cache data instead of flushing it, flushing is an added bonus when required and done correctly.

    There is also `clwb` (cache-line write back), which flushes cache back into memory without removing it from the cache. You can use this to prevent data loss during high-intensity cache preloading. If data is in memory, it is safe, but caches can dump at any time at the processors leisure.

4. **Ring 0 Cache Instructions**

    The `wbinvd` and `invd` instructions are only accessible with kernel-level execution priveledges, and cannot be used within user-space. `wbinvd` (write-back and invalidate cache) flushes ALL cached memory back into memory, then dumps ALL cache data. `invd` (invalidate internal caches) Instead dumps all cache without modifying memory. This is dangerous, for both performance and memory safety. It does not preserve any modifications made to the cache (data loss).

    **Important:** *The `invd` instruction is dangerous and can cause data loss if critical data is stuck in the cache and hasn't been flushed yet! Use with caution!*

5. **Cache Memory Alignment**

    The cache instructions do not fetch an exact 64-bytes from the address you provide. Instead, it snaps to the closest 64-bytes boundary. No need to worry about misalignment error latency, but do be cautious when reading from unaligned addresses, as you may not be fetching all the data you want. This should be a non-issue, though, as memory-alignment is an optimization in itself.

