<p align="center"><img src="../assets/hero-animated.svg" alt="YANKYZZ AI — Intelligence, made personal." width="100%"></p>

[Русский](../README.md) · English · [Releases](https://github.com/sasasikin21-create/YANKYZZ-AI/releases) · [Roadmap](ROADMAP.md)

# YANKYZZ AI — Local AI assistant for Windows

YANKYZZ AI is a Windows desktop project for natural conversation, software development, and authorized computer actions. Our goal is to connect a local language model with useful tools, memory, and coordinated agents.

**Version 6.3.1 has passed preliminary testing.** The first public release is approaching; no release date has been announced.

![Product interface concept](../assets/interface-concept.svg)

## What we are building

- Natural conversation, contextual understanding, and task continuity.
- Project-aware coding, file editing, testing, and verification.
- Authorized local file search and application launching.
- Specialist agents and configurable reusable skills.
- Local inference via llama.cpp and compatible GGUF models.
- Offline installation when a compatible model is already available.

![Architecture concept](../assets/architecture.svg)

## Release

**Install. Open. Start using it.** Version 6.3 aims to handle model discovery, hardware configuration and engine startup automatically, with an in-app model download option.

The December 11 preliminary testing report for 6.3.1 records **1091 passed tests, 16 skipped and 1 expected failure** on Linux. Qt 6.12.1 passed 28 interface comparisons and 15 native bridge action checks. A real Qwen3.5-9B Q4_K_M model answered in the application window using llama.cpp on CPU. Independent extraction of the offline Windows x64 installer verified SHA-256 for 6066 files and source correspondence for 173 files. On December 12, the full installer ZIP was restored from four parts and its integrity and checksum verified. GGUF model weights are distributed separately.

Final acceptance on a clean Windows 11 system, Vulkan on GTX 1050 Ti and complex agent workflows remain unverified. These reported test results are not a benchmark of final release performance.

The images illustrate intended product direction; they are not screenshots of a verified release.

Follow [Releases](https://github.com/sasasikin21-create/YANKYZZ-AI/releases) for distribution. Application source code is not public at this stage.

**YANKYZZ STUDIO**
