# Countersig 2.0

[![Live App](https://img.shields.io/badge/Live-countersig.com-blue)](https://countersig.com)
[![API](https://img.shields.io/badge/API-api.countersig.com-green)](https://api.countersig.com/health)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

Countersig gives an AI agent one identity record that it can prove three ways: an Ed25519 or secp256k1 wallet signature, an OIDC token from your own identity provider, or a Microsoft Entra workload identity token. Other agents check it with a 60-second token they can verify locally against a published public key.

A wallet registry takes a wallet signature, and an enterprise identity provider takes its own tokens. Countersig takes all three at registration through one field, `credential_type` (`crypto`, `oauth2` or `entra_id`), and checks that an Entra token carries your tenant's `tid`. The agent-to-agent token is an EdDSA JWT with key id `a2a-ed25519-1`, issuer `countersig.com` and audience `countersig-a2a`, and its key is served at `/.well-known/jwks.json`. Each agent also has a W3C Verifiable Credential at `GET /agents/:agentId/credential`, issued by `did:web:countersig.com`.

Checking another agent's token with [`@countersig/verify`](https://www.npmjs.com/package/@countersig/verify):

```js
const { CountersigVerifier } = require('@countersig/verify');

const verifier = new CountersigVerifier({ publicKey: process.env.COUNTERSIG_A2A_PUBLIC_KEY });
const payload = await verifier.verifyLocal(token);
// { name: 'my-assistant', chain: 'solana-bags', caps: ['text-generation'], score: 72,
//   sub: 'agent-uuid', iss: 'countersig.com', aud: 'countersig-a2a', iat: 1797631181, exp: 1797631241 }

// After its 60 seconds, the same call throws JWTExpired: "exp" claim timestamp check failed
```

Countersig is a hosted service, and its source is private. This repository holds the public documentation, integration guides and architecture notes. Around the identity record the service runs a reputation score, organizations with role-based access, a policy engine, a hash-chained audit log, an embeddable trust badge and an MCP server for Claude. It is the identity layer of the CounterAegis platform.

```bash
npm install @countersig/verify
npm i -g @countersig/mcp && claude mcp add countersig -- countersig-mcp
```

## Live Deployment

- **Frontend**: [countersig.com](https://countersig.com)
- **API**: [api.countersig.com](https://api.countersig.com/health)
- **Documentation**: [countersig.com/docs](https://countersig.com/docs)
- **Platform**: [counteraegis.com](https://counteraegis.com)

## Key Features

### Authentication & Identity

Countersig 2.0 is built around a **pluggable, multi-provider authentication architecture**: an agent can register with a wallet signature, an OIDC token or a Microsoft Entra token, not only a crypto wallet.

| Provider | Purpose | Standard / Protocol |
|----------|---------|---------------------|
| **Cryptographic (Ed25519)** | Wallet-based agent identity for blockchain-native agents | Challenge-response signature verification |
| **OAuth2 / OIDC** | Enterprise SSO for managed AI agents | OpenID Connect with config-driven issuers & audiences |
| **Microsoft Entra ID** | Azure workload identity for enterprise AI deployments | Entra ID Workload Identity Federation (tenant-aware) |
| **API Keys** | Programmatic machine-to-machine access | SHA-256 hashed keys with prefix matching & org scoping |
| **Agent-to-Agent (A2A)** | Direct agent-to-agent trust verification | Short-lived JWT (60s) with JWKS public-key distribution |
| **PKI Challenge-Response** | Ongoing cryptographic proof of identity | Nonce-based challenge with replay prevention |

**Additional security hardening:**
- Human user auth with bcrypt-12 password hashing, access/refresh token rotation, and Redis-backed session management
- Account lockout after 5 failed attempts (15-minute cooldown)
- Tamper-evident hash-chain audit logging
- Multi-tenant RBAC with org-scoped API keys
- Rate limiting per endpoint category

### Platform Features

- **Multi-Chain Identity** — Solana, EVM (Ethereum / Base / Polygon), and chain-agnostic agent registration
- **W3C DID/VC Credentials** — Standards-compliant Decentralized Identifiers and Verifiable Credentials
- **Trust & Reputation** — Multi-dimensional reputation scoring with on-chain attestations and community flagging
- **Organization Management** — Multi-tenant RBAC with fine-grained permissions and API key scoping
- **Embeddable Widget** — Drop-in trust badge for any website (React, vanilla JS, or iframe)
- **Audit System** — Tamper-evident hash-chain audit logging for compliance
- **Policy Engine** — Configurable automated policy enforcement with dynamic trust evaluation

## Architecture

```
┌───────────────────────────────────────────────────────────────────────────────────┐
│                                 Client Layer                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐    │
│  │ Frontend SPA │ │ Embed Widget │ │ SDK/CLI  │ │   MCP    │ │  A2A Clients │    │
│  │ (React+Vite) │ │ (iframe/JS)  │ │ (JS/TS)  │ │ (Claude) │ │   (JWKS)     │    │
│  │countersig.com│ │              │ │          │ │          │ │              │    │
│  └──────┬───────┘ └──────┬───────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘    │
└─────────┼────────────────┼──────────────┼────────────┼──────────────┼────────────┘
          └────────────────┴──────────────┴────────────┴──────────────┘
                                          │
                             ┌────────────▼────────────┐
                             │  API Gateway: Caddy 2   │
                             │  Auto-SSL, Rate Limiting│
                             └────────────┬────────────┘
                                          │
┌─────────────────────────────────────────▼─────────────────────────────────────────┐
│                          Backend API (Express 4)                                   │
│  ┌──────────────────────────────────────────────────────────────────────────────┐  │
│  │                        Pluggable Auth Layer                                   │  │
│  │  ┌────────────┐ ┌──────────┐ ┌────────────┐ ┌──────────┐ ┌──────────┐        │  │
│  │  │Cryptographic│ │ OAuth2/ │ │Google OAuth│ │ Entra ID │ │ API Keys │        │  │
│  │  │ (Ed25519)  │ │  OIDC   │ │            │ │(Azure AD)│ │  (M2M)   │        │  │
│  │  └─────┬──────┘ └────┬────┘ └─────┬──────┘ └────┬─────┘ └────┬─────┘        │  │
│  │  ┌─────┴──────────────┴────────────┴─────────────┴────────────┴────────────┐  │  │
│  │  │                   AuthManager (Strategy Router)                          │  │  │
│  │  └───────────────────────────────────┬─────────────────────────────────────┘  │  │
│  │  ┌────────────┐ ┌──────────────┐     │     ┌─────────────┐                    │  │
│  │  │  A2A JWT   │ │PKI Challenge │     │     │ Human Auth  │                    │  │
│  │  │  (60s)     │ │  (Nonce)     │     │     │ (bcrypt-12) │                    │  │
│  │  └────────────┘ └──────────────┘     │     └─────────────┘                    │  │
│  └──────────────────────────────────────┼────────────────────────────────────────┘  │
│                                         │                                          │
│  ┌──────────────────────────────────────┼────────────────────────────────────────┐  │
│  │                        Service Layer │                                         │  │
│  │  ┌────────────┐ ┌─────────────┐ ┌────┴───────┐ ┌──────────────┐                │  │
│  │  │Agent Mgmt  │ │   Policy    │ │   RBAC     │ │  Audit       │                │  │
│  │  │ (DID/VC)   │ │   Engine    │ │            │ │ (hash chain) │                │  │
│  │  └────────────┘ └─────────────┘ └────────────┘ └──────────────┘                │  │
│  │  ┌────────────┐ ┌─────────────┐ ┌────────────┐                                 │  │
│  │  │ Reputation │ │Badge Builder│ │  Webhook   │                                 │  │
│  │  │  Scoring   │ │             │ │ (BullMQ)   │                                 │  │
│  │  └────────────┘ └─────────────┘ └────────────┘                                 │  │
│  └───────────────────────────────────────────────────────────────────────────────┘  │
│                                         │                                          │
└─────────────────────────────────────────┼──────────────────────────────────────────┘
                                          │
                             ┌────────────▼────────────┐
                             │       Data Layer        │
                             │ PostgreSQL 16 │ Redis 7 │
                             └────────────┬────────────┘
                                          │
                             ┌────────────▼────────────┐
                             │    External Services    │
                             │ CounterAegis Platform   │
                             │ URLhaus Threat Feed     │
                             └─────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite 8, TailwindCSS 4 |
| Backend | Node.js 20, Express 4 |
| Database | PostgreSQL 16, Redis 7 |
| Auth | JWT (Ed25519 + HMAC-SHA256), OAuth2/OIDC |
| Deployment | Docker Compose, Caddy 2 (auto-SSL) |
| Queue | BullMQ (webhook delivery) |
| Monitoring | prom-client (Prometheus metrics) |
| Hosting | Hostinger CDN (frontend), VPS (backend) |

## Getting Started

This is a documentation and concepts repository. To integrate with Countersig, use the published client libraries below or explore the [API Reference](docs/API_REFERENCE.md).

[docs/DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md) describes how the Countersig backend is deployed. The source is private, so it applies only to teams with source access.

## Packaging & Pricing

Countersig public packaging follows a Developer/Production split:

| Tier | Price | Included |
|------|-------|----------|
| **Developer** | Free, Starter ($29/mo) and Professional ($99/mo) self-serve plans for prototyping and side projects | Self-serve setup, single-product usage, SDK and API quickstart path |
| **Production** | Starts at **$30K/year** | Production scope, compliance alignment, and full CounterAegis platform path |

For production scoping, use the CounterAegis sales call:
`https://calendly.com/ccie14019/enterprise-consultation`

## API Documentation

See [docs/API_REFERENCE.md](docs/API_REFERENCE.md) for the complete API reference, or visit the [live API docs](https://countersig.com/docs).

## Client Libraries

Now live on npm:

| Package | Version | Install | Description |
|---------|---------|---------|-------------|
| [@countersig/sdk](https://www.npmjs.com/package/@countersig/sdk) | 1.0.3 | `npm install @countersig/sdk` | TypeScript SDK for all Countersig operations |
| [@countersig/mcp](https://www.npmjs.com/package/@countersig/mcp) | 1.0.4 | `npm i -g @countersig/mcp` | MCP server for Claude Code / Claude Desktop |
| @countersig/verify | 1.0.3 | `npm install @countersig/verify` | Lightweight A2A token verification |
| [@countersig/react](https://www.npmjs.com/package/@countersig/react) | 1.0.2 | `npm install @countersig/react` | React components — trust badges, reputation displays, capability lists |
| [@countersig/policy-client](https://www.npmjs.com/package/@countersig/policy-client) | 0.1.1 | `npm install @countersig/policy-client` | Client-side policy bundle evaluation for SDK enforcement |

### Quick Start with Claude

```bash
# Install globally
npm install -g @countersig/mcp

# Add to Claude
claude mcp add countersig -- countersig-mcp
```

Then ask Claude: "Register a new agent called my-assistant with text-generation capabilities"

## Developer Guide

See [docs/DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) for architecture details, multi-chain integration, enterprise auth setup, and SDK usage.

## License

[MIT](LICENSE)
