# Project status

Status recorded from maintainer-provided reports through 2026-12-31. These results have not been independently rerun as GitHub CI.

## Reported checks

| Component | Reported result | What it proves |
|---|---|---|
| Destati.Engine | .NET 10 build succeeded, 0 warnings/errors | Current minimal C# window foundation compiles in the reported environment |
| Destati.Extract | Build succeeded, 0 errors, 4 warnings | Extractor compiles; dependency warning remains |
| Runtime/R5900VU0 | Native build succeeded; CTest 1/1 passed | Existing test executable passed its current suite |
| DESTATI_NATIVE_INTEGRATION | Build succeeded; CTest 2/2 passed | Local prebuilt integration validation passed in the reported environment |
| Original PS2 research | make verify reported MATCHED, exit 0 | Original reconstruction verification target passed; not modern-game integration |

## Limitations

- The C# engine currently initializes a Vulkan-configured window and runs its event loop. No full renderer, game scene, asset rendering or gameplay has been demonstrated.
- Native integration CMake references local prebuilt .lib and .obj files plus a DTL bundle. This is not a clean source-only build.
- The extractor uses local OpenKh project references. Preserve OpenKh Apache 2.0 and nested third-party notices if imported.
- The extractor build reported NU1903 for YamlDotNet 16.3.0, advisory GHSA-r5w3-c3gf-w53h. Review the advisory and dependency graph before updating; do not silently suppress it.
- DTL inventories, maps, analyzes and stages source. It does not itself establish semantic assembly-to-C++ decompilation or binary equivalence.
- 6,606 generated C++ candidates are candidates, not verified functions.
- A bootable, playable modern remake has not been verified.

## Next milestones

1. Make R5900/VU0 build reproducibly from a clean checkout on Windows and Linux.
2. Refactor native integration to compile required sources from the repository, removing local prebuilt inputs.
3. Reconcile extractor output with the existing inventory without committing extracted game data.
4. Implement and inspect actual Vulkan instance/device/swapchain and renderer initialization.
5. Define and test a versioned C ABI between C# and C++.
6. Add lawful asset conversion and runtime loading.
7. Implement scenes, animation, input, audio, UI and gameplay progressively.
8. Establish CI for supported platforms and publish test evidence.