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
| [Switchyard](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSwitchyard) | own | Go / React | AI compute gateway with MAB adaptive routing, Anthropic/Gemini protocol translation, and Streamable HTTP MCP Gateway (MIT) | 
| [Roo-Code](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FRoo-Code) | active-fork | TypeScript | Hardened maintenance fork (`v3.53.0-hardened.5`) with P0/P1 execution & path-traversal fixes, dependency upgrades, and automated cloud VSIX builds | 
| [barrier](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fbarrier) | active-fork | C++ | Modernized KVM fork (`v2.6.2`) focused on core mouse/keyboard/clipboard stability, TLS hardening, and Wayland/macOS recovery | 
| [Genpei-Gassen-RE](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FGenpei-Gassen-RE) | active-fork | C11 / SDL2 | 100% 1:1 reverse-engineering & native C11/SDL2 port of *Genpei Gassen* (2,118/2,118 functions across 27 modules, VM38CD Oracle verified) | 
| [Malazan](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMalazan) | own | C++20 / Vulkan / SDL3 | Cross-platform C++20/Vulkan 1.2 (+ MoltenVK) 3D FP-ARPG & SDL3 tactical engine with HDR PBR, GPU compute particles, and atomic v2 save/load | 
| [TPoSnC](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FTPoSnC) | own | C# / Godot 4 | *The Poise of Specie and Coin* — headless CoreSim + Godot 4 6-port historical monetary & maritime trade simulation (`v1.1.0`, 153/153 tests) | 
| [SnS_remake](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSnS_remake) | own | Python | *Solid & Shade Remake* total-conversion lab for Mount & Blade: Warband on native Linux with 5-layer validator | 
| [warband-mod-1815](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fwarband-mod-1815) | own | Python | 1815 Hundred Days Napoleonic Warband mod with Vauban star-fort BRF fixes, P0 CI pipeline, and troop/gear overhaul | 

## `[01] ai-infra/`

### `ai-infra/authored & active`

| repo | type | description | 
| ----- | ----- | ----- | 
| [Switchyard](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSwitchyard) | own | AI compute gateway with MAB adaptive routing, reasoning budget controls, and MCP Gateway (Go / React, MIT) | 
| [Roo-Code](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FRoo-Code) | active-fork | Hardened maintenance fork (`v3.53.0-hardened.5`) with P0/P1 security fixes, CodeQL/QA green CI, and cloud VSIX release pipeline (TypeScript) | 
| [Switchyard-Cost](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSwitchyard-Cost) | own | Cost tracking and pricing module for Switchyard (TypeScript) | 
| [gemlatch](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fgemlatch) | active-fork | Rust MCP bridge turning Gemini Web into a local coding agent / subagent with CDP hardening, auto-failover, and stall fast-fail | 
| [fleet-management](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffleet-management) | own | Self-hosted node, tunnel & Caddy incremental sync management plane (`v1.4.0`, Go, MIT) | 
| [Farwarden](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FFarwarden) | own | Remote device management agent system (Rust / Go) | 
| [WoolRadar](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FWoolRadar) | own | Multi-source freebie & free-LLM quota radar with key-pinned probe evidence, GitHub Pages, and VPS backend (TypeScript) | 
| [free-tier-probe](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffree-tier-probe) | own | Free-tier compute probe and status monitor (TypeScript) | 
| [Multi-Armed-Bandit](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMulti-Armed-Bandit) | own | Multi-armed bandit routing experiments (Go) | 
| [AlphaTile](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FAlphaTile) | own | Android Match-3 automation bot with ONNX tile classifier, 2-ply gravity/cascade solver, and LAN HTTP wireless bridge (Python) | 

