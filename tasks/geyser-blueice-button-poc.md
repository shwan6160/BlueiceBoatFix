# Task: Blue-Ice Button Boat-Speed PoC

## Goal

Implement a minimal Geyser Standalone extension PoC to test whether Bedrock Edition boat speed on blue ice can be restored by changing how buttons are represented to the Bedrock client.

The current connection path is:

```text
Bedrock client
  -> Geyser Standalone (latest Canary/self-built)
  -> Gate proxy
  -> Fabric 26.2 Java server
```

The Java server world uses buttons placed on top of blue ice to prevent mob spawning. Java clients can reach the expected high blue-ice boat speed, while Bedrock clients through Geyser fail to accelerate to approximately 72 m/s.

The working hypothesis is that Bedrock client-side boat physics treats the button above the blue ice as an interfering block.

## PoC question

Answer this experimentally:

> If Geyser presents Java buttons as a non-colliding custom block to the Bedrock client, does blue-ice boat acceleration recover?

This is a diagnostic PoC. Do not attempt the final per-coordinate or per-track solution yet.

## Required implementation

Create a Geyser Extension using the package namespace:

```text
com.neugran
```

Prefer a package such as:

```text
com.neugran.geyser.blueice
```

The extension should:

1. Register during the appropriate current Geyser custom-block lifecycle event.
2. Define one diagnostic custom block representing a "ghost button".
3. Give that custom block no collision if the current API supports it.
4. Override Java button block states so Bedrock clients receive the diagnostic custom block representation.
5. Cover at least `minecraft:stone_button`; covering all vanilla button types is preferred if it remains simple.
6. Handle all relevant Java button block-state combinations required by the current Geyser API.
7. Log clearly at startup that the PoC override is active.

## Critical API requirement

Do not copy old sample code blindly.

Before writing implementation code:

1. Inspect the current Geyser API dependency/source available to this repository.
2. Find the current extension metadata format.
3. Find the current custom-block registration lifecycle event.
4. Find the current custom block builder/components API.
5. Find the current Java-block override registration API.
6. Confirm the current Java version/toolchain required by this Geyser build.

Use the actual current API discovered from source or resolved dependencies.

If the public Extension API no longer supports the required override, document the exact limitation and identify the narrowest viable alternative. Do not silently patch Geyser core.

## Important experimental constraints

- Do not change the Fabric server's actual block states.
- Do not remove buttons from the Java world.
- Do not implement server-side velocity boosts.
- Do not modify Gate.
- Do not add coordinate/region filtering in this PoC.
- Do not claim that an invisible custom block is equivalent to air.
- The first test is specifically whether a non-colliding custom block is enough.

## Expected project structure

Adapt to the existing repository if it already has a structure. For a new project, use something equivalent to:

```text
.
├── AGENTS.md
├── build.gradle.kts
├── settings.gradle.kts
├── src
│   └── main
│       ├── java
│       │   └── com
│       │       └── neugran
│       │           └── geyser
│       │               └── blueice
│       │                   └── BlueIceButtonPocExtension.java
│       └── resources
│           └── extension.yml
└── tasks
    └── geyser-blueice-button-poc.md
```

Use the metadata filename and fields required by the current Geyser version if they differ.

## Validation

### Build validation

Run the repository's normal build command, for example:

```bash
./gradlew build
```

The extension must compile against the actual Geyser version used by the project.

### Startup validation

Confirm from logs that:

- Geyser loads the extension.
- The custom block is registered.
- The button overrides are registered.
- There are no registry, palette, or resource-pack errors caused by the extension.

### In-game A/B test

Use the same Bedrock client and the same straight blue-ice route.

Test:

```text
A: extension disabled, buttons present
B: extension enabled, buttons present
```

Measure whether case B accelerates materially faster and whether it approaches the expected high-speed behavior.

Record:

- approximate maximum speed,
- acceleration behavior,
- rubber-banding or correction,
- visual appearance of overridden buttons,
- any collision difference.

## Interpretation

### If speed recovers

The hypothesis is strongly supported. The next task should implement a narrower production solution that only changes buttons associated with blue-ice highway tracks.

Do not implement that production solution as part of this task.

### If speed does not recover

Do not immediately add velocity hacks.

The next experiment should determine whether the Bedrock client must receive actual air rather than any custom block. That may require a different Geyser hook for chunk/block-update translation or a narrowly scoped Geyser change.

Document what public Extension API access is available before proposing the next implementation.

## Deliverable

When finished, provide:

1. A concise summary of the implementation.
2. The files changed.
3. The current Geyser API points actually used.
4. Build commands and results.
5. Manual installation steps for the produced extension JAR.
6. The exact in-game A/B test procedure.
7. Any API limitations or follow-up work discovered.

