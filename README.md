# `wxm0394@github:~$`

```console
\$ whoami
wxm0394 :: systems & AI infra engineer · indie game / RE tinkerer · Warband modder

\$ ls ./domains
featured/  ai-infra/  systems/  indie-games/  warband-mods/  finance/
```

> Public repositories only. `own` = authored here, `active-fork` = actively maintained / modernized fork, `fork` = forked for study / reference.

## `[00] featured/`

| repo | type | stack | highlights |
|---|---|---|---|
| [Switchyard](https://github.com/wxm0394/Switchyard) | own | Go / React | AI compute gateway with MAB adaptive routing, Anthropic/Gemini protocol translation, and Streamable HTTP MCP Gateway (MIT) |
| [barrier](https://github.com/wxm0394/barrier) | active-fork | C++ | Modernized KVM fork (`v2.6.2`) focused on core mouse/keyboard/clipboard stability, TLS hardening, and Wayland/macOS recovery |
| [Genpei-Gassen-RE](https://github.com/wxm0394/Genpei-Gassen-RE) | active-fork | C11 / SDL2 | Reverse-engineering & native C11/SDL2 port of *Genpei Gassen* (38CD P-Code VM, cooperative resident loop, native JIS.FNT bilingual UI) |
| [Malazan](https://github.com/wxm0394/Malazan) | own | C++ / SDL3 | Native C++/SDL3 tactical RPG engine with atomic v2 save/load and ASan/UBSan CI |
| [SnS_remake](https://github.com/wxm0394/SnS_remake) | own | Python | *Solid & Shade Remake* total-conversion lab for Mount & Blade: Warband on native Linux with 5-layer validator |
| [warband-mod-1815](https://github.com/wxm0394/warband-mod-1815) | own | Python | 1815 Hundred Days Napoleonic Warband mod with Vauban star-fort BRF fixes and troop/gear overhaul |

## `[01] ai-infra/`

### `ai-infra/authored & active`
| repo | type | description |
|---|---|---|
| [Switchyard](https://github.com/wxm0394/Switchyard) | own | AI compute gateway with MAB adaptive routing, reasoning budget controls, and MCP Gateway (Go / React, MIT) |
| [Switchyard-Cost](https://github.com/wxm0394/Switchyard-Cost) | own | Cost tracking and pricing module for Switchyard (TypeScript) |
| [gemlatch](https://github.com/wxm0394/gemlatch) | active-fork | Rust MCP bridge turning Gemini Web into a local coding agent / subagent with unresponsive-tab self-healing |
| [fleet-management](https://github.com/wxm0394/fleet-management) | own | Self-hosted node, tunnel & Caddy incremental sync management plane (`v1.4.0`, Go, MIT) |
| [Farwarden](https://github.com/wxm0394/Farwarden) | own | Remote device management agent system (Go, pre-alpha scaffold) |
| [WoolRadar](https://github.com/wxm0394/WoolRadar) | own | Multi-source freebie & 88-vendor free-LLM quota radar with GitHub Pages and VPS backend (TypeScript) |
| [free-tier-probe](https://github.com/wxm0394/free-tier-probe) | own | Free-tier compute probe and status monitor (TypeScript) |
| [Multi-Armed-Bandit](https://github.com/wxm0394/Multi-Armed-Bandit) | own | Multi-armed bandit routing experiments (Go) |
| [AlphaTile](https://github.com/wxm0394/AlphaTile) | own | Python experimentation project |

<details>
<summary><code>ai-infra/reference-forks</code> — AI gateways, agent bridges, skills & free-tier trackers (35 repos)</summary>

| repo | type | description |
|---|---|---|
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
|---|---|---|
| [barrier](https://github.com/wxm0394/barrier) | active-fork | Modernized open-source KVM (`v2.6.2`): TLS accept hardening, Wayland disconnect recovery, Linux `PDEATHSIG`, clipboard retry (C++) |
| [Yomir](https://github.com/wxm0394/Yomir) | active-fork | Classical Chinese (漢文白文) to Japanese *kakikudashi* (書き下し文) conversion Web MVP (Python) |
| [east-asia-maritime-library](https://github.com/wxm0394/east-asia-maritime-library) | own | Digital library for modern East Asian maritime history built on Docusaurus |

<details>
<summary><code>systems/reference-forks</code> — security, networking & Linux utilities (23 repos)</summary>

| repo | type | description |
|---|---|---|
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
|---|---|---|
| [Genpei-Gassen-RE](https://github.com/wxm0394/Genpei-Gassen-RE) | active-fork | Native C11/SDL2 port & 38CD P-Code VM reverse-engineering of *Genpei Gassen* with native JIS.FNT bilingual UI |
| [Malazan](https://github.com/wxm0394/Malazan) | own | Native C++/SDL3 tactical RPG engine with atomic v2 save/load and squad mechanics |
| [CyberSim](https://github.com/wxm0394/CyberSim) | own | *dead-air* web simulation with cloud accounts, recovery codes & backup export (TypeScript) |
| [Esugoroku](https://github.com/wxm0394/Esugoroku) | own | 3D *E-sugoroku* board game with WebP ukiyo-e assets, DoF & seasonal particles (JavaScript) |
| [postal2](https://github.com/wxm0394/postal2) | active-fork | UnrealScript static audit, lint hardening & UCC compile experiments |

<details>
<summary><code>indie-games/reference-forks</code> — recompilation, board games & gamedev skills (7 repos)</summary>

| repo | type | description |
|---|---|---|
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
|---|---|---|
| [SnS_remake](https://github.com/wxm0394/SnS_remake) | own | *Solid & Shade Remake* total-conversion lab for native Linux Warband (Tulga siege AI, firearm balance, 5-layer validator) |
| [warband-mod-1815](https://github.com/wxm0394/warband-mod-1815) | own | 1815 Hundred Days Napoleonic Warband mod (Vauban star forts, NWE gear & troop overhaul) |
| [Yakuza](https://github.com/wxm0394/Yakuza) | own | *Gang of Nishinariku* Warband mod (5-tier Nightlife/Real Estate Empire, Underground Arena, `verify_qstr_refs` tooling) |
| [GangsOfSinCity](https://github.com/wxm0394/GangsOfSinCity) | own | 1993 Osaka Warband mod with full Simplified Chinese localization (`languages/cns`) and unified JA+CNS CJK font atlas |
| [1866-Ultimate-WB](https://github.com/wxm0394/1866-Ultimate-WB) | own | 1866 Western frontier expansion (4 new kingdoms, 6 Western towns, 40 settlements & CNS translations) |
| [SnS_ModuleSystem](https://github.com/wxm0394/SnS_ModuleSystem) | own | *Solid & Shade* Module System source (Python) |
| [Floris-Dev-Suite-2.55](https://github.com/wxm0394/Floris-Dev-Suite-2.55) | own | Floris Expanded Mod Pack 2.55 development suite & Module System source (Python) |
| [warband-linux-shader-fix](https://github.com/wxm0394/warband-linux-shader-fix) | own | Linux shader fix for native Mount & Blade: Warband |
| [mb-wfas-linux](https://github.com/wxm0394/mb-wfas-linux) | own | Mount & Blade: With Fire & Sword on native Linux |
| [Warband-Modding-Workspace](https://github.com/wxm0394/Warband-Modding-Workspace) | own | Shared Warband modding tooling and workspace scripts |
| [Carpathian-SolidnShade](https://github.com/wxm0394/Carpathian-SolidnShade) | own | Carpathian Solid & Shade mod project |
| [RustTheWheel](https://github.com/wxm0394/RustTheWheel) | own | Warband mod project |

<details>
<summary><code>warband-mods/reference-forks</code> — multiplayer & reference mods (3 repos)</summary>

| repo | type | description |
|---|---|---|
| [WarbandTogether](https://github.com/wxm0394/WarbandTogether) | fork | Cooperative multiplayer campaign mod for Warband (WSE2) |
| [tldmod](https://github.com/wxm0394/tldmod) | fork | *The Last Days of the Third Age*, Mount & Blade mod |
| [BetweenEmpires](https://github.com/wxm0394/BetweenEmpires) | fork | Warband reference project |

</details>

## `[05] finance/`

| repo | type | description |
|---|---|---|
| [O-Finance](https://github.com/wxm0394/O-Finance) | own | Personal finance & quant/Beancount tooling with private-cloud security hardening (TypeScript) |
| [daily_stock_analysis](https://github.com/wxm0394/daily_stock_analysis) | fork | LLM-driven A/H-share analyzer |
| [fava](https://github.com/wxm0394/fava) | fork | Web interface for Beancount |

```console
\$ echo "last updated: 2026-12-17"
```
