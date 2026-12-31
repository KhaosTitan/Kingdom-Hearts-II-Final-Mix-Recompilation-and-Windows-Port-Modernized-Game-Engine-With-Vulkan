# Architecture and workstream boundaries

## Project direction

Project Destati aims to build a modern Windows game runtime and remake foundation informed by KH2 Final Mix research. It does not claim that the PS2 executable has been fully decompiled or that a modern remake already exists.

## C# engine foundation

Destati.Engine targets .NET 10 and references Silk.NET Vulkan and Windowing. Its reported entry point selects Vulkan window options, sets a 1280x720 window title and runs a Silk.NET window. This is window/platform initialization only. A complete Vulkan renderer, resource lifecycle, input/audio systems, scene management and gameplay remain future work.

## Native CPU/vector runtime

R5900VU0 is a C++20 library with an instruction decoder and unit-test executable. It is intended to model relevant Emotion Engine R5900 and VU0 behavior. Instruction coverage, exceptions, timing, memory ordering, DMA and hardware edge cases must be tracked explicitly. Existing tests do not establish complete hardware compatibility.

## Native integration

A stable C ABI is the planned boundary between C# and native C++. It is not yet established as a production bridge. Define versioning, calling conventions, structure layout, ownership, error propagation, threading and shutdown semantics before connecting gameplay.

The current native integration CMake project consumes a prebuilt runtime library and a prebuilt DTL object from local directories. Refactor it to compile from source and remove generated-artifact dependencies before calling it reproducible.

## Asset extraction

Destati.Extract reads KH2 IDX/IMG inputs through OpenKh projects and can list or extract entries. It is a tooling foundation, not a complete asset conversion pipeline. Do not publish proprietary extracted contents.

## Translation research

DTL and Ghidra workflows inventory addresses, analyze disassembly and stage candidate C/C++ files. Candidate output is not proof of semantic correctness, successful compilation, binary matching or integration into the modern runtime.

## Preserve original research

Keep PS2 reconstruction research independently versioned. Do not silently fold changes into upstream decompilation or replace original evidence with modern-engine code. Keep original executable and game data out of this public repository.