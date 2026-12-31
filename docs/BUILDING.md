# Building — current source projects

These notes describe reported project configurations. They do not imply that every local workspace component is already in this GitHub branch or that the whole game can be built.

## Prerequisites

- Windows 10/11 or supported Linux distribution.
- .NET 10 SDK for C# projects.
- CMake 3.20 or newer and a C++20 compiler for Runtime/R5900VU0.
- Visual Studio 2022 Desktop development with C++ for the current MSVC-only native integration project, if retained unchanged.

## C# projects

From the repository root, once source folders are present:

    dotnet build .\\Tools\\Destati.Engine\\Destati.Engine.csproj
    dotnet build .\\Tools\\Destati.Extract\\Destati.Extract.csproj

The extractor currently references OpenKh projects under Tools/OpenKh. A clean checkout must include the correctly licensed dependency or replace the project reference with a reviewed package/reference strategy.

## R5900/VU0 C++ project

    cmake -S .\\Runtime\\R5900VU0 -B .\\build\\r5900-vu0
    cmake --build .\\build\\r5900-vu0 --config Release
    ctest --test-dir .\\build\\r5900-vu0 -C Release --output-on-failure

Expected targets are destati_r5900_vu0 and r5900_vu0_tests.

## Native integration caveat

The current DESTATI_NATIVE_INTEGRATION CMake expects a prebuilt runtime .lib and DTL .obj in a local DTL bundle. It also requires MSVC and x64. Until these inputs are replaced with source-built targets and documented include paths, a fresh checkout cannot build this integration independently.

## Test evidence

Record compiler version, OS, exact commands, exit codes and output. Do not label a project fully validated based only on a build; list the specific targets and tests that ran.