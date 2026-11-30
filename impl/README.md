# Implementación experimental de ACP

> ⚠️ **Aviso de seguridad:** el servidor ACP de este repositorio está bajo revisión de seguridad. No lo ejecutes, no lo expongas en ninguna red (tampoco interna) ni uses ninguna clave publicada en este repositorio.
>
> **Alcance:** el código de `impl/` es una implementación parcial y experimental. **No** es conforme con ningún nivel de conformidad de ACP. El servidor HTTP no aplica los requisitos de autenticación y autorización de ACP-API-1.0.

> **Agent Control Protocol** — implementación experimental

Este directorio contiene implementaciones experimentales de partes de ACP.

## Structure

```
reference-impl/
├── acp-go/              # Go — Institutional Validator + IUT (Reference Implementation)
│   ├── pkg/
│   │   ├── crypto/      # Ed25519 identity, AgentID derivation (ACP-SIGN-1.0)
│   │   ├── tokens/      # Capability Token parsing & 9-step verification (ACP-CT-1.0)
│   │   ├── handshake/   # Challenge/PoP server-side (ACP-HP-1.0)
│   │   ├── delegation/  # Delegation chain validation (ACP-CT-1.0 §7)
│   │   ├── risk/        # Risk assessment engine (ACP-RISK-1.0)
│   │   └── iut/         # IUT evaluation core — L1/L2 compliance logic (ACP-IUT-PROTOCOL-1.0)
│   ├── cmd/
│   │   ├── acp-server/       # HTTP server exposing ACP endpoints
│   │   ├── acp-evaluate/     # IUT binary — STDIN→evaluate→STDOUT (ACP-IUT-PROTOCOL-1.0)
│   │   ├── acp-runner/       # Compliance runner — executes test suites (ACR-1.0)
│   │   └── acp-sign-vectors/ # Tool to sign PLACEHOLDER signatures in test vectors
│   └── go.mod
│
└── sdk/
    ├── python/          # Python — Agent SDK (for AI agents)
    │   ├── acp/
    │   │   ├── identity.py   # Ed25519 identity, AgentID
    │   │   ├── signer.py     # JCS canonicalization, token signing/verification
    │   │   └── client.py     # HTTP client with automatic PoP handshake
    │   ├── examples/
    │   │   └── agent_payment.py
    │   └── pyproject.toml
    └── typescript/      # TypeScript/Node.js — Agent SDK (zero runtime deps)
        ├── src/
        │   ├── identity.ts   # Ed25519 identity via node:crypto, AgentID, DID
        │   ├── signer.ts     # JCS canonicalize (RFC 8785), sign/verify
        │   └── client.ts     # HTTP client with automatic PoP handshake
        ├── tests/
        │   ├── identity.test.ts
        │   ├── signer.test.ts
        │   └── client.test.ts
        ├── package.json
        └── tsconfig.json
```

## Quick Start

### Go Server

> **Suspendido.** Las instrucciones para ejecutar el servidor se retiran mientras está bajo revisión de seguridad. No lo ejecutes, tampoco con una imagen Docker publicada antes.

### Python SDK

```bash
cd sdk/python

# Install
pip install -e ".[dev]"

# Run example
ACP_SERVER_URL=http://localhost:8080 python examples/agent_payment.py
```

### TypeScript SDK

```bash
cd sdk/typescript

# Install (no runtime dependencies — Node.js 18+ only)
npm install

# Run tests
npm test
# 68 tests passed

# Use in your project
```
```typescript
import { AgentIdentity, ACPSigner, ACPClient } from './src';

const agent = AgentIdentity.generate();
const signer = new ACPSigner(agent);
const client = new ACPClient('http://localhost:8080', agent, signer);

await client.register();
const health = await client.health();
console.log(health); // { status: 'ok', version: '1.0.0' }
```

## Cobertura de especificaciones

No se declara conformidad con ninguna especificación. Las bibliotecas cubren mecanismos seleccionados, con cobertura de tests despareja. Con el evaluador de referencia actual pasan 12 de los 73 vectores de conformidad firmados.

## Design Decisions

**Go for the validator**: Concurrency (goroutines), type safety, small binaries,
`crypto/ed25519` in stdlib. Ideal for institutional deployments.

**Python for the SDK**: AI/ML agent ecosystem (LangChain, AutoGen, crewAI, Claude SDK)
is Python-native. `pip install acp-sdk` is the target distribution.

**Separation of concerns**: The Go validator is the source of truth for authorization.
The Python SDK is a client that produces correctly-structured requests.

## Security Notes

- Private keys MUST be stored in hardware security modules (HSM) in production
- The nonce store MUST be persistent (Redis/PostgreSQL) across server restarts
- TLS is MANDATORY in production (ACP does not provide transport security)
- Revocation endpoint (ACP-REV-1.0) MUST be implemented before production use
