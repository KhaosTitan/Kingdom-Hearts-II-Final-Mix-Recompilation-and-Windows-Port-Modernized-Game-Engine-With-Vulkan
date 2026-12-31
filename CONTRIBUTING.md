# Contributing

Thank you for helping with Project Destati. The project spans reverse-engineering research, native runtime semantics, C# engine work, asset tooling and documentation. Small, independently reviewable contributions are preferred.

## Before opening a pull request

- Read the README and project status/architecture documents.
- Discuss substantial architectural changes before implementation.
- Work on a topic branch; do not rewrite shared history or force-push.
- Exclude commercial game assets, executables, ISO images, proprietary data, decrypted dumps, secrets, personal data, build outputs and caches.
- Preserve third-party license files and notices. The root MIT license does not automatically cover dependencies.
- Do not present generated translation candidates as verified decompilation without evidence.

## Engineering expectations

### C++ runtime
Use the configured C++ standard and warning policy. Add deterministic tests for instruction behavior. Document unsupported instructions, approximations, undefined behavior and hardware assumptions. Passing partial tests does not establish full R5900/VU0 compatibility.

### C# engine and tools
Target the framework specified by each project. Keep platform, rendering, asset, gameplay and native interop responsibilities separated. Record dependency/security warnings. Define ABI versioning, calling conventions, structure layout, memory ownership, errors, threading and shutdown before connecting native code.

### Reconstruction research
Record address and input provenance, hashes and tool versions where legally appropriate. Separate observed facts, hypotheses, generated candidates and validated results. A successful compile is not proof of behavioral equivalence; matching is not proof of gameplay integration.

## Pull request checklist

- [ ] Focused scope and clear description.
- [ ] No proprietary game data, secrets, build products or unintended large files.
- [ ] Third-party licenses and notices preserved.
- [ ] Build/test commands and results recorded.
- [ ] Documentation and status claims updated.