# 17TRACK

**Global Shipment & Air Cargo Tracking Infrastructure for Developers and AI Agents**

Track parcels across **3,645+ global carriers** and air waybills across **180+ airlines** with standardized statuses, milestone timelines, SHA-256 signed webhooks, strongly-typed SDKs in 7 languages, a native CLI, and a hosted Remote MCP server.

[![API Docs](https://img.shields.io/badge/API%20Docs-v2.4%20%2B%20AWB%20v2.0-0039b3)](https://plus.17track.net/docs/)
[![中文文档](https://img.shields.io/badge/%E4%B8%AD%E6%96%87%E6%96%87%E6%A1%A3-17TRACK%20API-FF6A00)](https://plus.17track.net/docs/zh)
[![Carriers](https://img.shields.io/badge/Carriers-3%2C645%2B-brightgreen)](https://www.17track.net/en/carriers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

[Website](https://www.17track.net) · [API Portal](https://api.17track.net) · [API Docs (EN)](https://plus.17track.net/docs/) · [开发文档 (中文)](https://plus.17track.net/docs/zh) · [Supported Carriers](https://www.17track.net/en/carriers)

---

## Official SDKs & CLI

All official libraries share consistent resource grouping (`tracking`, `airCargo`, `quota`), typed request/response models, automatic retries with backoff, structured error parsing, and built-in constant-time SHA-256 webhook verification.

| Language / Tool | Repository | Latest Version | Install | Import / Namespace |
| --- | --- | --- | --- | --- |
| **TypeScript / JS** | [`17track-sdk-ts`](https://github.com/17TRACK/17track-sdk-ts) | [![npm](https://img.shields.io/npm/v/17track?label=npm&color=cb3837)](https://www.npmjs.com/package/17track) | `npm install 17track` | `import { TrackingClient } from "17track"` |
| **Python** | [`17track-sdk-python`](https://github.com/17TRACK/17track-sdk-python) | [![PyPI](https://img.shields.io/pypi/v/17track?label=PyPI&color=3775a9)](https://pypi.org/project/17track/) | `pip install 17track` | `import api17track` |
| **Go** | [`17track-sdk-go`](https://github.com/17TRACK/17track-sdk-go) | [![Go Reference](https://pkg.go.dev/badge/github.com/17track/17track-sdk-go/v2.svg)](https://pkg.go.dev/github.com/17track/17track-sdk-go/v2) | `go get github.com/17track/17track-sdk-go/v2` | `package api17track` |
| **Java (11+)** | [`17track-sdk-java`](https://github.com/17TRACK/17track-sdk-java) | [![Maven Central](https://img.shields.io/maven-central/v/net.17track/17track-sdk?label=Maven&color=c71a36)](https://central.sonatype.com/artifact/net.17track/17track-sdk) | `net.17track:17track-sdk` | `net.api17track.sdk` |
| **.NET (C#)** | [`17track-sdk-dotnet`](https://github.com/17TRACK/17track-sdk-dotnet) | [![NuGet](https://img.shields.io/nuget/v/17TRACK?label=NuGet&color=004880)](https://www.nuget.org/packages/17TRACK) | `dotnet add package 17TRACK` | `namespace Api17Track` |
| **Ruby (3.0+)** | [`17track-sdk-ruby`](https://github.com/17TRACK/17track-sdk-ruby) | [![RubyGems](https://img.shields.io/gem/v/17track?label=RubyGems&color=e9573f)](https://rubygems.org/gems/17track) | `gem install 17track` | `module API17Track` |
| **Rust** | [`17track-sdk-rust`](https://github.com/17TRACK/17track-sdk-rust) | [![crates.io](https://img.shields.io/crates/v/api17track?label=crates.io&color=dea584)](https://crates.io/crates/api17track) | `cargo add api17track` | `use api17track::Client;` |
| **CLI (`17track`)** | [`17track-cli`](https://github.com/17TRACK/17track-cli) | [![GitHub Release](https://img.shields.io/github/v/release/17TRACK/17track-cli?label=release&color=FF6A00)](https://github.com/17TRACK/17track-cli/releases) | [Binaries](https://github.com/17TRACK/17track-cli/releases) / `cargo install api17track-cli` | `17track --help` |

> **Why zero-bloat?** Our TypeScript, Python, Go, Java, .NET, and Ruby SDKs ship with **zero third-party runtime dependencies**, running natively on standard platform HTTP/TLS stacks (including Node.js 18+, Bun, Deno, Cloudflare Workers, and Vercel Edge for TypeScript).

---

## Quick Start

Get your API key from the [17TRACK API Dashboard](https://api.17track.net/admin/settings), then register and query shipments in seconds:

```ts
import { TrackingClient, verifyWebhookSignature } from "17track";

const client = new TrackingClient({ apiKey: "your-17track-api-key" });

// 1. Register parcel tracking numbers (up to 40 per batch)
await client.tracking.register([
  { number: "RR123456789CN", carrier: 3011, tag: "ORDER-2026-001" },
]);

// 2. Fetch structured parcel milestones & status
const info = await client.tracking.getInfo([
  { number: "RR123456789CN", carrier: 3011 },
]);
console.log(info.data.accepted?.[0]?.track_info?.latest_status?.status);

// 3. Track IATA Air Cargo waybills (AWB 2.0) with the same client
const awb = await client.airCargo.getInfo([{ number: "172-56846414" }]);

// 4. Verify incoming webhook signatures (SHA-256, constant-time)
const isValid = verifyWebhookSignature(rawBody, signHeader, "your-17track-api-key");
```

---

## Hosted Remote MCP Server (AI Agents)

Connect AI assistants and coding agents — including **ChatGPT, Claude, Cursor, Claude Code, Codex CLI, Grok, and WorkBuddy** — directly to 17TRACK via **Streamable HTTP + OAuth 2.1**:

```json
{
  "mcpServers": {
    "17track": {
      "url": "https://agents.17track.net/mcp"
    }
  }
}
```

- **Endpoint:** `https://agents.17track.net/mcp`
- **Transport:** Native Streamable HTTP (`POST`) — no `mcp-remote` or stdio bridge required
- **Authentication:** OAuth 2.1 + PKCE (`S256`)
- **Setup Guide & AI Docs:** [MCP Quickstart](https://plus.17track.net/docs/mcp/quickstart) · [`llms.txt`](https://plus.17track.net/docs/llms.txt)

---

## Versioning & Legacy API Support

Every SDK repository follows **`API_MAJOR.API_MINOR.SDK_PATCH`** versioning so you can match your 17TRACK API version directly:

| API Version | Branch | Endpoint Prefix | Status |
| --- | --- | --- | --- |
| **v2.4** | `main` | `/track/v2.4` + `/awb/v2` | Latest (Recommended) |
| **v2.2 / v2.1 / v2.0** | `api/v2.2`, `api/v2.1`, `api/v2.0` | `/track/v2.2`, `/track/v2.1`, `/track/v2` | Legacy Maintenance |
| **v1.0** | `api/v1.0` | `/track/v1` | Deprecated |

---

## Support & Feedback

- **Documentation:** [plus.17track.net/docs](https://plus.17track.net/docs/) · [中文文档](https://plus.17track.net/docs/zh)
- **Bug Reports & Feature Requests:** Please open an issue in the corresponding SDK or CLI repository.
- **License:** All official SDKs and CLI are released under the [MIT License](https://opensource.org/licenses/MIT).
