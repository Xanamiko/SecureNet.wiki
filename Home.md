# AegisNet

AegisNet is a C++20 networking framework built around a custom binary protocol over UDP.

The project provides a low-level networking stack with:

- reliable UDP delivery
- ACKs and retransmission
- packet numbering
- fragmentation and reassembly
- RTT estimation
- congestion control
- replay protection
- authenticated handshake
- X25519 key exchange
- HKDF-SHA256 key derivation
- ChaCha20-Poly1305 encryption
- multiplexed channels
- binary serialization
- RPC-style communication
- client/server examples

AegisNet is primarily an educational and portfolio project.

It is not intended to replace production protocols such as QUIC or TLS.

## Requirements

- C++20
- CMake 3.20+
- OpenSSL 3.x
- Boost.Asio

## Quick Start

### Build

Linux:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j


Windows:

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release

Start server
./build/aegis_server 127.0.0.1 40000
Start client
./build/aegis_client 127.0.0.1 40000


Home
├── Getting Started
├── Architecture
├── Protocol
├── Reliability
├── Fragmentation
├── Cryptography
├── Transport
├── RPC
├── Testing
├── Configuration
├── Development
├── Security
└── Roadmap