# Contributor roadmap

## Foundation

- [ ] Import reviewed, project-authored source and tests.
- [ ] Add clean-checkout CI for .NET 10 and C++20.
- [ ] Add reproducible source-only native integration build.
- [ ] Review and resolve the YamlDotNet dependency advisory.
- [ ] Document third-party dependency versions and licenses.

## Native runtime

- [ ] Publish R5900 and VU0 instruction coverage matrix.
- [ ] Add decoder, arithmetic, branch, load/store, exception and memory tests.
- [ ] Document unsupported semantics and approximations.
- [ ] Validate against independent reference vectors.

## Engine

- [ ] Implement Vulkan instance/device/surface/swapchain lifecycle.
- [ ] Add renderer abstraction, resource management and validation-layer support.
- [ ] Add input, audio, UI and scene systems.
- [ ] Define the native C ABI and managed wrapper.
- [ ] Add asset conversion and loading with lawful test fixtures.

## Research

- [ ] Publish DTL command reference and small synthetic fixtures.
- [ ] Track translation candidates with per-function compile/match/behavior status.
- [ ] Keep original PS2 research separate from modern runtime implementation.
- [ ] Publish provenance and licensing notes for imported tools/data.

## Gameplay and release

- [ ] Implement progressively testable gameplay systems.
- [ ] Add automated integration tests and performance profiling.
- [ ] Demonstrate a playable Windows build before claiming remake/playability milestones.