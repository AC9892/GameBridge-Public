# Architecture

GameBridge separates portable mechanics modules, game-specific adapters, an optional host, and local asset conversion. Prioritize recompilation and decompilation projects with suitable licenses. Standalone target execution is the goal; live bridging remains an optional integration mode. Garry's Mod is a proposed reference host; Skyrim is a proposed application embedding host.

No proprietary assets or original game binaries are distributed. Users import locally where permitted. Publicly accessible code is not necessarily open source.

The manager and website share versioned JSON manifests under `data/`.
