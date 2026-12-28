# Optional Add-On: Backend Services & Production Runtime (Twelve-Factor)

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base). Often paired with [`SECURITY.md`](SECURITY.md) and [`TESTING.md`](TESTING.md).
> **Enable when:** Building long-running web APIs, RPC servers, background workers, daemons, or deployed production services.
> **Skip when:** Libraries, offline scripts, notebooks, or local CLI tools.

---

## 1. Core Service Runtime Standards

Derived from the **Twelve-Factor App** methodology and production Python best practices:

- **Config in environment, validated at startup:** Read deployment-specific config (hosts, ports, credentials, feature flags) from environment variables or injected secrets — never hardcoded per-environment branches. Validate config into a typed object at startup and **fail fast** on missing/invalid values.
- **Stateless processes:** Keep runtime state in backing stores (DB, cache, object storage), never in local process memory or ephemeral local disk across requests.
- **Explicit timeouts, retries & idempotency:** Set explicit connect/read timeouts on every outbound network/DB/subprocess call (never rely on infinite defaults). Retry only transient errors on idempotent operations using bounded exponential backoff + jitter.
- **Graceful shutdown:** Handle `SIGTERM`/`SIGINT` cleanly — stop accepting new work, drain in-flight requests/tasks within a bounded timeout, and close pools/connections reliably.
- **Structured logs to `stdout`/`stderr`:** Emit unbuffered logs to standard streams (let the runtime/platform aggregate and rotate them; do not write log files directly inside the service). Prefer structured JSON logs (e.g., `structlog` or JSON formatter) in production.
- **Health & readiness probes:** Expose lightweight liveness/readiness signals (where applicable) so orchestrators can distinguish a wedged process from a temporarily unavailable dependency.
- **Dev/prod parity:** Keep local/CI/prod backing services, dependency versions, and config paths as aligned as practical (avoid "works only in prod" code branches).

---

## 2. Boundary Pattern Example

```python
import logging
import os

logger = logging.getLogger(__name__)


def require_env(name: str) -> str:
    """Return a required environment variable or fail fast at startup."""
    value = os.environ.get(name)
    if not value:
        raise RuntimeError(f"Missing required environment variable: {name}")
    return value
```

*(Combine with a typed config library such as `pydantic-settings` when the service has more than a handful of settings — pass the Reuse Gate first.)*

---

## 3. Additional Critic & Auditor Gates (When `SERVICES.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| SV1 | **Config & fail-fast startup** | Inspect startup/config modules | No hardcoded environment config or secrets; required env vars validated at boot with clear errors |
| SV2 | **Timeouts & retries** | Diff/grep review of outbound calls | Every HTTP/DB/RPC/subprocess call sets an explicit timeout; retries bounded with backoff and scoped to idempotent/transient failures |
| SV3 | **Statelessness & shutdown** | Inspect service entrypoint & lifecycle | No persistent state assumed on local disk/in-memory; `SIGTERM`/`SIGINT` drains/closes resources cleanly |
| SV4 | **Observable stdout/stderr logs** | Inspect logging setup | Logs emitted to `stdout`/`stderr` (no app-managed log rotation files); structured format configured once at composition root |

---

## 4. Reference Links

- The Twelve-Factor App: https://12factor.net/
- `structlog` (structured logging for Python services): https://www.structlog.org/
- `pydantic-settings` (typed env config validation): https://docs.pydantic.dev/latest/concepts/pydantic_settings/