<details>
<summary><code>ai-infra/reference-forks</code> — AI gateways, agent bridges, skills & free-tier trackers (39 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [gemini-app2api](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fgemini-app2api) | fork | Zero-dependency native Gemini App HTTP/2 gateway, Antigravity plugin, MCP server & CLI | 
| [Skills](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSkills) | fork | Agent skills for designers and builders using Codex, Claude, Cursor, and other AI coding agents | 
| [Skill2Env](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSkill2Env) | fork | Reinforcing agents with collective skills | 
| [AI-Horde](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FAI-Horde) | fork | Crowdsourced distributed cluster for AI art and text generation | 
| [GemBridge](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FGemBridge) | fork | Bridge cloud AI clients (Gemini Web, Claude Web) to local repos over HTTPS / Remote MCP | 
| [MCP-SuperAssistant-G](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMCP-SuperAssistant-G) | fork | Turn Gemini Web & Google AI Studio into a local coding agent via MCP | 
| [agx](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fagx) | fork | Bridge Gemini Web Agent to extend Antigravity & Gemini quota | 
| [gemini-desktop-linux](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fgemini-desktop-linux) | fork | Unofficial Linux x86_64 port of the Gemini desktop app | 
| [gemini-api-cli](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fgemini-api-cli) | fork | Experimental CLI for the Gemini API | 
| [freellmapi](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffreellmapi) | fork | One `/v1` endpoint over free LLM providers with routing and failover | 
| [Agent2API](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FAgent2API) | fork | Local AI routing gateway with unified OpenAI / Anthropic APIs | 
| [dsh-our-free-model](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fdsh-our-free-model) | fork | Plugin for `dsh`: free access to frontier models | 
| [dsh-purge](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fdsh-purge) | fork | Mirror of an upstream DeepSeek harness repo | 
| [freebie-radar](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffreebie-radar) | fork | Freebie aggregator with AI filtering and Telegram push | 
| [PerkRadar](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FPerkRadar) | fork | Self-hosted deals aggregator | 
| [free-llm-intel](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffree-llm-intel) | fork | Daily AI-vendor news RSS and free-tier tracker | 
| [free-for-dev](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffree-for-dev) | fork | SaaS, PaaS and IaaS offerings with free tiers for devops and infradev | 
| [Wool](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FWool) | fork | Freebie / deals tracking reference | 
| [langgraph](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Flanggraph) | fork | Build resilient agents | 
| [agentrun](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fagentrun) | fork | Durable execution and control plane for agents | 
| [Orbital](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FOrbital) | fork | Context is yours. Agents are replaceable | 
| [loopx](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Floopx) | fork | Control plane for 24/7 always-on agents | 
| [magpie](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fmagpie) | fork | Switch models per coding agent from the menu bar | 
| [open-webui](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fopen-webui) | fork | AI interface for Ollama / OpenAI API | 
| [Vane](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FVane) | fork | AI-powered answering engine | 
| [Mika](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMika) | fork | On-device Android AI agent | 
| [MuseLink](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMuseLink) | fork | Connect Muse to authorized Windows files and sandboxed local commands via tunnels | 
| [Agent-Reach](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FAgent-Reach) | fork | CLI for AI agents to search and read social and video platforms with zero API fees | 
| [agent-deploy-memory-muse](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fagent-deploy-memory-muse) | fork | Agent memory notes on deploying encrypted nodes without a card | 
| [book-to-skill](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fbook-to-skill) | fork | Turn a technical book PDF into a Claude Code skill | 
| [blender-skills](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fblender-skills) | fork | Blender skills for coding agents | 
| [lemo-opuscar](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Flemo-opuscar) | fork | Film styles made in code for Claude Code | 
| [plugins](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fplugins) | fork | Cursor plugin specification and official plugins | 
| [fast-anything](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffast-anything) | fork | Profile slow Python / Node / Ruby code and port hot functions with a coding agent | 
| [llm.asm](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fllm.asm) | fork | Qwen3-0.6B inference, bare-metal OS and Mini-GPT trainer in pure x86-64 NASM assembly | 
| [heretic](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fheretic) | fork | Training-free language model modification | 
| [LibreTranslate](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FLibreTranslate) | fork | Self-hosted machine translation API | 
| [translate-book](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ftranslate-book) | fork | Agent skill: translate whole books with parallel subagents | 
| [wenyi](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fwenyi) | fork | Literature translation | 

</details>

## `[02] systems/`

### `systems/active`

| repo | type | description | 
| ----- | ----- | ----- | 
| [barrier](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fbarrier) | active-fork | Modernized open-source KVM (`v2.6.2`): TLS accept hardening, Wayland disconnect recovery, Linux `PDEATHSIG`, clipboard retry (C++) | 
| [Yomir](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FYomir) | active-fork | Classical Chinese (漢文白文) to Japanese *kakikudashi* (書き下し文) conversion Web MVP (Python) | 
| [east-asia-maritime-library](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Feast-asia-maritime-library) | own | Digital library for modern East Asian maritime history built on Docusaurus | 

<details>
<summary><code>systems/reference-forks</code> — security, networking & Linux utilities (24 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [apksim](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fapksim) | fork | Run Android APKs and UI tests in Docker CI as one process with no emulator | 
| [tailcat](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ftailcat) | fork | `netcat` over Tailscale's data plane | 
| [1Panel](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2F1Panel) | fork | Linux server management panel | 
| [wireguard-install](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fwireguard-install) | fork | WireGuard VPN server installer | 
| [hysteria2](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fhysteria2) | fork | Hysteria2 one-click installer | 
| [zapret](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fzapret) | fork | Multi-platform DPI bypass | 
| [fq-book](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffq-book) | fork | Book on proxies, tunnels and VPN internals | 
| [node-Tais](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fnode-Tais) | fork | Serverless dual-protocol Node proxy tool | 
| [nodejs-argo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fnodejs-argo) | fork | Argo tunnel deployment tool for PaaS platforms | 
| [CloakBrowser](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FCloakBrowser) | fork | Stealth Chromium with source-level fingerprint patches for Playwright | 
| [awesome-cloudflare-selfhosted](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fawesome-cloudflare-selfhosted) | fork | Open-source apps that replace SaaS on Cloudflare | 
| [awesome-telegram](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fawesome-telegram) | fork | Curated Telegram channels, groups and bots | 
| [airgorah](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fairgorah) | fork | WiFi security auditing | 
| [awesome-osint-arsenal](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fawesome-osint-arsenal) | fork | OSINT and recon toolkit, 100+ tools with installer | 
| [robin](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Frobin) | fork | AI-powered dark web OSINT tool | 
| [Pentest-Swarm-AI](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FPentest-Swarm-AI) | fork | Autonomous pentesting with a swarm of AI agents | 
| [pentagi](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fpentagi) | fork | Autonomous AI pentesting agents | 
| [sapper-v2](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fsapper-v2) | fork | Autonomous AI pentest legion | 
| [ARTEX](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FARTEX) | fork | AI autonomous penetration testing system | 
| [antifox](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fantifox) | fork | Multi-agent pentest platform (derived from ARTEX) | 
| [scopeweaver](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fscopeweaver) | fork | English / Korean localization of ARTEX | 
| [Cairn](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FCairn) | fork | AI state-space search engine | 
| [rea](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Frea) | fork | Reverse engineer anything with agents | 
| [craft-anything](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fcraft-anything) | fork | Understand how software works, then craft your own | 

</details>

## `[03] indie-games/`

### `indie-games/authored & active`

| repo | type | description | 
| ----- | ----- | ----- | 
| [Genpei-Gassen-RE](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FGenpei-Gassen-RE) | active-fork | 100% 1:1 native C11/SDL2 port & 38CD P-Code VM reverse-engineering of *Genpei Gassen* (2,118/2,118 functions, 27 modules, JIS.FNT bilingual UI) | 
| [Malazan](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMalazan) | own | Cross-platform C++20/Vulkan 1.2 (+ MoltenVK) 3D FP-ARPG & SDL3 tactical engine with HDR PBR, GPU magic particles, and atomic v2 save/load | 
| [TPoSnC](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FTPoSnC) | own | *The Poise of Specie and Coin* — Godot 4 + C# headless historical monetary & 6-port maritime trade vertical slice (`v1.1.0`, 153/153 tests) | 
| [CyberSim](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FCyberSim) | own | *dead-air* web simulation with cloud accounts, recovery codes & backup export (TypeScript) | 
| [Esugoroku](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FEsugoroku) | own | 3D *E-sugoroku* board game with WebP ukiyo-e assets, DoF & seasonal particles (JavaScript) | 
| [postal2](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fpostal2) | active-fork | UnrealScript static audit, lint hardening & UCC compile experiments | 

<details>
<summary><code>indie-games/reference-forks</code> — 3D pipelines, VFX, recompilation & gamedev skills (19 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [physika](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fphysika) | fork | Physics engine for AI agents — rigid bodies, fracture, cloth & liquid baking for Blender / Python | 
| [godogen](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fgodogen) | fork | Agent skills for Godot, Bevy, Babylon.js, Three.js & game asset pipelines | 
| [mcp-for-blender](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fmcp-for-blender) | fork | Community MCP server & addon to control Blender 3D from LLMs | 
| [sand3d](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fsand3d) | fork | Parametric 3D modeling in Python built for LLMs | 
| [TsubuNova](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FTsubuNova) | fork | Browser-based offline 3D particle & shader VFX editor with Godot/Unity/Unreal export | 
| [Matsynth](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMatsynth) | fork | Procedural PBR materials synthesized from math in Rust | 
| [GEEvo-game-economies](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FGEEvo-game-economies) | fork | Game economy generation and balancing using evolutionary algorithms | 
| [game-character-database](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fgame-character-database) | fork | 2,375 original rigged & animated 3D GLB game characters for people and coding agents | 
| [ohmygame](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fohmygame) | fork | Open-source BYOK AI one-person game studio | 
| [blender-anything](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fblender-anything) | fork | Film a real-world space on a phone and reconstruct it to scale in Blender | 
| [sleepy-character-lab](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fsleepy-character-lab) | fork | Local-first character design studio for DeepSeek Harness | 
| [makehuman](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fmakehuman) | fork | Open-source 3D humanoid creation tool | 
| [OpenCE](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FOpenCE) | fork | *Halo: Combat Evolved* port to Windows, Linux and Android | 
| [totk-pc-recomp](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ftotk-pc-recomp) | fork | Static recompilation of a console game to native PC | 
| [GameFactory-3A](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FGameFactory-3A) | fork | 3A game-generation skill and asset framework | 
| [awesome-gamedev-agent-skills](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fawesome-gamedev-agent-skills) | fork | 74 game-dev skills for AI coding agents | 
| [E-Sugoroku](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FE-Sugoroku) | fork | Sugoroku board game reference | 
| [Ban-Sugoroku](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FBan-Sugoroku) | fork | HTML5 board game, Japanese history | 
| [HowToLiveBetter](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FHowToLiveBetter) | fork | Evidence-based life guide | 

</details>

## `[04] warband-mods/`

### `warband-mods/authored`

| repo | type | description | 
| ----- | ----- | ----- | 
| [SnS_remake](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSnS_remake) | own | *Solid & Shade Remake* total-conversion lab for native Linux Warband (Tulga siege AI, firearm balance, 5-layer validator) | 
| [warband-mod-1815](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fwarband-mod-1815) | own | 1815 Hundred Days Napoleonic Warband mod (Vauban star forts, NWE gear & troop overhaul, hardened P0 CI pipeline) | 
| [Yakuza](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FYakuza) | own | *Gang of Nishinariku* 1993 Osaka Warband mod (840m Kanjo Loop, motorpool/driving systems, 5-layer validator & CI drift gate) | 
| [Crimson-Advent-Pestilence-The-Rift](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FCrimson-Advent-Pestilence-The-Rift) | own | 14-kingdom Cataclysm Warband 1.174 3-in-1 overhaul & Linux port (`Merged_Mod_1174`) | 
| [Meio1493](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FMeio1493) | own | 1493 Meio-era Sengoku Warband mod source & engineering pipeline (Python) | 
| [GangsOfSinCity](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FGangsOfSinCity) | own | 1993 Osaka Warband mod with full Simplified Chinese localization (`languages/cns`) and unified JA+CNS CJK font atlas | 
| [1866-Ultimate-WB](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2F1866-Ultimate-WB) | own | 1866 Western frontier expansion (4 new kingdoms, 142+ active settlements, 7-layer validator & CNS translations) | 
| [Alexander_WB](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FAlexander_WB) | own | Alexander the Great Warband mod with 0 A.D. 3D scene-prop conversion pipeline | 
| [Warband-Modding-Workspace](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FWarband-Modding-Workspace) | own | PyQt5 Warband 3D scene/BRF modding workspace with zero-dep software 3D renderer & PyOpenGL bundling | 
| [SnS_ModuleSystem](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FSnS_ModuleSystem) | own | *Solid & Shade* Module System source (Python) | 
| [Floris-Dev-Suite-2.55](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FFloris-Dev-Suite-2.55) | own | Floris Expanded Mod Pack 2.55 development suite & Module System source (Python) | 
| [warband-linux-shader-fix](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fwarband-linux-shader-fix) | own | Linux shader fix for native Mount & Blade: Warband | 
| [mb-wfas-linux](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fmb-wfas-linux) | own | Mount & Blade: With Fire & Sword on native Linux | 
| [Carpathian-SolidnShade](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FCarpathian-SolidnShade) | own | Carpathian Solid & Shade mod project | 
| [RustTheWheel](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FRustTheWheel) | own | Warband mod project | 

<details>
<summary><code>warband-mods/reference-forks</code> — multiplayer, Bannerlord & reference mods (5 repos)</summary>

| repo | type | description | 
| ----- | ----- | ----- | 
| [Bannerlord.ReferenceAssemblies](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FBannerlord.ReferenceAssemblies) | fork | Steam reference assemblies for headless Bannerlord mod compilation | 
| [bannerlord-1.4.6](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fbannerlord-1.4.6) | fork | Mount & Blade II: Bannerlord 1.4.6 reference | 
| [WarbandTogether](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FWarbandTogether) | fork | Cooperative multiplayer campaign mod for Warband (WSE2) | 
| [tldmod](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ftldmod) | fork | *The Last Days of the Third Age*, Mount & Blade mod | 
| [BetweenEmpires](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FBetweenEmpires) | fork | Warband reference project | 

</details>

## `[05] finance/`

| repo | type | description | 
| ----- | ----- | ----- | 
| [O-Finance](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2FO-Finance) | own | Personal finance & quant/Beancount tooling with private-cloud security hardening (TypeScript) | 
| [daily_stock_analysis](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Fdaily_stock_analysis) | fork | LLM-driven A/H-share analyzer | 
| [fava](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fwxm0394%2Ffava) | fork | Web interface for Beancount | 

```
\$ echo "last updated: 2026-12-30"

```