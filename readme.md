# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome applications, systems, libraries, tools, and resources for the Blood programming language (`blood-lang.org`).

Blood is a fast, memory-safe systems programming language by Anomaly that compiles to native binaries and WebAssembly without garbage collection or lifetime annotations. This list focuses specifically on the Anomaly Blood ecosystem (`anomalyco/blood`).

## Contents

- [Official](#official)
- [Applications & Systems](#applications--systems)
  - [AI & Machine Learning](#ai--machine-learning)
  - [Command-Line Tools](#command-line-tools)
  - [Creative, Media & Graphics](#creative-media--graphics)
  - [Databases & Storage](#databases--storage)
  - [Desktop & Productivity](#desktop--productivity)
  - [Developer & Infrastructure Systems](#developer--infrastructure-systems)
  - [Game Engines & Demos](#game-engines--demos)
  - [Web & Browsers](#web--browsers)
- [Frameworks & Libraries](#frameworks--libraries)
  - [Auth & Agent Tooling](#auth--agent-tooling)
  - [Mobile & Cross-Platform](#mobile--cross-platform)
  - [UI & Graphics](#ui--graphics)
  - [Web, Networking & Data](#web-networking--data)
- [Tooling & Editor Support](#tooling--editor-support)
- [Showcases & Directories](#showcases--directories)
- [Learning & Resources](#learning--resources)

## Official

- [Blood](https://github.com/anomalyco/blood) - Official compiler, standard library, built-in packages, and toolchain repository.
- [Blood Benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible benchmarks comparing Blood against Rust, C, C++, Go, Zig, and Rattle.
- [Blood CLI Apps](https://github.com/anomalyco/blood/blob/dev/apps/README.md) - First-party suite of command-line utilities written in Blood, including bgrep, bfd, bjq, bbat, bdu, bdiff, bsqlite, and bterm.
- [Blood Packages](https://github.com/anomalyco/blood/blob/dev/pkg/README.md) - Official batteries-included packages for native GPU UI, HTTP, SQL, TLS, QUIC, Protobuf, PDF, and more.
- [Blood Watch](https://github.com/anomalyco/blood-watch) - Public Blood repository tracker for GitHub, written in Blood.
- [Blood Website](https://blood-lang.org) - Official home page, language overview, and installation guide.

## Applications & Systems

### AI & Machine Learning

- [bctx](https://github.com/saadel/bctx) - Codebase context engine and MCP server backed by embedded SQLite FTS5.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Background macOS desktop automation for AI agents with an MCP server, CLI, C library, and Blood package.
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - Inference engine for Liquid AI's LFM3-1.7B model with an interactive UI.
- [Heme (useCallback)](https://github.com/useCallback/heme) - Machine learning library: tensors and autograd, LLM training and LoRA fine-tuning, CPU inference with an OpenAI-compatible server, safetensors/GGUF/ONNX, tokenizers and DataFrames.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - High-performance LLM inference engine inspired by llama.cpp with Apple Metal, NVIDIA CUDA, and OpenAI/Anthropic-compatible APIs.
- [magi-tokenizer](https://github.com/magimetal/magi-tokenizer) - Fast text tokenizer ported from Rust to Blood.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Minimal, dependency-free GPT training and inference implementation written in pure Blood.

### Command-Line Tools

- [baoc](https://github.com/WillCraig/baoc) - CLI for fetching Advent of Code puzzles and submitting answers from the shell.
- [batuin](https://github.com/minpeter/batuin) - Atuin-compatible shell history CLI, fuzzy TUI, and Sync v2 client.
- [bcloc](https://github.com/caspiano/blood-cloc) - Counts code, comments and blank lines by language.
- [bliggity](https://github.com/Den1zzDev/bliggity) - Git TUI that reads .git directly in-process without spawning Git subprocesses.
- [blood-pressure](https://github.com/fedeya/blood-pressure) - Terminal CPU load monitor rendered as a beating heart.
- [BloodChef](https://github.com/slfg/bloodChef) - Single-binary CyberChef-inspired CLI for composable encoding, cryptography, hashing, and forensics pipelines.
- [bmmdc](https://github.com/jb381/bmmdc) - Pure Blood Mermaid diagram CLI renderer requiring no Node.js or headless Chrome.
- [bpdf](https://github.com/aligunesv/bpdf) - Zero-dependency, single-binary PDF to Markdown and JSON converter written in pure Blood.
- [bpip](https://github.com/tryalan-ai/bpip) - Drop-in Python pip implementation compiled to a compact native binary.
- [Cadaver](https://github.com/Archee-Studio/cadaver) - Headless CAD CLI for agents that reads, edits, converts and renders DWG and DXF files.
- [ccsync](https://github.com/aoprisan/ccsync/tree/main/blood) - Sync and back up Claude Code state across machines, with git sync, encrypted archives, profiles and a TUI.
- [Coldblood](https://github.com/0motionguy/coldblood) - Turns web pages, PDFs and Office files into Markdown and crawls websites; its engines are Blood, built to WebAssembly.
- [mbl-csvkit](https://github.com/arazorda/mbl-csvkit) - Rewrite of the ten csvkit command-line CSV utilities compiled to Blood.
- [sap](https://github.com/rtzll/sap) - Lightweight Git worktree manager for Apple Silicon Macs using APFS copy-on-write file sharing.
- [sennctl](https://github.com/binoverfl0w/sennctl) - Linux CLI for controlling Sennheiser MOMENTUM 5 headphones.

### Creative, Media & Graphics

- [BloodManJam](https://github.com/mateussfernandess/BloodManJam) - Real-time Windows audio visualizer built with Blood and Vulkan.
- [BloodMesh](https://bloodmesh.pages.dev) - Geometric image studio in Blood and WebAssembly that reconstructs photos shape by shape with PNG and SVG export.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - Browserless HTML-to-video rendering engine written in Blood.
- [bloodshot](https://github.com/anomalyco/bloodshot) - Official code-first film studio application written in Blood.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Programmatic video generator supporting SVG, captions, footage, audio, shaders, and 3D.
- [bob-blood](https://github.com/mafshin/bob-blood) - Software 3D renderer ported to Blood.
- [Hemoglyph](https://github.com/Abaans/hemoglyph) - Icon maker for macOS and the command line, written in Blood, that draws matching, animated icons from short text recipes and exports SVG, PNG and Lottie.
- [Liquid Blood](https://github.com/Abaans/liquid-blood) - Native liquid glass renderer for macOS and Linux, written in Blood, that bends and lights what is behind a shape, with a command line tool and an MCP server.
- [mandelblood](https://github.com/fbehrens/mandelblood) - Deep-zoom Mandelbrot fractal explorer powered by Blood and WebAssembly.
- [platelet](https://github.com/corasan/platelet) - Text-driven pixel art CLI and MCP server for AI agents with sprite sheets and Godot export.
- [reframe360](https://github.com/joshp123/reframe360) - CLI and MCP server for reframing raw Insta360 dual-fisheye footage with IMU horizon lock and DaVinci Resolve export.
- [retina](https://github.com/BenGFly/retina) - GPU-accelerated path tracer written in Blood for programmatic film rendering.
- [VICE-86](https://github.com/FarhanH141/vice-86) - Browser synthwave synthesizer with an 8-voice synth, effects, and LinnDrum compiled from Blood.

### Databases & Storage

- [b-gres](https://github.com/areai51/b-gres) - Lightweight local-only PostgreSQL desktop GUI client for browsing tables and running SQL queries.
- [BloodDB](https://github.com/0xkernveil/BloodDB) - Single-file versioned database with Git-style branches, 3-way merge, SIMD vector search, and WebAssembly support.
- [BloodHouse](https://github.com/sdairs/bloodhouse) - Experimental ClickHouse-inspired analytical database written in Blood.
- [BloodQL](https://github.com/UrosNikolic/bloodql) - Native database GUI for PostgreSQL, MySQL, SQLite, and ClickHouse on macOS and Linux.
- [Pulse](https://github.com/SnaetWarre/pulse) - Redis-compatible in-memory key-value store written in Blood.

### Desktop & Productivity

- [bld](https://github.com/suwupnil/bld) - Minimal native macOS archive utility with a Metal disk-usage treemap.
- [blood-launcher](https://github.com/davidpdrsn/blood-launcher) - Native macOS application launcher written in Blood.
- [blood-note](https://github.com/andcross-studio/blood-note) - Native Bible study reader with a high-speed custom typesetter.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - End-to-end encrypted peer-to-peer file transfer using short codes with no accounts required.
- [Bloodcast](https://github.com/ChloeVPin/Bloodcast) - Lightweight native macOS application launcher.
- [Bloodline](https://github.com/bernaferrari/bloodline) - Native Git client written in Blood that previews rebase and merge outcomes before executing.
- [BloodTray](https://github.com/PranshuBasak/BloodTray) - Native Windows system tray suite bundling 103 image, video, audio, text, screen, and phone utilities.
- [bludcord](https://github.com/binoverfl0w/bludcord) - Native Discord desktop client written in Blood.
- [clot](https://github.com/isthisben/clot) - Native macOS screen recorder and studio with smooth click-zoom, hardware H.264, and an MCP server.
- [drawblood](https://github.com/mateussfernandess/drawblood) - Native Windows Snipping Tool rebuild targeting Win32 directly.
- [Drip](https://github.com/kriai/drip) - Push-to-talk dictation for macOS that types what you say at the cursor, with speech recognition on the Mac itself.
- [Fleam](https://github.com/anartz/Blood-Ide) - Native cross-platform code editor for Blood with autocompletion, diagnostics, and one-key check, test, and run.
- [FullBleed](https://github.com/afomera/fullbleed) - Native macOS Markdown editor with visual editing, syntax highlighting, Mermaid diagrams, CLI, and MCP support.
- [Hemopod](https://github.com/shivamnarkar47/hemopod) - Native Windows tray application to manage Docker containers without Docker Desktop.
- [Jugular](https://github.com/dibas-np/jugular) - Fast native macOS window switcher triggered with Option+Tab.
- [Khartoum](https://github.com/juancgarza/khartoum) - Spreadsheet engine written in Blood with formulas, macros, SQL, and object storage.
- [kicad-blood](https://github.com/BackplaneWorks/kicad-blood) - Experimental port of KiCad's schematic and PCB board engines to Blood with a desktop editor.
- [Leech](https://github.com/cyriltovena/leech) - Native macOS disk explorer built with Blood and Metal for finding large files and clearing build caches.
- [Murmur](https://github.com/mattmartinez/Murmur) - Background voice dictation application for Hyprland.
- [napkin-canvas](https://github.com/rassul-red/napkin-canvas) - Native macOS live canvas for previewing agent-generated slides, web pages, and app screens without an embedded browser.
- [sanguina](https://github.com/ismaelosuna7824/sanguina) - Native macOS live wallpaper engine supporting video, web, shaders, Live2D, and Wallpaper Engine scenes.
- [skbd-blood](https://github.com/starkwm/skbd-blood) - Experimental macOS keyboard shortcut daemon ported to Blood.
- [VEIN](https://github.com/dudumiranda3105/vein) - Native Windows media downloader wrapping yt-dlp and FFmpeg with SQLite download history.

### Developer & Infrastructure Systems

- [argos](https://github.com/ribelo/argos) - Headless virtual Wayland window manager for AI agents built on top of bwl.
- [blade](https://github.com/ryuzcorp/blade) - Durable Objects actor execution runtime written in Blood.
- [blood-react-compiler](https://github.com/saadel/blood-react-compiler) - Auto-memoizing React Compiler written in pure Blood, targeting native and WebAssembly.
- [BloodOS](https://github.com/jrcichra/blood-os) - Operating system written in Blood that boots in QEMU with a shell, filesystem, text editor, desktop, TCP/IP stack, and web browser.
- [BloodVessel](https://github.com/z99wE/BloodVessel) - Native container engine written in Blood: content-addressed blob store, OCI image verification, streaming SHA-256, verified rootfs assembly; one 0.8 MB static binary, no daemon (MIT).
- [bloody-tsc](https://github.com/smolcars/bloody-tsc) - Experimental port of the TypeScript 7 compiler to Blood.
- [bpack](https://github.com/anomalyco/bpack) - Official tool to build Linux OCI container images from Dockerfiles without Docker, BuildKit, or a daemon.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) - Local web scraping, crawling, and site-mapping service rebuilt in Blood.
- [marrow](https://github.com/MarrowMC/marrow) - Standalone Minecraft mod loader featuring fast startup, live reload, and headless testing.
- [superblood](https://github.com/yanstd888/superblood) - Quota-aware coding agent harness in Blood that falls back on HTTP 429, takes Telegram commands, locks each task to a declared scope, and redacts secrets before they reach the model.
- [thorn](https://github.com/anomalyco/thorn) - Official package manager and build system with JavaScript recipes, written in Blood.
- [undermind](https://github.com/eznix86/undermind) - Single-binary Procfile and cron process supervisor for Linux, macOS, and containers.

### Game Engines & Demos

- [birds-rally](https://github.com/TimothyMeadows/birds-rally) - Classic DOS-inspired racing game written in Blood using native OS APIs.
- [bitey](https://github.com/tinrab/bitey) - Data-driven ECS game engine written in Blood.
- [blood-borne](https://github.com/bentsignal/blood-borne) - Fork of the native PC Bloodborne port layer rewritten in Blood.
- [BloodVolt](https://github.com/ThreeNativeHQ/bloodvolt) - Experimental 3D game engine with the Unity API, scripted in Blood, for the browser (WebGPU), Linux, Windows, macOS and Android; clean room, not affiliated with Unity Technologies.
- [Bloom](https://bloom.vogel.dev) - Compact Doom rewrite compiled with Blood.
- [bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) - Native and WebGPU game engine built in Blood from a single codebase.
- [Formula Blood](https://formula-blood.vercel.app) - Procedural racing game rendered entirely in code with no external engine or 3D models.
- [systole](https://github.com/gensprite-org/systole) - Compact 2D and 3D game engine written in Blood.
- [vita](https://github.com/acifani/vita) - Conway's Game of Life compiled to WebAssembly comparing Go and Blood implementations.

### Web & Browsers

- [Blood Browser](https://github.com/context-dot-dev/blood-browser) - Lightweight headless browser written from scratch in Blood with Chrome DevTools Protocol support and a built-in MCP server.
- [blood-code](https://github.com/decocereus/blood-code) - Custom frontend for T3 Code written in Blood and compiled to WebAssembly.
- [Bloodboard](https://github.com/dennist12/bloodboard) - Three-column Kanban board web app with server-rendered HTML and a typed SQLite layer.
- [Bloodcept](https://github.com/codeceptjs/bloodcept) - JavaScript test runner with Blood Browser included.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Web browser built from scratch in Blood for both humans and AI agents without Chromium, WebKit, or Gecko.
- [kinode](https://github.com/binoverfl0w/kinode) - Peer-to-peer synchronized movie watching web application.

## Frameworks & Libraries

### Auth & Agent Tooling

- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - Structured extraction library for Blood agents that validates JSON model replies against a schema and retries with the exact validation errors.
- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) - Model Context Protocol (MCP) server implementation written in Blood.
- [blood-oath](https://github.com/baronunread/blood-oath) - User accounts and authentication library for Blood applications.

### Mobile & Cross-Platform

- [blood-native](https://github.com/erkamyaman/blood-native) - Framework for building native iOS and Android apps in Blood with Expo.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) - Pure Blood framework for iOS and Android apps without Swift, Java, Kotlin, or JavaScript.
- [Venule](https://github.com/samar-58/venule) - Cross-platform mobile UI framework rendering directly with Metal on iOS and Vulkan on Android.
- [vorma](https://github.com/samueljcook/vorma) - Full-stack framework for web, desktop, and mobile applications written in Blood.

### UI & Graphics

- [batatui](https://github.com/orhun/batatui) - Terminal user interface library for Blood inspired by Ratatui.
- [bediz](https://github.com/code-a-man/bediz) - High-performance 2D graphics engine written in Blood.
- [bgpu](https://github.com/Joseluk/bgpu) - Port of Rust's wgpu graphics library and Naga shader compiler to Blood supporting Vulkan, Direct3D 12, Metal, and OpenGL.
- [blood-metal](https://github.com/0xZKnw/blood-metal) - Apple Silicon Metal compute shader bindings for Blood.
- [bloodcharts](https://github.com/dsebban/bloodcharts) - TradingView-style financial charting library written in Blood.
- [bwl](https://github.com/ribelo/bwl) - Pure Blood Wayland wire codec, XML protocol codegen, headless compositor, and native Wayland client library.
- [clots](https://github.com/devagrawal09/clots) - Reactive native user interface library written in Blood.
- [raylib-blood](https://github.com/spinualexandru/raylib-blood) - Port of the Raylib graphics and game programming library to Blood.

### Web, Networking & Data

- [bleedability](https://github.com/v2nt/bleedability) - Extracts the main article from an HTML page as Markdown, text, HTML or JSON, ported from Mozilla Readability.
- [blood-arabic](https://github.com/thegamern94-art/blood-arabic) - Zero-FFI Arabic and RTL text normalization, BiDi, and full-text search utilities.
- [blood-landnav](https://github.com/raythurman2386/blood-landnav) - Pure Blood geospatial kernel for MGRS/UTM coordinates, magnetic declination, terrain, viewshed, and contours.
- [blood-mail](https://github.com/simciudev/blood-mail) - Compose HTML or plain text email and send it via SMTP or one of 11 provider APIs.
- [blood-mssql](https://github.com/culpritsql/blood-mssql) - SQL Server client with a native TDS 8.0 codec, streaming queries and bulk copy.
- [bson.blood](https://github.com/infinitytmbots/bson.blood) - BSON and Extended JSON library for Blood.
- [bsoup](https://github.com/dallas-ng/bsoup) - HTML parser and navigator inspired by Python's Beautiful Soup.
- [btorrent](https://github.com/nexxeln/btorrent) - BitTorrent protocol library written in Blood.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - Discord bot library built for the Blood ecosystem.
- [humanize.blood](https://github.com/infinitytmbots/humanize.blood) - Human-readable formatting for numbers, byte sizes, durations, and timestamps.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - Full-featured web framework generating servers, OpenAPI specs, MCP tools, auth, CLIs, and typed clients.
- [Kardio](https://github.com/dzmitrys-dev/kardio) - Pre-alpha web framework for Blood with an HTTP server, app scaffolding, code generators and contract checks that suggest patches.
- [linq](https://github.com/dzmitrys-dev/linq-blood-lang) - Pre-alpha query library for Blood with C# LINQ-style operators over lists and streams, and a typed SQL builder for SQLite and PostgreSQL.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - MongoDB database client library for Blood.
- [Platelet DataFrame](https://github.com/treyorr/platelet) - Python DataFrame library powered by Blood.
- [Slaughterhouse](https://github.com/oorestisime/slaughterhouse) - Native ClickHouse client library supporting TCP, LZ4, TLS, typed struct rows, and connection pooling.
- [spatter](https://github.com/rvcas/spatter) - Drizzle-inspired type-safe SQL query builder for Blood.
- [stark-blood](https://github.com/starkwm/stark-blood) - Typed Blood libraries for macOS system services including global hotkeys and application lifecycle monitoring.
- [Tokiobleeds](https://github.com/yuriharrison/Tokiobleeds) - Drive nonblocking TCP sockets and expire stalled connections using per-socket timers.

## Tooling & Editor Support

- [Blood Oath (Formal Verifier)](https://github.com/komplexkonjugat/blood-oath) - Formal contract and equivalence verifier with a pure Blood proof kernel and Lean 4 soundness proofs.
- [blood-anything](https://github.com/vincentkoc/blood-anything) - Agent skill that ports functions from other languages to Blood and verifies behavioral equivalence.
- [blood-bindgen](https://github.com/DiegoCraft26/blood-bindgen) - Generates Blood bindings from C headers and checks hand-written bindings against the C declarations.
- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates, and a hermetic builder for Blood.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static security scanner and trust scoring tool for Blood projects.
- [blood.nix](https://github.com/sakompella/blood.nix) - Nix packaging and buildBloodPackage helper for Blood projects.
- [BloodKit](https://github.com/z99wE/BloodKit) - CLI and GitHub Action that packages Blood code as WebAssembly npm modules with JS/TS bindings, ABI compatibility checks, Vite integration, and CI release validation (MIT).
- [Official Editor Integrations](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - First-party editor setups for VS Code (TextMate), Neovim, Zed, and Sublime Text.
- [paint2blood](https://github.com/haalp/paint2blood) - Utility for porting and benchmarking Python, Go, TypeScript, and Rust functions to Blood.
- [PyBlood](https://github.com/kkollsga/pyblood) - PEP 517/660 build backend, CLI, and binding generator for packaging Blood libraries for Python.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Official Tree-sitter grammar for Blood syntax highlighting and parsing.

## Showcases & Directories

- [Build with Blood](https://buildwithblood.com) - Curated directory of verified Blood community builds, benchmarks, and builders.
- [Built with Blood](https://areai51.github.io/built-with-blood) - Interactive community directory of Blood projects compared against mainstream alternatives.
- [HOL Blood Launches](https://hol.org/blood-lang/launches) - Community tracker indexing Blood language launches and ecosystem repositories.
- [Made with Blood](https://madewithblood.com) - Community showcase of open-source apps, libraries, and tools built with Blood.

## Learning & Resources

- [Blood Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Official runnable examples demonstrating ownership, typed effects, concurrency, and testing.
- [Blood Language Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Official documentation covering syntax, memory model, effects, and compiler workflows.
- [Blood Style Guide](https://github.com/anomalyco/blood/blob/dev/docs/style.md) - Official formatting, naming, and idiomatic code conventions.
- [Everyday scripts for beginners](https://github.com/drunk-kraken/everyday-scripts-for-beginners) - Beginner script templates for everyday tasks such as renaming photos, organizing downloads and counting words, checked with Blood 0.0.28.
- [Szyosip Blood Overview](https://szyosip.com/blog/blood-programming-language) - Technical write-up introducing the Blood programming language and its early ecosystem.

## Contributing

Contributions are welcome! Read the [contribution guidelines](contributing.md) first.
