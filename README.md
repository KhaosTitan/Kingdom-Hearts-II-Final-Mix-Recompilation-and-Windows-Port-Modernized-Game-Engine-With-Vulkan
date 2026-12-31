# Project Destati

Project Destati is a research and development effort to build a modern Windows game runtime and remake foundation informed by Kingdom Hearts II Final Mix. It keeps original PS2 reconstruction research separate from modern engine implementation.

## Workstreams

- Original PS2 reconstruction research and function-matching, maintained separately.
- Modern C#/.NET 10 and Silk.NET engine foundation.
- Native C++20 R5900/VU0 runtime research and validation.
- Asset extraction and format research.
- DTL and Ghidra-based translation research.

## Current status

The C# engine currently creates a Vulkan-configured window and runs its event loop; it is not yet a complete renderer or playable game. The R5900/VU0 runtime has reported a successful local build and CTest 1/1 pass. Native integration has reported 2/2 local tests passing, but currently depends on prebuilt local library/object files and is not a clean source-only build. The extractor has built, with a dependency advisory still requiring review. DTL stages and analyzes research candidates; it does not claim semantic decompilation or binary equivalence. The reported 6,606 C++ candidates are not 6,606 verified runtime functions. A bootable, playable modern remake has not been demonstrated.

See docs/PROJECT_STATUS.md, docs/ARCHITECTURE.md, docs/BUILDING.md, docs/RECONSTRUCTION_RESEARCH.md and docs/CONTRIBUTOR_ROADMAP.md.

## Intended layout

- Runtime/R5900VU0 — native runtime and tests
- Tools/Destati.Engine — C# engine foundation
- Tools/Destati.Extract — extraction utility
- Tools/OpenKh — third-party dependency, only with license notices preserved
- DESTATI_NATIVE_INTEGRATION — native validation integration after build cleanup
- DTL — translation and analysis tools
- docs — project documentation

The layout describes intended source locations. The complete local source workspace has not yet been imported into this GitHub branch.

## Copyright and licensing

Do not commit commercial game files, original executables/ELFs, ISO images, proprietary assets, textures, audio, models, copyrighted data dumps, secrets, personal data, build outputs, caches or large unreviewed archives. The root MIT license applies only to project-authored material offered under it. Third-party components retain their own licenses. OpenKh's supplied license is Apache 2.0; preserve all applicable notices and nested component licenses. Do not relicense third-party code under the root MIT license.

## Contributing

Read CONTRIBUTING.md. Submit focused changes with reproducible tests and distinguish observed facts, hypotheses, generated candidates and verified results.