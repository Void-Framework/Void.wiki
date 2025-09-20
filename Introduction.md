# RedstoneFlux Wiki — Introduction

Welcome to RedstoneFlux, a modern, Kotlin-first energy system for Minecraft servers. RedstoneFlux provides a universal abstraction for storing, transporting, and consuming “energy” across items, blocks, and networks—built for performance, clarity, and extensibility.

Whether you’re an admin configuring gameplay or a developer integrating energy mechanics into your plugin, this wiki will guide you through concepts, setup, and best practices.

---

## What is RedstoneFlux?

RedstoneFlux is a server-side library and plugin that standardizes how “energy” is handled in the Bukkit/Paper/Folia ecosystem:

- A universal energy API for plugins to share a common language.
- Chunk-aware networks that move and manage energy efficiently.
- Extensible mechanics for items and blocks to produce, store, or consume energy.
- Designed for modern servers and concurrency models.

---

## Why use it?

- Performance-first: Optimized scheduling and network management for active servers.
- Developer-friendly: Clean APIs and Kotlin DSLs reduce boilerplate and complexity.
- Modular by design: Swap or extend energy types, mechanics, and behaviors without rewriting your plugin.
- Future-proof: Built to support modern server distributions and evolving plugin ecosystems.

---

## Core Concepts

- Energy Types: Define categories of energy (e.g., “Power”, “Steam”). Items and networks can be typed.
- Networks: Logical graphs that move energy between sources, buffers, and sinks. Networks are chunk-aware for safety and performance.
- Mechanics: Behaviors attached to items/blocks (e.g., generators, batteries, consumers) controlling how they interact with energy.
- Persistence: Energy state and mechanics can be serialized in item metadata and chunk data, making systems robust across reloads and restarts.

---

## What can I do with it?

- As a server admin:
  - Use built-in commands to inspect, manage, and debug energy networks.
  - Configure mechanics and energy types supplied by plugins integrated with RedstoneFlux.
  - Monitor performance and stability of your energy ecosystem.

- As a developer:
  - Hook into a stable Energy API and Energy Manager service via your plugin.
  - Define new mechanics, energy types, or network participants with minimal boilerplate.
  - Interoperate with other energy-aware plugins without tight coupling.

---

## Compatibility

- Server: Paper or Folia (modern Minecraft versions)
- Language & Tooling: Kotlin-first design; supports Java/Kotlin plugins
- Ecosystem: Intended to be used as a shared service other plugins can depend on

Refer to the project README for the latest version and installation via JitPack.

---

## Quick Start

- For server admins:
  1. Install the RedstoneFlux plugin on your Paper/Folia server.
  2. Start the server; RedstoneFlux initializes its energy managers and begins tracking networks.
  3. Use in-game help to discover commands:
     - Use "/energy-admin" alongside it's available subcommands.
  4. Add compatible plugins that provide energy-enabled items or mechanics.

- For developers:
  1. Add RedstoneFlux as a dependency (see README for JitPack setup).
  2. On plugin startup, obtain services for the Energy API and Manager via the server’s service registry.
  3. Register your own energy mechanics, types, or network participants, and leverage provided scheduling and persistence.

---

## Commands Overview

RedstoneFlux includes a root command (“/energy-admin”), with subcommands for inspecting and managing networks, and for debugging. Use tab-completion to see the available sub-commands.

Typical categories you may find:
- Network management (delete, deleteAll, list, show)
- Administration (reload)

---

## Observability & Maintenance

- Automatic network updates: Energy networks are updated continuously and safely across chunks.
- Periodic persistence: Networks are saved at regular intervals to prevent data loss.
- Cleanup routines: Stale or orphaned networks are pruned automatically to maintain performance.

---

## Roadmap at a Glance

- Stabilized public API and developer docs
- Expanded examples and starter templates
- More integrations and ready-made mechanics
- Extended admin tooling and visualization

For current status and changes, see the project README and releases.

---

## Need Help?

- Browse the rest of this wiki for:
  - Admin guide
  - Developer guide and API usage
  - Mechanics and energy types
  - Custom managers