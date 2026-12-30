# `wxm0394@github:~$`

```
\$ whoami
wxm0394 :: systems & AI infra engineer · indie game / RE tinkerer · Warband modder

\$ ls ./domains
featured/  ai-infra/  systems/  indie-games/  warband-mods/  finance/

```

> Public repositories only. `own` = authored here, `active-fork` = actively maintained / modernized fork, `fork` = forked for study / reference.

## `[00] featured/`

| repo | type | stack | highlights | 
| ----- | ----- | ----- | ----- | 
| [Switchyard](https://github.com/wxm0394/Switchyard) | own | Go / React | AI compute gateway with MAB adaptive routing, Anthropic/Gemini protocol translation, and Streamable HTTP MCP Gateway (MIT) | 
| [Roo-Code](https://github.com/wxm0394/Roo-Code) | active-fork | TypeScript | Hardened maintenance fork (`v3.53.0-hardened.5`) with P0/P1 execution & path-traversal fixes, dependency upgrades, and automated cloud VSIX builds | 
| [barrier](https://github.com/wxm0394/barrier) | active-fork | C++ | Modernized KVM fork (`v2.6.2`) focused on core mouse/keyboard/clipboard stability, TLS hardening, and Wayland/macOS recovery | 
| [Genpei-Gassen-RE](https://github.com/wxm0394/Genpei-Gassen-RE) | active-fork | C11 / SDL2 | 100% 1:1 reverse-engineering & native C11/SDL2 port of *Genpei Gassen* (2,118/2,118 functions across 27 modules, VM38CD Oracle verified) | 
| [Malazan](https://github.com/wxm0394/Malazan) | own | C++20 / Vulkan / SDL3 | Cross-platform C++20/Vulkan 1.2 (+ MoltenVK) 3D FP-ARPG & SDL3 tactical engine with HDR PBR, GPU compute particles, and atomic v2 save/load | 
| [TPoSnC](https://github.com/wxm0394/TPoSnC) | own | C# / Godot 4 | *The Poise of Specie and Coin* — headless CoreSim + Godot 4 6-port historical monetary & maritime trade simulation (`v1.1.0`, 153/153 tests) | 
| [SnS_remake](https://github.com/wxm0394/SnS_remake) | own | Python | *Solid & Shade Remake* total-conversion lab for Mount & Blade: Warband on native Linux with 5-layer validator | 
| [warband-mod-1815](https://github.com/wxm0394/warband-mod-1815) | own | Python | 1815 Hundred Days Napoleonic Warband mod with Vauban star-fort BRF fixes, P0 CI pipeline, and troop/gear overhaul | 

## `[01] ai-infra/`

### `ai-infra/authored & active`

| repo | type | description | 
| ----- | ----- | ----- | 
| [Switchyard](https://github.com/wxm0394/Switchyard) | own | AI compute gateway with MAB adaptive routing, reasoning budget controls, and MCP Gateway (Go / React, MIT) | 
| [Roo-Code](https://github.com/wxm0394/Roo-Code) | active-fork | Hardened maintenance fork (`v3.53.0-hardened.5`) with P0/P1 security fixes, CodeQL/QA green CI, and cloud VSIX release pipeline (TypeScript) | 
| [Switchyard-Cost](https://github.com/wxm0394/Switchyard-Cost) | own | Cost tracking and pricing module for Switchyard (TypeScript) | 
| [gemlatch](https://github.com/wxm0394/gemlatch) | active-fork | Rust MCP bridge turning Gemini Web into a local coding agent / subagent with CDP hardening, auto-failover, and stall fast-fail | 
| [fleet-management](https://github.com/wxm0394/fleet-management) | own | Self-hosted node, tunnel & Caddy incremental sync management plane (`v1.4.0`, Go, MIT) | 
| [Farwarden](https://github.com/wxm0394/Farwarden) | own | Remote device management agent system (Rust / Go) | 
| [WoolRadar](https://github.com/wxm0394/WoolRadar) | own | Multi-source freebie & free-LLM quota radar with key-pinned probe evidence, GitHub Pages, and VPS backend (TypeScript) | 
| [free-tier-probe](https://github.com/wxm0394/free-tier-probe) | own | Free-tier compute probe and status monitor (TypeScript) | 
| [Multi-Armed-Bandit](https://github.com/wxm0394/Multi-Armed-Bandit) | own | Multi-armed bandit routing experiments (Go) | 
| [AlphaTile](https://github.com/wxm0394/AlphaTile) | own | Android Match-3 automation bot with ONNX tile classifier, 2-ply gravity/cascade solver, and LAN HTTP wireless bridge (Python) | 

<details>
<summary><code>ai-infra/reference-forks</code> — AI gateways, agent bridges, skills & free-tier trackers (39 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [gemini-app2api](https://github.com/wxm0394/gemini-app2api) | fork | Zero-dependency native Gemini App HTTP/2 gateway, Antigravity plugin, MCP server & CLI | 
| [Skills](https://github.com/wxm0394/Skills) | fork | Agent skills for designers and builders using Codex, Claude, Cursor, and other AI coding agents | 
| [Skill2Env](https://github.com/wxm0394/Skill2Env) | fork | Reinforcing agents with collective skills | 
| [AI-Horde](https://github.com/wxm0394/AI-Horde) | fork | Crowdsourced distributed cluster for AI art and text generation | 
| [GemBridge](https://github.com/wxm0394/GemBridge) | fork | Bridge cloud AI clients (Gemini Web, Claude Web) to local repos over HTTPS / Remote MCP | 
| [MCP-SuperAssistant-G](https://github.com/wxm0394/MCP-SuperAssistant-G) | fork | Turn Gemini Web & Google AI Studio into a local coding agent via MCP | 
| [agx](https://github.com/wxm0394/agx) | fork | Bridge Gemini Web Agent to extend Antigravity & Gemini quota | 
| [gemini-desktop-linux](https://github.com/wxm0394/gemini-desktop-linux) | fork | Unofficial Linux x86_64 port of the Gemini desktop app | 
| [gemini-api-cli](https://github.com/wxm0394/gemini-api-cli) | fork | Experimental CLI for the Gemini API | 
| [freellmapi](https://github.com/wxm0394/freellmapi) | fork | One `/v1` endpoint over free LLM providers with routing and failover | 
| [Agent2API](https://github.com/wxm0394/Agent2API) | fork | Local AI routing gateway with unified OpenAI / Anthropic APIs | 
| [dsh-our-free-model](https://github.com/wxm0394/dsh-our-free-model) | fork | Plugin for `dsh`: free access to frontier models | 
| [dsh-purge](https://github.com/wxm0394/dsh-purge) | fork | Mirror of an upstream DeepSeek harness repo | 
| [freebie-radar](https://github.com/wxm0394/freebie-radar) | fork | Freebie aggregator with AI filtering and Telegram push | 
| [PerkRadar](https://github.com/wxm0394/PerkRadar) | fork | Self-hosted deals aggregator | 
| [free-llm-intel](https://github.com/wxm0394/free-llm-intel) | fork | Daily AI-vendor news RSS and free-tier tracker | 
| [free-for-dev](https://github.com/wxm0394/free-for-dev) | fork | SaaS, PaaS and IaaS offerings with free tiers for devops and infradev | 
| [Wool](https://github.com/wxm0394/Wool) | fork | Freebie / deals tracking reference | 
| [langgraph](https://github.com/wxm0394/langgraph) | fork | Build resilient agents | 
| [agentrun](https://github.com/wxm0394/agentrun) | fork | Durable execution and control plane for agents | 
| [Orbital](https://github.com/wxm0394/Orbital) | fork | Context is yours. Agents are replaceable | 
| [loopx](https://github.com/wxm0394/loopx) | fork | Control plane for 24/7 always-on agents | 
| [magpie](https://github.com/wxm0394/magpie) | fork | Switch models per coding agent from the menu bar | 
| [open-webui](https://github.com/wxm0394/open-webui) | fork | AI interface for Ollama / OpenAI API | 
| [Vane](https://github.com/wxm0394/Vane) | fork | AI-powered answering engine | 
| [Mika](https://github.com/wxm0394/Mika) | fork | On-device Android AI agent | 
| [MuseLink](https://github.com/wxm0394/MuseLink) | fork | Connect Muse to authorized Windows files and sandboxed local commands via tunnels | 
| [Agent-Reach](https://github.com/wxm0394/Agent-Reach) | fork | CLI for AI agents to search and read social and video platforms with zero API fees | 
| [agent-deploy-memory-muse](https://github.com/wxm0394/agent-deploy-memory-muse) | fork | Agent memory notes on deploying encrypted nodes without a card | 
| [book-to-skill](https://github.com/wxm0394/book-to-skill) | fork | Turn a technical book PDF into a Claude Code skill | 
| [blender-skills](https://github.com/wxm0394/blender-skills) | fork | Blender skills for coding agents | 
| [lemo-opuscar](https://github.com/wxm0394/lemo-opuscar) | fork | Film styles made in code for Claude Code | 
| [plugins](https://github.com/wxm0394/plugins) | fork | Cursor plugin specification and official plugins | 
| [fast-anything](https://github.com/wxm0394/fast-anything) | fork | Profile slow Python / Node / Ruby code and port hot functions with a coding agent | 
| [llm.asm](https://github.com/wxm0394/llm.asm) | fork | Qwen3-0.6B inference, bare-metal OS and Mini-GPT trainer in pure x86-64 NASM assembly | 
| [heretic](https://github.com/wxm0394/heretic) | fork | Training-free language model modification | 
| [LibreTranslate](https://github.com/wxm0394/LibreTranslate) | fork | Self-hosted machine translation API | 
| [translate-book](https://github.com/wxm0394/translate-book) | fork | Agent skill: translate whole books with parallel subagents | 
| [wenyi](https://github.com/wxm0394/wenyi) | fork | Literature translation | 

</details>

## `[02] systems/`

### `systems/active`

| repo | type | description | 
| ----- | ----- | ----- | 
| [barrier](https://github.com/wxm0394/barrier) | active-fork | Modernized open-source KVM (`v2.6.2`): TLS accept hardening, Wayland disconnect recovery, Linux `PDEATHSIG`, clipboard retry (C++) | 
| [Yomir](https://github.com/wxm0394/Yomir) | active-fork | Classical Chinese (漢文白文) to Japanese *kakikudashi* (書き下し文) conversion Web MVP (Python) | 
| [east-asia-maritime-library](https://github.com/wxm0394/east-asia-maritime-library) | own | Digital library for modern East Asian maritime history built on Docusaurus | 

<details>
<summary><code>systems/reference-forks</code> — security, networking & Linux utilities (24 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [apksim](https://github.com/wxm0394/apksim) | fork | Run Android APKs and UI tests in Docker CI as one process with no emulator | 
| [tailcat](https://github.com/wxm0394/tailcat) | fork | `netcat` over Tailscale's data plane | 
| [1Panel](https://github.com/wxm0394/1Panel) | fork | Linux server management panel | 
| [wireguard-install](https://github.com/wxm0394/wireguard-install) | fork | WireGuard VPN server installer | 
| [hysteria2](https://github.com/wxm0394/hysteria2) | fork | Hysteria2 one-click installer | 
| [zapret](https://github.com/wxm0394/zapret) | fork | Multi-platform DPI bypass | 
| [fq-book](https://github.com/wxm0394/fq-book) | fork | Book on proxies, tunnels and VPN internals | 
| [node-Tais](https://github.com/wxm0394/node-Tais) | fork | Serverless dual-protocol Node proxy tool | 
| [nodejs-argo](https://github.com/wxm0394/nodejs-argo) | fork | Argo tunnel deployment tool for PaaS platforms | 
| [CloakBrowser](https://github.com/wxm0394/CloakBrowser) | fork | Stealth Chromium with source-level fingerprint patches for Playwright | 
| [awesome-cloudflare-selfhosted](https://github.com/wxm0394/awesome-cloudflare-selfhosted) | fork | Open-source apps that replace SaaS on Cloudflare | 
| [awesome-telegram](https://github.com/wxm0394/awesome-telegram) | fork | Curated Telegram channels, groups and bots | 
| [airgorah](https://github.com/wxm0394/airgorah) | fork | WiFi security auditing | 
| [awesome-osint-arsenal](https://github.com/wxm0394/awesome-osint-arsenal) | fork | OSINT and recon toolkit, 100+ tools with installer | 
| [robin](https://github.com/wxm0394/robin) | fork | AI-powered dark web OSINT tool | 
| [Pentest-Swarm-AI](https://github.com/wxm0394/Pentest-Swarm-AI) | fork | Autonomous pentesting with a swarm of AI agents | 
| [pentagi](https://github.com/wxm0394/pentagi) | fork | Autonomous AI pentesting agents | 
| [sapper-v2](https://github.com/wxm0394/sapper-v2) | fork | Autonomous AI pentest legion | 
| [ARTEX](https://github.com/wxm0394/ARTEX) | fork | AI autonomous penetration testing system | 
| [antifox](https://github.com/wxm0394/antifox) | fork | Multi-agent pentest platform (derived from ARTEX) | 
| [scopeweaver](https://github.com/wxm0394/scopeweaver) | fork | English / Korean localization of ARTEX | 
| [Cairn](https://github.com/wxm0394/Cairn) | fork | AI state-space search engine | 
| [rea](https://github.com/wxm0394/rea) | fork | Reverse engineer anything with agents | 
| [craft-anything](https://github.com/wxm0394/craft-anything) | fork | Understand how software works, then craft your own | 

</details>

## `[03] indie-games/`

### `indie-games/authored & active`

| repo | type | description | 
| ----- | ----- | ----- | 
| [Genpei-Gassen-RE](https://github.com/wxm0394/Genpei-Gassen-RE) | active-fork | 100% 1:1 native C11/SDL2 port & 38CD P-Code VM reverse-engineering of *Genpei Gassen* (2,118/2,118 functions, 27 modules, JIS.FNT bilingual UI) | 
| [Malazan](https://github.com/wxm0394/Malazan) | own | Cross-platform C++20/Vulkan 1.2 (+ MoltenVK) 3D FP-ARPG & SDL3 tactical engine with HDR PBR, GPU magic particles, and atomic v2 save/load | 
| [TPoSnC](https://github.com/wxm0394/TPoSnC) | own | *The Poise of Specie and Coin* — Godot 4 + C# headless historical monetary & 6-port maritime trade vertical slice (`v1.1.0`, 153/153 tests) | 
| [CyberSim](https://github.com/wxm0394/CyberSim) | own | *dead-air* web simulation with cloud accounts, recovery codes & backup export (TypeScript) | 
| [Esugoroku](https://github.com/wxm0394/Esugoroku) | own | 3D *E-sugoroku* board game with WebP ukiyo-e assets, DoF & seasonal particles (JavaScript) | 
| [postal2](https://github.com/wxm0394/postal2) | active-fork | UnrealScript static audit, lint hardening & UCC compile experiments | 

<details>
<summary><code>indie-games/reference-forks</code> — 3D pipelines, VFX, recompilation & gamedev skills (19 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [physika](https://github.com/wxm0394/physika) | fork | Physics engine for AI agents — rigid bodies, fracture, cloth & liquid baking for Blender / Python | 
| [godogen](https://github.com/wxm0394/godogen) | fork | Agent skills for Godot, Bevy, Babylon.js, Three.js & game asset pipelines | 
| [mcp-for-blender](https://github.com/wxm0394/mcp-for-blender) | fork | Community MCP server & addon to control Blender 3D from LLMs | 
| [sand3d](https://github.com/wxm0394/sand3d) | fork | Parametric 3D modeling in Python built for LLMs | 
| [TsubuNova](https://github.com/wxm0394/TsubuNova) | fork | Browser-based offline 3D particle & shader VFX editor with Godot/Unity/Unreal export | 
| [Matsynth](https://github.com/wxm0394/Matsynth) | fork | Procedural PBR materials synthesized from math in Rust | 
| [GEEvo-game-economies](https://github.com/wxm0394/GEEvo-game-economies) | fork | Game economy generation and balancing using evolutionary algorithms | 
| [game-character-database](https://github.com/wxm0394/game-character-database) | fork | 2,375 original rigged & animated 3D GLB game characters for people and coding agents | 
| [ohmygame](https://github.com/wxm0394/ohmygame) | fork | Open-source BYOK AI one-person game studio | 
| [blender-anything](https://github.com/wxm0394/blender-anything) | fork | Film a real-world space on a phone and reconstruct it to scale in Blender | 
| [sleepy-character-lab](https://github.com/wxm0394/sleepy-character-lab) | fork | Local-first character design studio for DeepSeek Harness | 
| [makehuman](https://github.com/wxm0394/makehuman) | fork | Open-source 3D humanoid creation tool | 
| [OpenCE](https://github.com/wxm0394/OpenCE) | fork | *Halo: Combat Evolved* port to Windows, Linux and Android | 
| [totk-pc-recomp](https://github.com/wxm0394/totk-pc-recomp) | fork | Static recompilation of a console game to native PC | 
| [GameFactory-3A](https://github.com/wxm0394/GameFactory-3A) | fork | 3A game-generation skill and asset framework | 
| [awesome-gamedev-agent-skills](https://github.com/wxm0394/awesome-gamedev-agent-skills) | fork | 74 game-dev skills for AI coding agents | 
| [E-Sugoroku](https://github.com/wxm0394/E-Sugoroku) | fork | Sugoroku board game reference | 
| [Ban-Sugoroku](https://github.com/wxm0394/Ban-Sugoroku) | fork | HTML5 board game, Japanese history | 
| [HowToLiveBetter](https://github.com/wxm0394/HowToLiveBetter) | fork | Evidence-based life guide | 

</details>

## `[04] warband-mods/`

### `warband-mods/authored`

| repo | type | description | 
| ----- | ----- | ----- | 
| [SnS_remake](https://github.com/wxm0394/SnS_remake) | own | *Solid & Shade Remake* total-conversion lab for native Linux Warband (Tulga siege AI, firearm balance, 5-layer validator) | 
| [warband-mod-1815](https://github.com/wxm0394/warband-mod-1815) | own | 1815 Hundred Days Napoleonic Warband mod (Vauban star forts, NWE gear & troop overhaul, hardened P0 CI pipeline) | 
| [Yakuza](https://github.com/wxm0394/Yakuza) | own | *Gang of Nishinariku* 1993 Osaka Warband mod (840m Kanjo Loop, motorpool/driving systems, 5-layer validator & CI drift gate) | 
| [Crimson-Advent-Pestilence-The-Rift](https://github.com/wxm0394/Crimson-Advent-Pestilence-The-Rift) | own | 14-kingdom Cataclysm Warband 1.174 3-in-1 overhaul & Linux port (`Merged_Mod_1174`) | 
| [Meio1493](https://github.com/wxm0394/Meio1493) | own | 1493 Meio-era Sengoku Warband mod source & engineering pipeline (Python) | 
| [GangsOfSinCity](https://github.com/wxm0394/GangsOfSinCity) | own | 1993 Osaka Warband mod with full Simplified Chinese localization (`languages/cns`) and unified JA+CNS CJK font atlas | 
| [1866-Ultimate-WB](https://github.com/wxm0394/1866-Ultimate-WB) | own | 1866 Western frontier expansion (4 new kingdoms, 142+ active settlements, 7-layer validator & CNS translations) | 
| [Alexander_WB](https://github.com/wxm0394/Alexander_WB) | own | Alexander the Great Warband mod with 0 A.D. 3D scene-prop conversion pipeline | 
| [Warband-Modding-Workspace](https://github.com/wxm0394/Warband-Modding-Workspace) | own | PyQt5 Warband 3D scene/BRF modding workspace with zero-dep software 3D renderer & PyOpenGL bundling | 
| [SnS_ModuleSystem](https://github.com/wxm0394/SnS_ModuleSystem) | own | *Solid & Shade* Module System source (Python) | 
| [Floris-Dev-Suite-2.55](https://github.com/wxm0394/Floris-Dev-Suite-2.55) | own | Floris Expanded Mod Pack 2.55 development suite & Module System source (Python) | 
| [warband-linux-shader-fix](https://github.com/wxm0394/warband-linux-shader-fix) | own | Linux shader fix for native Mount & Blade: Warband | 
| [mb-wfas-linux](https://github.com/wxm0394/mb-wfas-linux) | own | Mount & Blade: With Fire & Sword on native Linux | 
| [Carpathian-SolidnShade](https://github.com/wxm0394/Carpathian-SolidnShade) | own | Carpathian Solid & Shade mod project | 
| [RustTheWheel](https://github.com/wxm0394/RustTheWheel) | own | Warband mod project | 

<details>
<summary><code>warband-mods/reference-forks</code> — multiplayer, Bannerlord & reference mods (5 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [Bannerlord.ReferenceAssemblies](https://github.com/wxm0394/Bannerlord.ReferenceAssemblies) | fork | Steam reference assemblies for headless Bannerlord mod compilation | 
| [bannerlord-1.4.6](https://github.com/wxm0394/bannerlord-1.4.6) | fork | Mount & Blade II: Bannerlord 1.4.6 reference | 
| [WarbandTogether](https://github.com/wxm0394/WarbandTogether) | fork | Cooperative multiplayer campaign mod for Warband (WSE2) | 
| [tldmod](https://github.com/wxm0394/tldmod) | fork | *The Last Days of the Third Age*, Mount & Blade mod | 
| [BetweenEmpires](https://github.com/wxm0394/BetweenEmpires) | fork | Warband reference project | 

</details>

## `[05] finance/`

| repo | type | description | 
| ----- | ----- | ----- | 
| [O-Finance](https://github.com/wxm0394/O-Finance) | own | Personal finance & quant/Beancount tooling with private-cloud security hardening (TypeScript) | 
| [daily_stock_analysis](https://github.com/wxm0394/daily_stock_analysis) | fork | LLM-driven A/H-share analyzer | 
| [fava](https://github.com/wxm0394/fava) | fork | Web interface for Beancount | 

```
\$ echo "last updated: 2026-12-30"

```