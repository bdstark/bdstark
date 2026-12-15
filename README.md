# Brian Stark

Principal software engineer in Denver, CO, with 20+ years building production systems across IoT, OTT video, payments, and broadcast.

- Most recently built back-end services for T-Mobile's SyncUP connected devices (C#/.NET on Azure), including a shared push-notification platform and a streaming telematics ingest pipeline.
- Before that, built Go services for a 1,000+ channel OTT TV platform: a 300+ Gbps origin server and a cloud DVR.

These days I build mostly by directing AI coding agents (Claude Code, Codex, Gemini). I write the spec, then review and test what comes back. I'm a vocal advocate of working this way.

## Open source

- **[gma3-mcp](https://github.com/bdstark/gma3-mcp)**: an MCP server that lets AI assistants patch, program, and run grandMA3 lighting consoles. It has 100+ structured tools that check before acting and read the result back.
- **[gma3-surface](https://github.com/bdstark/gma3-surface)**: a control-surface bridge for grandMA3 onPC that supports NX-K, M-Touch, and M-Play keypads (Rust USB service and onPC plugin).
- **[gma3-beat-sync](https://github.com/bdstark/gma3-beat-sync)**: a beat and tempo sync plugin for grandMA3.

## Also building (private for now)

- **otactl**: a Go control plane for ESP32 and Raspberry Pi device fleets, with device PKI enrollment and signed over-the-air firmware updates.
- **avrsvc**: Go services that bridge pro audio, lighting, and AV equipment (OSC, MIDI, DMX/Art-Net) to MQTT home automation.
- **cecbridge**: ESP32 firmware that bridges HDMI-CEC, IR, and MQTT.
