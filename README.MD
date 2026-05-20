# Dhrystone Benchmark (macOS Adapted Version)

This repository contains the classic **Dhrystone 2.1 CPU benchmark**, originally written by **Reinhold P. Weicker (1988)** and commonly distributed through benchmark collections such as those maintained by **Roy Longbottom**.

This version has been lightly modified to run correctly on modern macOS systems using `clang`.

---

## What is Dhrystone?

Dhrystone is a synthetic benchmark designed to measure integer CPU performance. It stresses:
- Procedure calls
- Pointer manipulation
- String operations
- Simple control flow

It is used for relative CPU comparison rather than real-world workload simulation.

---

## File Structure

```text
dhry/
├── dhry_1.c      # Main benchmark source (part 1)
├── dhry_2.c      # Main benchmark source (part 2)
├── dhry.h        # Header file with type definitions
├── README.md     # Project documentation
└── Dhry.txt      # Output results file (generated at runtime)
```

## macOS Compatibility Changes

This version has been updated for modern macOS environments. Key modifications include:

* **Console Input:** Removed legacy `getch()` / DOS-style console input handling.
* **Dependencies:** Removed outdated date/time and system-specific dependencies.
* **Memory Safety:** Fixed a buffer overflow in global string handling (`Reg_Define`).
* **64-bit Architecture:** Fixed or acknowledged unsafe pointer-to-int casts for 64-bit macOS.
* **Toolchain Alignment:** Ensured seamless compatibility with modern `clang` toolchains on Apple Silicon and Intel Macs.

## Build Instructions (macOS)

### Optimized Build (Recommended)
```bash
clang dhry_1.c dhry_2.c -O3 -o dhry
```
### Debug Build (With Sanitizers)
```bash
clang dhry_1.c dhry_2.c -O0 -g -fsanitize=address,undefined -o dhry_debug
```
## Optimised vs Unoptimised Runs

Dhrystone is commonly used to compare CPU performance under different compiler optimisation levels. You can build and run both versions to observe the impact of compiler optimisations on execution speed.

### Unoptimised Build (-O0)
```bash
clang dhry_1.c dhry_2.c -O0 -o dhry_unopt
```

* No compiler optimisations applied.
* Code executes closer to the raw source translation.
* Typically results in slower performance and higher instruction overhead.
* Useful for debugging and baseline measurement.


### Optimised Build (-O3)
```bash
clang dhry_1.c dhry_2.c -O3 -o dhry_opt
```

* Full compiler optimisations enabled.
* Compiler may inline functions, reorder instructions, and remove redundant operations.
* Typically results in significantly faster execution.
* Reflects realistic performance of production builds.




### Running the Benchmark

```bash
./dhry
```
When executed, the benchmark will automatically:

* Calibrate the iteration count.
* Run the core Dhrystone workload loop.
* Output execution performance results, including:
    * Microseconds per run
    * Dhrystones per second
    * VAX MIPS rating

## Input Fields (System Description Only)

During execution, the program may request system details for logging purposes:

* CPU model
* Clock speed (MHz)
* Cache size
* Chipset / hardware configuration
* Operating system version
* User / machine information

> **Note:** These fields are purely descriptive. They are written to the output file for your reference and do not affect the internal benchmark scoring logic.

## Notes on Portability

* This is legacy C code originally designed for architectures from decades ago.
* Some constructs rely on outdated or undefined C behavior by modern standards.
* Modern compilers (`clang`) may still flag warnings due to increasingly strict safety checks. These remaining warnings do not impact execution accuracy.
* The local modifications focus entirely on macOS compatibility and runtime stability without altering the core benchmark execution loop.

## Origin & Attribution

* **Core Logic:** Dhrystone 2.1 benchmark by Reinhold P. Weicker (1988).
* **Distribution:** Adapted from historical benchmark suites maintained by Roy Longbottom.
* **Modifications:** Minor updates applied for modern POSIX/macOS compilation compliance.