
## Introduction

**Tori Server** is a high-performance server designed to run multiple Discord bots simultaneously, powered by [JDA (Java Discord API)](https://github.com/discord-jda/JDA).

It is built with a multithreaded architecture and performance optimizations to provide efficient resource usage, stability, and reliable bot management.

## Requirements

Make sure your environment meets the following requirements before installing Tori Server.

| Requirement | Minimum |
|---|---|
| Java (Without DAVE Protocol) | Java 21 or later |
| Java (With DAVE Protocol) | Java 25 or later |
| SSD Storage | 512 MB or more |
| RAM | 512 MB or more |
 
**RAM Recommendation:** At least 1 GB is recommended when running 5 or more bots simultaneously.

### What is DAVE Protocol?

**DAVE** stands for **Discord Audio & Video End-to-End Encryption**. It is Discord's protocol for end-to-end encryption (E2EE) of voice and video communications.

The DAVE-enabled version of Tori Server supports Discord voice connections that require this encryption protocol.

> **Note:** Discord requires DAVE support for eligible voice and video sessions starting in March 2026. If you intend to use voice features, we recommend downloading the DAVE-enabled version.

Learn more:
- [Discord DAVE Protocol](https://github.com/discord/dave-protocol)
- [Discord Developer Documentation - Voice Connections](https://discord.com/developers/docs/topics/voice-connections)

## Download

Download the latest version of Tori Server from the official GitHub Releases page:

**[Download Tori Server](https://github.com/hungdx-t1/Tori/releases/latest)**

Choose the appropriate JAR file:

| Version | File | Description |
|---|---|---|
| Without DAVE | `tori-server-core.jar` | Standard version without DAVE support |
| With DAVE | `tori-server-full-dave.jar` | Full version with DAVE Protocol support |

## Starting the Server

After downloading the JAR file, open a terminal in the directory containing it and run the following command:

### Startup Command

```bash
java -Xmx1G -Xms128M -jar tori-server-full-dave.jar --nogui
```

### Command Parameters

| Parameter | Description |
|---|---|
| `-Xmx1G` | Sets the maximum Java heap memory to 1 GB |
| `-Xms128M` | Sets the initial Java heap memory to 128 MB |
| `-jar` | Runs the specified JAR file |
| `--nogui` | Starts the server without a graphical interface |

**Important:** If you downloaded `tori-server-core.jar`, replace `tori-server-full-dave.jar` in the startup command with `tori-server-core.jar`.

## Updating Tori Server

Tori Server includes a built-in update checker.

Enter the following command in the server console:

```text
update
```

This command checks whether a newer version of Tori Server is available.

**Recommendation:** Always use the latest version of Tori Server to benefit from new features, bug fixes, performance improvements, and other enhancements.