# NNG Wireshark Dissector

This directory contains a Lua dissector for the [NNG (nanomsg next-generation)](https://nng.nanomsg.org/) SP protocol for Wireshark.

## Overview

The `nng.lua` dissector supports both TCP and UDP transport wire protocols for NNG, as defined in the [NNG GitHub repository](https://github.com/nanomsg/nng).

## Features

- **TCP Transport**: Dissects handshake and data frames
- **UDP Transport**: Dissects experimental UDP transport packets
- **Protocol Support**: Covers all major NNG protocols (PAIR, PUB/SUB, REQ/REP, PUSH/PULL, SURVEYOR/RESPONDENT, BUS)
- **Header Analysis**: Parses SP headers including backtrace (for REQ/REP, SURVEY/RESPONDENT) and hop count (for PAIR v1)

## Installation

### Method 1: Copy to Wireshark's Personal Plugins Directory

1. Locate your Wireshark personal plugins directory:
   - Linux: `~/.local/lib/wireshark/plugins/`
   - macOS: `~/Library/Application Support/Wireshark/plugins/`
   - Windows: `%APPDATA%\Wireshark\plugins\`

2. Copy the `nng.lua` file to this directory:

   ```bash
   mkdir -p ~/.local/lib/wireshark/plugins/
   cp nng.lua ~/.local/lib/wireshark/plugins/
   ```

3. Restart Wireshark

## Supported Protocols

| Protocol ID | Name          | Description                              |
| ----------- | ------------- | ---------------------------------------- |
| 0x10        | PAIR v0       | Pair protocol version 0                  |
| 0x11        | PAIR v1       | Pair protocol version 1 (with hop count) |
| 0x20        | PUB v0        | Publish protocol version 0               |
| 0x21        | SUB v0        | Subscribe protocol version 0             |
| 0x30        | REQ v0        | Request protocol version 0               |
| 0x31        | REP v0        | Reply protocol version 0                 |
| 0x50        | PUSH v0       | Push protocol version 0                  |
| 0x51        | PULL v0       | Pull protocol version 0                  |
| 0x62        | SURVEYOR v0   | Surveyor protocol version 0              |
| 0x63        | RESPONDENT v0 | Respondent protocol version 0            |
| 0x70        | BUS v0        | Bus protocol version 0                   |

## UDP Transport Opcodes

| Opcode | Name | Description                         |
| ------ | ---- | ----------------------------------- |
| 0      | DATA | Data packet with SP header and body |
| 1      | CREQ | Connection request                  |
| 2      | CACK | Connection acknowledgment           |
| 3      | DISC | Disconnect with reason              |
| 4      | MESH | Mesh networking packet              |

## References

- [NNG GitHub Repository](https://github.com/nanomsg/nng)
- [Wireshark Lua API Documentation](https://www.wireshark.org/docs/wsdg_html_chunked/wsluarm.html)
