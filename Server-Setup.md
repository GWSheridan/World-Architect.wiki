# Dedicated server setup

Install the matching NeoForge server and put `Worlds-Unwritten-2.0.0.jar` and required provider mods in `mods/`. Use Java 25 and matching versions on clients. Keep the server's usual authentication and access settings for public play.

For a new built-in world, set these before first launch:

```properties
level-type=worldsunwritten\:single_block
level-seed=194723
generate-structures=true
```

Use `worldsunwritten\:layered` for layered terrain. For a datapack preset, install the pack in the new world's `datapacks/` folder and set its registry ID as `level-type`. Add its file pack ID to `initial-enabled-packs`; each [example](https://github.com/GWSheridan/Worlds-Unwritten/wiki/Example-Presets) lists its required values.

For a bundle, follow [Locks and Server Enforcement](https://github.com/GWSheridan/Worlds-Unwritten/wiki/Locks-and-Server-Enforcement). The manifest supplies omitted preset, seed and structure settings. Conflicting locked values stop creation. Permitted dimension edits go in `config/worldsunwritten/world-selection.json` before generation.

Changing server properties or the installed starting preset does not rewrite an existing world's generation. Test updates on a full copy, keeping its archived bundle and provider dependencies. Read [Backups and Upgrades](https://github.com/GWSheridan/Worlds-Unwritten/wiki/Backups-and-Upgrades).
