# Reconstruction and translation research

## Separate research from implementation

The original PS2 reconstruction is a separate research workstream. Preserve upstream provenance and local changes; do not copy original commercial executable or game data into this repository.

## Reported inventory

The maintainer has reported historical inventories spanning roughly 11,000 function records/sources, depending on counting method, and one staging pass containing 6,606 assembly-derived C++ candidate files. Additional Ghidra address inventories, disassembly and candidate-quality reports exist. A prior original-reconstruction make verify run reported all functions in that target as matched.

These figures refer to different inventories. Do not add them together or treat them as a single verified function total.

## What DTL currently does

The supplied DTL documentation describes commands for project/source/target configuration, inventory, address mapping, instruction analysis, C/C++ staging and report generation. It explicitly states that DTL does not yet perform semantic assembly-to-C++ decompilation and does not claim compilation or binary equivalence.

## Evidence required for a translated function

Track original address and symbol identity; input disassembly provenance and hash; translation method/tool version and manual edits; target compiler and flags; object-code comparison and diff; behavior tests against known reference vectors; and whether the implementation is integrated into the modern runtime.

Keep statuses separate: generated, syntactically valid, compiled, instruction-matched, behaviorally validated and runtime-integrated.

## Copyright and redistribution

Do not publish original game binaries, ISOs, proprietary asset dumps, textures, models, audio, decrypted game data or other copyrighted game content. Publish only independently authored tooling and documentation with clear provenance and licensing.