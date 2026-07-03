# AGENTS.md

## Project scope

This repository contains a Geyser Standalone extension used to investigate and work around Bedrock Edition boat-speed behavior on blue-ice highways.

## Package and naming rules

- Use the Java package namespace `com.neugran`.
- Keep extension-specific implementation under a clear subpackage such as `com.neugran.geyser.blueice`.
- Prefer descriptive class and method names.
- Do not introduce unrelated refactors while implementing a task.

## Source-of-truth rules

- This project targets the latest available Geyser Canary/self-built version used by the repository.
- Inspect the checked-out source, resolved dependencies, and current Geyser API before implementing anything.
- Do not assume old examples, wiki snippets, package names, event names, builder methods, or Gradle coordinates are still current.
- Treat task documents as behavioral requirements, not authoritative API references.
- If a requested hook is not exposed by the public Extension API, document that clearly before using internals or proposing a Geyser patch.

## Implementation principles

- Prefer a Geyser Extension over changes to the Fabric backend, Gate proxy, or Geyser core.
- Keep the first implementation minimal and diagnostic.
- Avoid changing Java-server world state. The server must continue to see the real buttons so they can retain their spawn-proofing purpose.
- The intended client-side workaround should affect Bedrock clients only.
- Do not add packet-level complexity until a simpler custom-block override experiment has been tested.
- Keep experimental behavior easy to enable, disable, or remove.

## Build and validation

Before considering a task complete:

1. Build the project with the repository's existing build system.
2. Fix compilation errors against the actual current Geyser API rather than pinning an old API solely to match sample code.
3. Report every file changed.
4. Report the exact build/test commands run and their results.
5. State any manual in-game validation still required.
6. Do not claim the boat-speed issue is fixed without an in-game Bedrock test.

## Safety and scope

- Do not modify production configuration or deploy automatically unless explicitly instructed.
- Do not delete existing project files or rewrite unrelated code.
- If the task requires a resource pack, protocol internals, or a Geyser core patch, stop and explain why before expanding scope.

