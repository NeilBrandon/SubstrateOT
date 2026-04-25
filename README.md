# SubstrateOT

Virtualized ICS/OT devices that speak real industrial protocols, behave like the
physical hardware they emulate, and share a common data map for register
definitions.

SubstrateOT is intended for lab work, training, and tooling validation where
running real PLCs, RTUs, or field devices is impractical, expensive, or unsafe.

## Goals

- **Realistic device behavior** — emulated devices should respond to protocol
  traffic the way actual ICS hardware does, including timing, error handling,
  and quirks where relevant.
- **Multi-protocol** — support for the protocols commonly seen on plant floors
  and in substations (e.g. Modbus TCP/RTU, DNP3, EtherNet/IP, IEC 61850, OPC UA).
- **Common Data Map** — a single, declarative source of truth defines registers,
  data types, scaling, and metadata. Each protocol adapter projects the map into
  its own address space.
- **Composable** — devices can be wired together to model a small process or a
  full site.

## Status

Early development. APIs, file layouts, and the data map schema are expected to
change.

## Repository layout

```
SubstrateOT/
├── src/                # Device implementations and protocol adapters
├── datamap/            # Shared register / point definitions
├── examples/           # Sample devices and scenarios
├── tests/              # Unit and integration tests
└── docs/               # Protocol notes and design docs
```

> The tree above is the target layout. Folders are added as they are needed.

## Getting started

### Prerequisites

- .NET 8 SDK (for C# device projects)
- Python 3.11+ (for tooling and protocol clients)

### Clone and build

```bash
git clone https://github.com/<your-org>/SubstrateOT.git
cd SubstrateOT
```

Build instructions per device will live alongside each project once the first
device lands.

## The Data Map

Every virtualized device is configured from the same data map format. A single
register definition is reused across protocols rather than duplicated per
adapter. This keeps a Modbus holding register, a DNP3 analog input, and an OPC
UA tag pointing at the same underlying value when that is what the device
actually does.

Schema and examples will live under `datamap/`.

## Supported protocols

Planned, in roughly this order:

- Modbus TCP / RTU
- DNP3
- EtherNet/IP (CIP)
- OPC UA
- IEC 61850 (MMS / GOOSE)

## Contributing

Issues and pull requests are welcome. Please open an issue to discuss larger
changes (new protocols, data map schema changes) before sending a PR.

## Security

SubstrateOT emulates devices that often have weak or no authentication by
design. **Do not expose emulated devices to untrusted networks.** Run them on
isolated lab networks or behind a firewall.

## License

Released under the [Apache License 2.0](LICENSE).
