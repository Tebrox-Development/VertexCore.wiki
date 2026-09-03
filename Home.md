# VertexCore Wiki

VertexCore is a **Paper-only core plugin** that provides shared infrastructure for other plugins.

It is designed for plugin developers who want to avoid duplicated boilerplate code for configuration handling, database access and command execution.

VertexCore is not a gameplay plugin.  
It serves as a reusable technical foundation for multiple dependent plugins.

---

## Current Version

**VertexCore 1.1.0**

### Requirements & Compatibility

- **Java 21 or newer**
- **Paper 1.21.4 or newer**
- Compiled against the **Paper 1.21.4 API**
- Runtime compatibility verified with:
  - Paper 1.21.4 / Java 21
  - Paper 26.2 / Java 25

The same VertexCore JAR is tested against both compatibility endpoints.

> Newer Paper versions may require a newer Java runtime independently of VertexCore.

---

## Documentation

### Getting Started

**[Getting Started](Getting-Started)**  
Installation, JitPack dependency setup, runtime requirements and first integration steps.

### Core Systems

**[Config System](Config-System)**  
Annotation-based YAML configuration, validation, defaults and configuration persistence.

**[Command System](Command-System)**  
Annotation-driven commands, subcommands, permissions, arguments and tab completion.

**[Database System](Database-System)**  
Persistent data storage using JSON, H2 or MySQL/MariaDB, including async and tracked writes.

### Database & Migration

**[Migration Guide](Migration-Guide)**  
Register plugin data and migrate between supported database backends.

### Reference & Help

**[API Overview](API-Overview)**  
Quick reference for the most important VertexCore APIs and their intended use.

**[Troubleshooting](Troubleshooting)**  
Solutions for common installation, configuration, database and migration problems.

---

## Recommended Reading Order

If you are integrating VertexCore for the first time:

1. [Getting Started](Getting-Started)
2. [Config System](Config-System)
3. [Command System](Command-System)
4. [Database System](Database-System)
5. [Migration Guide](Migration-Guide)

Use the [API Overview](API-Overview) as a quick reference while developing.

If something does not work as expected, check [Troubleshooting](Troubleshooting).

---

## VertexCore 1.1.0

VertexCore 1.1.0 targets **Java 21 bytecode** and is compiled against the **Paper 1.21.4 API**.

Runtime compatibility is verified using the same release JAR on:

| Paper | Java | Status |
| --- | --- | --- |
| 1.21.4 | 21 | ✅ Verified |
| 26.2 | 25 | ✅ Verified |

This allows the same VertexCore release to support a broad range of Paper environments while keeping Java 21 as the VertexCore baseline.