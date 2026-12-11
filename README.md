# Mod-Bo Natural 1.3.0

Client-side companion add-on for Minecraft 1.21.1, Java 21, Fabric.

## Built against the files supplied in this conversation

- The supplied companion JAR identifies the mod as `mcfriend` version `1.5.1`.
- Its entity class is `net.donila.friend.entity.BoryaEntity`.
- The supplied MimiChat dialogue-data JAR identifies itself as mod id `mimichat`, version `1.0.2`.

The add-on therefore uses wildcard compatibility dependencies for `mimichat` and `mcfriend` instead of the incorrect `mimichat >= 1.1.0` requirement used by the earlier source project. It does not replace or modify either supplied JAR.

## Features

- Detects the verified Borya entity class and its subclasses within 24 blocks.
- Greets once when Borya first comes within range in a play session.
- Contextual reactions to low health, recovery, low hunger, nearby hostile mobs, dimension changes, sprinting, rain, thunder and night.
- Vietnamese chat replies when a player message mentions Borya/Boria/Bor ya/Боря.
- Conversation topics, relationship progression, trust, mood, jokes and remembered events.
- Local persistent memory in `config/mimichat-borya-memory.json`, including a rolling list of the latest 30 memories.
- Periodic autosave and save when the client shuts down.
- No external AI service, network requests, mixins or server-side modifications.

## Install

Keep the existing required mods installed:

- Fabric Loader 0.17.2 or newer
- Fabric API for Minecraft 1.21.1
- `mcfriend` 1.5.1 (the supplied Borya mod)
- `mimichat` 1.0.2 (the supplied dialogue-data addon)
- Any additional dependency required by the MimiChat JAR itself (its metadata declares `borya_colors` 1.0.0)

Put the built `mimichat-natural-1.3.0.jar` in the same `mods` folder. Do not remove or rename the original JARs.

## Build on GitHub Actions

1. Upload the contents of this project folder to a GitHub repository (the `build.gradle` file must be at repository root).
2. Open **Actions** and run **Build Mod-Bo Natural 1.3.0**, or push to `main`/`master`.
3. Download artifact `mimichat-natural-1.3.0`.
4. Install the JAR from the artifact in the Minecraft `mods` folder.

Build environment: Java 21 and Gradle 8.10.2. The workflow runs `gradle clean build` and uploads only the runtime JAR.

## Known limits

- Dialogue is rule-based and keyword-driven, not a generative AI model.
- Speech is displayed in the local chat as `[Borya]`; this build does not render a 3D speech bubble above the entity.
- Reactions are client-side observations. They do not issue commands to Borya's server-side AI or alter the original MimiChat task system.
- As this environment cannot run the GitHub Actions build, the source package is provided for CI compilation. Treat the first build as experimental and share the Actions log if it fails.
