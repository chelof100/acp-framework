# ACP Go — Servidor experimental

> ⚠️ **Aviso de seguridad:** el servidor ACP de este repositorio está bajo revisión de seguridad. No lo ejecutes, no lo expongas en ninguna red (tampoco interna) ni uses ninguna clave publicada en este repositorio.
>
> **Alcance:** el código de `impl/` es una implementación parcial y experimental. **No** es conforme con ningún nivel de conformidad de ACP. El servidor HTTP no aplica los requisitos de autenticación y autorización de ACP-API-1.0.

Código Go experimental (Go 1.22) de mecanismos seleccionados del **Agent Control Protocol (ACP)**: bibliotecas, herramientas de vectores de prueba y un servidor HTTP.

## Cobertura de especificaciones

No se declara conformidad con ninguna especificación. Las bibliotecas cubren mecanismos seleccionados, con cobertura de tests despareja. Con el evaluador de referencia actual pasan 12 de los 73 vectores de conformidad firmados.

## Estructura de paquetes

```
pkg/
├── api/         # ACP-API-1.0: middleware, request IDs, response envelopes firmados
├── crypto/      # Primitivas: Ed25519, JCS, SHA-256, base58, base64url
├── delegation/  # Cadena de delegación de capability tokens
├── execution/   # ACP-EXEC-1.0: emission y consumo de execution tokens
├── handshake/   # ACP-HP-1.0: challenge/verify con Proof of Possession
├── iut/         # Evaluador de vectores (solo objetos de capacidad)
├── ledger/      # ACP-LEDGER-1.0: audit log append-only con hash chain
├── registry/    # Registro de agentes con niveles de autonomía
├── reputation/  # ACP-REP-1.1: motor de reputación
├── revocation/  # ACP-REV-1.0: store de revocación
├── risk/        # ACP-RISK-1.0: evaluación de riesgo y umbrales de decisión
└── tokens/      # ACP-CT-1.0: emisión y verificación de capability tokens
```

## Requisitos

- Go 1.22+
- Dependencias: `github.com/gowebpki/jcs v1.0.1` (JCS RFC 8785, solo para el ledger)

## Build y tests

```bash
go build ./...

# Solo tests de bibliotecas. Los de cmd/acp-server levantan el servidor en todas las interfaces: no los ejecutes.
go test $(go list ./... | grep -v '/cmd/acp-server$') -count=1

go vet ./...
```

Que pasen no es evidencia de conformidad: algunos tests se saltean y varios paquetes no tienen tests.

## Ejecución

> **Suspendido.** Las instrucciones para ejecutar el servidor se retiran mientras está bajo revisión de seguridad. No lo ejecutes, tampoco con una imagen Docker publicada antes.

## Endpoints

Rutas registradas por el servidor. Las descripciones indican la intención, no un comportamiento verificado ni conforme.

| Método | Path | Spec | Descripción |
|--------|------|------|-------------|
| `GET` | `/acp/v1/handshake/challenge` | ACP-HP-1.0 | Obtener nonce de challenge para PoP |
| `POST` | `/acp/v1/verify` | ACP-HP-1.0 | Verificar Proof of Possession |
| `POST` | `/acp/v1/agents` | ACP-API-1.0 | Registrar agente con clave pública |
| `GET` | `/acp/v1/agents/{agent_id}` | ACP-API-1.0 | Consultar datos de agente |
| `POST` | `/acp/v1/agents/{agent_id}/state` | ACP-API-1.0 | Cambiar estado del agente (active/suspended/revoked) |
| `POST` | `/acp/v1/authorize` | ACP-RISK-1.0 | Solicitar autorización — evalúa riesgo, decide APPROVED/DENIED/ESCALATED |
| `POST` | `/acp/v1/authorize/escalations/{id}/resolve` | ACP-RISK-1.0 | Resolver escalación manual |
| `POST` | `/acp/v1/tokens` | ACP-CT-1.0 | Emitir capability token |
| `POST` | `/acp/v1/exec-tokens/{et_id}/consume` | ACP-EXEC-1.0 | Consumir execution token (single-use) |
| `GET` | `/acp/v1/exec-tokens/{et_id}/status` | ACP-EXEC-1.0 | Consultar estado de execution token |
| `POST` | `/acp/v1/audit/query` | ACP-LEDGER-1.0 | Consultar eventos del audit ledger |
| `GET` | `/acp/v1/audit/verify/{event_id}` | ACP-LEDGER-1.0 | Verificar integridad de evento en cadena |
| `GET` | `/acp/v1/rev/check` | ACP-REV-1.0 | Verificar si un token está revocado |
| `POST` | `/acp/v1/rev/revoke` | ACP-REV-1.0 | Revocar token |
| `GET` | `/acp/v1/rep/{agent_id}` | ACP-REP-1.1 | Obtener reputación de agente |
| `GET` | `/acp/v1/rep/{agent_id}/events` | ACP-REP-1.1 | Historial de eventos de reputación |
| `POST` | `/acp/v1/rep/{agent_id}/state` | ACP-REP-1.1 | Actualizar estado de reputación |
| `GET` | `/acp/v1/health` | — | Health check con estado de componentes |

## Audit Ledger (experimental)

`pkg/ledger` implementa una cadena de hashes SHA-256 sobre JCS (RFC 8785) con firmas Ed25519, en memoria. El servidor no cumple ACP-LEDGER-1.3: no uses su ledger ni `chain_valid` como evidencia de auditoría.

## Invariante fundamental

Lo establece la especificación. Este código no lo hace cumplir.

```
Execute(request) ≡ ValidIdentity ∧ ValidCapability ∧ ValidDelegationChain ∧ AcceptableRisk
```

---

**Versión:** 1.5.0 | **Licencia:** Apache 2.0 | **Autor:** Marcelo Fernandez — [TraslaIA](https://traslaia.com)
